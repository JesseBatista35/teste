Prezado(a),

O erro de conexão com o Azure Event Hub ("connection aborted") ocorre no módulo SIGPF-servicos-okd4 (sigpf-servicos-des, namespace sigpf-des, OKD4 NPRD).

Causa: bloqueio de firewall. Testamos de dentro do pod e o acesso ao Event Hub eh-credito-des-001 (Private Endpoint 10.245.230.156) na porta TCP 5671 está bloqueado. O Event Hub compartilhado (eh-compartilhado-des), usado pela mesma aplicação, conecta normalmente.

Ação: solicitamos a regra de firewall pelo ID 99253 (origem 10.116.220.194, egress do namespace sigpf-des → destino 10.245.230.156, porta TCP 5671). Depois que a regra for aplicada, a aplicação deve conectar ao Event Hub sem nenhuma alteração. Se o erro continuar, favor abrir nova demanda.

Observação adicional: os logs também mostram falhas intermitentes de conexão com o datasource Oracle ("IO Error: Socket read interrupted"), possivelmente relacionadas aos reinícios do pod. Esse ponto não tem relação com o Event Hub e deve ser verificado pela equipe de desenvolvimento.

Obs.: a requisição informou apenas a sigla do sistema (SIGPF), que tem diversos módulos na esteira, e tivemos que identificar o módulo afetado por conta própria. Nas próximas solicitações, pedimos que sejam informados o módulo/aplicação, o link do repositório e o local de execução (pipeline/release, namespace ou servidor) e o ambiente, para agilizar o atendimento.

Demanda encerrada.





Bom dia, Flávio!

Abri a solicitação de regra de firewall ID 99253 e preciso da sua aprovação.

É para liberar o acesso do SIGPF (módulo sigpf-servicos, OKD4 NPRD, ambiente DES) ao Azure Event Hub eh-credito-des-001, porta TCP 5671. Hoje a conexão está bloqueada e a aplicação não consegue consumir os eventos. Já existe regra equivalente para o Event Hub compartilhado, que funciona normalmente.

Obrigado!
