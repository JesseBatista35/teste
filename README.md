Prezados, obrigado pelo retorno.

De fato, o .NET 10 consta como stack autorizado pelo Capítulo de Codificação. Porém, na verificação técnica do ambiente atual de esteiras (Azure DevOps/OKD4), constatamos que ele ainda não está implantado:

os agentes de build (pool Build-Linux-OKD4) têm SDK até a versão 8.0.303;
a imagem de runtime dotnet-runtime no InfraFácil está disponível até a versão 8.0.

A disponibilização dessa versão depende do time responsável pelos agentes e pelas imagens base. Vamos manter a demanda pendente e escalar o ponto para verificar a previsão de disponibilização do .NET 10 nessa esteira ou a orientação de uso da esteira FusionX/GitHub Actions para aplicações .NET 10. Retornamos assim que tivermos a definição.
