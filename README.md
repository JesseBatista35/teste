Correção: encoding da JVM do JBoss (SIGSJ × SIROT)
Destino: equipe de infraestrutura / middleware
Sistemas afetados: SIGSJ-internet, SIGSJ-intranet e o terceiro módulo SIGSJ no JBoss EAP 7.4
Tipo de ajuste: parâmetro de inicialização da JVM (sem alteração de código nem de versão do JBoss)

1. Resumo
O login do SIGSJ-internet falha na VM com:

SystemException: Tamanho dos dados recebidos incorreto no RecordSet [pos=103]
  at br.gov.caixa.sigsj.common.sirot.DadosSaidaVO.getDados(...)
  ...
  at br.gov.caixa.sigsj.internet.servlet.AutenticadorServlet.logarUsuario(...)
Causa: a JVM do JBoss remoto está rodando com o charset padrão UTF-8. As bibliotecas
SIROT (sirotcon-ejb/sirotcon-ejb-lib) convertem as mensagens do mainframe usando o charset
padrão da JVM. Os dados chegam em ISO-8859-1, e em UTF-8 os caracteres acentuados corrompem
a mensagem.

Correção: iniciar a JVM com -Dfile.encoding=ISO-8859-1 -Dsun.jnu.encoding=ISO-8859-1.
O legado funcionava porque rodava nessa codificação.

2. Evidência
2.1 Log da VM (sigsj_internet.log, 01/12/2026 11:05)
No login, a aplicação consulta cada convênio do usuário (transação GJXC):

GJXC	Convênio retornado	Final do campo de dados	Resultado
1ª a 4ª	nomes sem acento (ex.: TJ GOIAS, TRF 1a REGIAO)	S0100 + 14 espaços	sucesso
5ª	8ª REGIÃO - PARÁ E AMAPÁ (gravado no log como 8? REGI?O - PAR? E AMAP?)	S0100 + 6 espaços	erro pos=103
Na 5ª consulta, a mensagem de retorno do mainframe também chega corrompida
(999049616200Consuta em vez de Consuta Realizada com Sucesso!).

2.2 Ambiente local de comparação
O mesmo pacote (EAR), conectado ao mesmo SIROT (10.116.89.101:8111), funciona no
JBoss EAP 7.4 local, que roda com -Dfile.encoding=ISO-8859-1. Ali as 36 consultas GJXC do
login retornaram completas, com 117 caracteres.

2.3 Reprodução controlada
As próprias classes da sirotcon-ejb-lib foram executadas com a resposta desse convênio:

file.encoding da JVM	Bytes recebidos do mainframe	Caracteres entregues à aplicação	Espaços finais	Bytes deslocados para o campo seguinte
ISO-8859-1	117	117	14	0
UTF-8	117	109	6	8
O resultado com UTF-8 é idêntico ao log da VM: 6 espaços no fim e 8 bytes deslocados.

3. Mecanismo técnico
O mainframe envia a resposta em ISO-8859-1. Cada letra acentuada (ª, Ã, Á) ocupa 1 byte.
O EJB sirotcon desempacota os bytes com new String(bytes), que usa o charset padrão da JVM.
Em UTF-8, cada acento vira o caractere de substituição �.
A interface do EJB é @Remote, então a resposta é serializada para chegar à aplicação. Nessa
etapa a biblioteca reempacota o campo:
o tamanho é gravado em caracteres (117);
os dados são gravados com String.getBytes(), de novo com o charset padrão, e cada � ocupa
3 bytes em UTF-8.
Ao desempacotar, a leitura respeita o tamanho declarado. Cada acento consome 2 bytes a mais, o
campo perde 8 caracteres e os bytes excedentes "vazam" para o campo seguinte.
O parser do SIGSJ espera 117 caracteres e falha na posição 103.
Essas conversões ficam dentro das bibliotecas SIROT, que não permitem escolher o charset.
Por isso a correção é no parâmetro da JVM, e não no código da aplicação.

4. Procedimento de correção
4.1 Verificar o charset atual
Na VM, identifique o processo Java do JBoss que executa o sigsj_internet.ear:

ps -ef | grep java | grep -i jboss
Consulte o charset efetivo da JVM:

jcmd <PID> VM.system_properties | grep -E 'file.encoding|sun.jnu.encoding'
Se aparecer file.encoding=ISO-8859-1, o ambiente já está correto. Nesse caso, avise a equipe de
desenvolvimento.
Se aparecer UTF-8 (ou nada, e o locale do sistema for UTF-8), siga o passo 4.2.
Se o jcmd não estiver disponível, confira se -Dfile.encoding=ISO-8859-1 aparece na linha de
comando do processo (ps -ef). Se não aparecer, o padrão é o locale do sistema, normalmente UTF-8.

4.2 Ajustar os parâmetros da JVM
Inclua os parâmetros abaixo no JAVA_OPTS efetivamente usado para iniciar o JBoss:

-Dfile.encoding=ISO-8859-1 -Dsun.jnu.encoding=ISO-8859-1
Atenção: se o serviço, o unit do systemd ou a esteira já definem JAVA_OPTS antes de chamar
o standalone.sh, o bin/standalone.conf não aplica os valores padrão dele. Isso faz com que
um ajuste feito só no standalone.conf seja ignorado. Nesse caso, coloque os parâmetros
no próprio JAVA_OPTS do serviço.

Exemplos, conforme a forma de inicialização:

bin/standalone.conf, se JAVA_OPTS não vier do ambiente:
JAVA_OPTS="$JAVA_OPTS -Dfile.encoding=ISO-8859-1 -Dsun.jnu.encoding=ISO-8859-1"
systemd / script do serviço, se JAVA_OPTS vier do ambiente:
Environment="JAVA_OPTS=... -Dfile.encoding=ISO-8859-1 -Dsun.jnu.encoding=ISO-8859-1"
4.3 Reiniciar e conferir
Reinicie o JBoss.
Repita o passo 4.1 e confirme file.encoding=ISO-8859-1.
5. Validação funcional
SIGSJ-internet: login com o usuário que possui o convênio "8ª REGIÃO - PARÁ E AMAPÁ".
O login deve concluir sem o erro pos=103.
No log da aplicação, o nome do convênio deve aparecer acentuado, e não 8? REGI?O.
SIGSJ-intranet: abrir Transações Favoritas (transação GJ4D).
Não deve ocorrer StringIndexOutOfBoundsException: 1978, que tem a mesma causa provável.
Fazer um teste rápido nas telas que exibem nomes com acento (convênios, tribunais, varas).
6. Escopo e observações
O ajuste deve valer em todos os JBoss que executam módulos SIGSJ (internet, intranet e o
terceiro módulo), em todos os ambientes (DES, TQS/HMP, PRD).
O ajuste não exige nova versão da aplicação.
O erro FileNotFoundException .../ceflib/ceflib.xml, que aparece no log, não tem relação com
este problema. É só ruído da biblioteca ceflib.
7. Contato
Dúvidas técnicas sobre o diagnóstico: equipe de desenvolvimento do SIGSJ.
