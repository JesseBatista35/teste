Encerramento – Atualização da esteira para .NET 10 – SISEI-csharp-batch (build 7011)

Foi solicitada a atualização da esteira de build e release do SISEI-csharp-batch do .NET SDK 8 para o .NET 10.

Após análise e alinhamento interno, informamos que o .NET 10 não está disponível no ambiente de esteiras da Caixa. Hoje, a versão mais recente suportada é a 8.0:

Agentes de build: o pool Build-Linux-OKD4, usado pela build 7011, tem SDKs até a versão 8.0.303;
Imagem de runtime (release): no InfraFácil, a imagem dotnet-runtime está disponível até a versão 8.0.

Por esse motivo, a solicitação não pode ser atendida neste momento, e a esteira continua configurada com o .NET 8 (DOTNET_VERSION 8.0.303 e tag_imagem 8.0).

Ação necessária do time do projeto: o repositório tem um global.json exigindo o SDK 10.0.401, o que impede a execução da build nos agentes atuais. Para voltar a gerar versões pela esteira, é preciso retornar o global.json e o TargetFramework do projeto para a versão 8.

Quando o .NET 10 for disponibilizado no ambiente de esteiras, uma nova demanda pode ser aberta para a atualização.

Demanda encerrada.
