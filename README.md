1 - Ajustar a pipeline SIACG-agenda-gde (https://devops.caixa/projetos/Caixa/_build/index?definitionId=7130)

Na task Java-Build-Multi-Modules alterar o valor da variável JAVA_VERSION de open-jdk-11 para jdk-21.0.1 (verificar o nome correto aceito pela esteira. o importante é ser jdk-21.0.1)

2 - Ajsutar a release SIACG-agenda-gde (https://devops.caixa/projetos/Caixa/_release?definitionId=6743)

Infelizmente no momento da criação da release não escolhemos o template correto. Atualmente está OKD4 e precisamos ajustar para VM.

Favor configurar o EC DES para VM springboot. Imagino que o template seja algo como: springboot-caixa-release

Adicionar também as tasks: NFS e CONTROL-M


Skip to main content
projetos
/
Caixa
/
Pipelines
Search









SIACG

SIACG-agenda-gde

Tasks

Variables

Triggers

Options

History
Predefined variables
nome_imagem
spring-boot
project.key
siacg-agenda-gde
SITE
okd4
system.collectionId
7b4c9d5c-b041-4798-8dcb-fb11786a173b
system.definitionId
7130
system.teamProject
Caixa
tag_imagem
openjdk17
version.app
Row 2. Clickable

Showing 4 filtered items.

Get started and run this pipeline for the first time!




Skip to main content
projetos
/
Caixa
/
Pipelines
Search









SIACG

SIACG-agenda-gde

Tasks

Variables

Triggers

Options

History
Java-Build-Multi-Modules
Task version
1.*
Display name
Java-Build-Multi-Modules
echo "$identificar_versao" | jq -r '.count'
$(echo "$identificar_versao" | jq -r '.count')
echo "$identificar_versao" | jq -r '.data[-1].id'
$(echo "$identificar_versao" | jq -r '.data[-1].id')
echo "$identificar_versao" | jq -r '.data[-2].id'
$(echo "$identificar_versao" | jq -r '.data[-2].id')
echo $response_acessos | jq -r '.data'
$(echo $response_acessos | jq -r '.data')
echo $response_acessos | jq -r '.responseCode'
$(echo $response_acessos | jq -r '.responseCode')
FORTIFY_API
$(FORTIFY_API)
FORTIFY_APITOKEN
$(FORTIFY_APITOKEN)
FORTIFY_BUILD
$(FORTIFY_BUILD)
fortify_disable
$(fortify_disable)
FORTIFY_PASS
$(FORTIFY_PASS)
FORTIFY_POOL_GOLD_NOVO
$(FORTIFY_POOL_GOLD_NOVO)
FORTIFY_POOL_SILVER_NOVO
$(FORTIFY_POOL_SILVER_NOVO)
FORTIFY_UPTOKEN
$(FORTIFY_UPTOKEN)
FORTIFY_USER
$(FORTIFY_USER)
FORTIFY_VERSION_BUILD
$(FORTIFY_VERSION_BUILD)
GradleVersion
$(GradleVersion)
JAVA_VERSION
open-jdk-11
lista_versao
$(lista_versao)
MAVEN_VERSION
3.8.5
MVN_GOAL
clean compile install
nexus_interno_pass
$(nexus_interno_pass)
nexus_interno_user
$(nexus_interno_user)
NEXUS_REPOSITORY_ID
$(NEXUS_REPOSITORY_ID)
NEXUS_URL_RELEASE
$(NEXUS_URL_MAVEN_RELEASE)
NEXUS_URL_SNAPSHOT
$(NEXUS_URL_MAVEN_SNAPSHOT)
NEXUS_URL_SNAPSHOT_ALIAS
SNAPSHOT
p_language
$(p_language)
POM_PATH
pom.xml
project.extension
$(project.extension)
project.file
$(project.file)
project.file.pom
$(project.file.pom)
project.group
$(project.group)
project.key
$(project.key)
project.name
$(project.name)
project.release
$(project.release)
project.version
$(project.version)
REPOSITORIO
$(REPOSITORIO)
SCANCENTRAL_URL
$(SCANCENTRAL_URL)
SONAR_LOGIN
$(SONAR_LOGIN)
SONAR_PASSWORD
$(SONAR_PASSWORD)
SONAR_PROPERTIES
$(SONAR_PROPERTIES)
SONAR_URL
$(SONAR_URL)
token
$(token)
token_id
$(token_id)
version.app
$(version.app)
versionApp
$(versionApp)
Control Options
Output Variables
Row 2. Clickable

Showing 4 filtered items.

Get started and run this pipeline for the first time!



