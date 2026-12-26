Podem verificar se o RichFaces 4.6.21.ayg já está disponível no Nexus pelo grupo caixa-group-br e se a conta usada pelo CI do SICVE consegue baixar os JARs e POMs?
Grupo Maven: com.github.albfernandez.richfaces
Caminho no Nexus: com/github/albfernandez/richfaces/
Artefatos: richfaces, richfaces-core e richfaces-a4j, todos na versão 4.6.21.ayg.
O download funcionou na minha máquina com o cache Maven vazio. Precisamos confirmar o acesso pelo CI e saber se os artefatos estão sendo servidos pelo proxy do Maven Central ou por um repositório interno. Se algum arquivo estiver indisponível, por favor indiquem qual e o que falta liberar.
