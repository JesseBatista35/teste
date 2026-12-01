Solicitação – Disponibilização do .NET 10 nas esteiras (agentes de build e imagem de runtime)

Prezados,

Solicitamos a verificação e a instalação do .NET 10 no ambiente de esteiras, conforme alinhamento com a gestão (Flávio Gagliardi).

Contexto

O .NET 10 consta como stack autorizado pelo Capítulo de Codificação (página "Stacks Autorizados"), inclusive para aplicações novas e para a esteira DevOps. O .NET 8 não é mais autorizado para aplicações novas.
Pelo ciclo de vida publicado pela Red Hat para .NET em RHEL, o .NET 8.0 chegou ao fim do suporte em 10/11/2026. O .NET 10.0 é LTS, com suporte até 14/11/2028.
Demanda de origem: SISEI-csharp-batch (build 7011), cujo projeto já foi migrado para o .NET 10 (global.json exigindo o SDK 10.0.401). Hoje a build não executa por falta do SDK.

Situação atual verificada

Pool Build-Linux-OKD4: SDKs 5.0.301, 6.0.411, 7.0.410 e 8.0.303 em /opt/ads-agent/cache-tools/.dotnet/sdk. Não há SDK 10.
Pool Build-Linux: SDKs até 6.0.411 em /usr/share/dotnet/sdk.
InfraFácil: a imagem dotnet-runtime está disponível apenas nas versões 5.0, 6.0, 6.0.411 e 8.0.

Solicitação

Instalar o SDK .NET 10.0.401 (ou um 10.0.4xx igual ou mais novo) no cache-tools dos agentes do pool Build-Linux-OKD4, e atualizar a capability DOTNET_VERSIONS.
Publicar a imagem dotnet-runtime:10.0 e cadastrá-la no InfraFácil, para uso nas releases OKD4.
Informar o prazo previsto e a versão exata disponibilizada, para ajustarmos as variáveis da esteira (DOTNET_VERSION e tag_imagem).

Após a disponibilização, faremos a atualização da esteira do SISEI-csharp-batch e a validação da build e da release em DES.

Referência: ciclo de vida do .NET em RHEL, publicado no Red Hat Customer Portal (.NET Life Cycle).

Atenciosamente,
Jessé Batista – Esteiras DevOps (CESTI
