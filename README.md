
Last login: Tue Aug 11 15:14:36 2026 from 10.122.150.31
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ aapt2 dump badging /opt/temp/Ecobranca/app-1.4.8.563820/Ecobranca-1.4.8-Hmp.563820.apk | grep -i targetSdk
-sh: aapt2: comando não encontrado
-sh-4.2$ hostname -i
10.122.154.230
-sh-4.2$ hostname -f
cadsvaprlx015.intra.caixa.gov.br
-sh-4.2$
-sh-4.2$
-sh-4.2$





2026-12-01T19:28:33.0512596Z ##[section]Starting: Initialize job
2026-12-01T19:28:33.0513628Z Agent name: 'AgentMobile-Proxy-3'
2026-12-01T19:28:33.0513897Z Agent machine name: 'cadsvaprlx015'
2026-12-01T19:28:33.0514077Z Current agent version: '2.182.1'
2026-12-01T19:28:33.0529806Z Agent running as: 'sadscp01'
2026-12-01T19:28:33.0538159Z Prepare release directory.
2026-12-01T19:28:33.0543815Z ReleaseId=563820, TeamProjectId=98fe0311-ffd2-418a-9d0d-507043380abd, ReleaseDefinitionName=SIECO-Android-ORIGINAL
2026-12-01T19:28:33.0583158Z Release folder: /opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads/r11/a
2026-12-01T19:28:33.0656307Z Environment variables available are below.  Note that these environment variables can be referred to in the task (in the ReleaseDefinition) by replacing "_" with "." e.g. AGENT_NAME environment variable can be referenced using Agent.Name in the ReleaseDefinition: 
				[ADAPTERGROUPID] --> [$(awk '/applicationId/ {print $2}' $(System.DefaultWorkingDirectory)/SIECO-Android/app/build.gradle | sed 's/"//g')]
				[AGENT_ACCEPTTEEEULA] --> [True]
				[AGENT_DISABLELOGPLUGIN_TESTFILEPUBLISHERPLUGIN] --> [true]
				[AGENT_DISABLELOGPLUGIN_TESTRESULTLOGPLUGIN] --> [true]
				[AGENT_HOMEDIRECTORY] --> [/opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo]
				[AGENT_ID] --> [543]
				[AGENT_JOBNAME] --> [Agent job]
				[AGENT_MACHINENAME] --> [cadsvaprlx015]
				[AGENT_NAME] --> [AgentMobile-Proxy-3]
				[AGENT_OS] --> [Linux]
				[AGENT_OSARCHITECTURE] --> [X64]
				[AGENT_READONLYVARIABLES] --> [true]
				[AGENT_RELEASEDIRECTORY] --> [/opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads/r11/a]
				[AGENT_RETAINDEFAULTENCODING] --> [false]
				[AGENT_ROOTDIRECTORY] --> [/opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads]
				[AGENT_SKIPCERTVALIDATION] --> [True]
				[AGENT_TASKRESTRICTIONSENFORCEMENTMODE] --> [Enabled]
				[AGENT_TEMPDIRECTORY] --> [/opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads/_temp]
				[AGENT_TOOLSDIRECTORY] --> [/opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads/_tool]
				[AGENT_USEWORKSPACEID] --> [true]
				[AGENT_VERSION] --> [2.182.1]
				[AGENT_WORKFOLDER] --> [/opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads]
				[ALGSIGNER] --> [SHA-256]
				[ALIAS_KEYSTORE] --> ["caixa keystore"]
				[AZURE_HTTP_USER_AGENT] --> [TFS_7b4c9d5c-b041-4798-8dcb-fb11786a173b_Release__563820_2621698_1]
				[AZUSER] --> [s736639]
				[BT_API_URL] --> [https://sicsn.caixa/BeyondTrust/api/public/v3]
				[BUILD_ARTIFACTSTAGINGDIRECTORY] --> [$(SYSTEM.ARTIFACTSDIRECTORY)]
				[BUILD_BUILDID] --> [77a81e62ef9930d5d861015af5f224f4b6912287]
				[BUILD_BUILDNUMBER] --> [77a81e62]
				[BUILD_DEFINITIONID] --> [ce181b11-13b7-4851-a0db-b3247860e4ca]
				[BUILD_DEFINITIONNAME] --> [SIECO-Android]
				[BUILD_DEFINTIONID] --> [ce181b11-13b7-4851-a0db-b3247860e4ca]
				[BUILD_PROJECTID] --> [98fe0311-ffd2-418a-9d0d-507043380abd]
				[BUILD_PROJECTNAME] --> [Caixa]
				[BUILD_REPOSITORY_ID] --> [ce181b11-13b7-4851-a0db-b3247860e4ca]
				[BUILD_REPOSITORY_NAME] --> [SIECO-Android]
				[BUILD_REPOSITORY_PROVIDER] --> [Git]
				[BUILD_REPOSITORY_URI] --> [https://devops.caixa/projetos/Caixa/_git/SIECO-Android]
				[BUILD_SOURCEBRANCH] --> [features/1.4.8-SDK36+hibrido+24973845_CONSULTAR_GRUPO_PAGADORES_MERGED]
				[BUILD_SOURCEVERSION] --> [77a81e62ef9930d5d861015af5f224f4b6912287]
				[BUILD_TOOLS] --> [29.0.3]
				[BUILD_TYPE] --> [Git]
				[BUILDGRADLE] --> [gradle clean assembleHmp -PversionApp=1.4.8 -PversionCode=${CodeNew}]
				[DIRAPP] --> [apk]
				[EXTAPP] --> [apk]
				[FIREBASE_GROUPS] --> [teste-de-negocio]
				[FIREBASE_ID_APP] --> [1:312090002901:android:7f86585e9c7483a3dc695c]
				[FIREBASE_NOTE] --> [features/1.4.8-SDK36+hibrido+24973845_CONSULTAR_GRUPO_PAGADORES_MERGED]
				[FIREBASE_NOTES] --> [Hmp, 1.4.8 ($(( 271563820 + 2 ))): features/1.4.8-SDK36+hibrido+24973845_CONSULTAR_GRUPO_PAGADORES_MERGED]
				[FORTIFY_API] --> [https://novocodigoseguro.caixa/ssc/api/v1]
				[FORTIFY_BUILD] --> [assembleHmp]
				[FORTIFY_POOL_COMPLEX_NOVO] --> [9862214b-a39a-4a89-817d-f8e6453822f3]
				[FORTIFY_POOL_DIAMOND_NOVO] --> [ae11e101-1b52-4c19-a601-9ae015f5c300]
				[FORTIFY_POOL_MONOLITO_NOVO] --> [0d203b9b-af1d-471a-bbac-62f8d8e52837]
				[FORTIFY_POOL_SILVER_NOVO] --> [9bfad624-b591-422e-af9f-91bce905e7d5]
				[FORTIFY_USER] --> [admin]
				[GITNAME] --> [devops.caixa/projetos/Caixa/_git/SIECO-Android]
				[GITURL] --> [https://devops.caixa/projetos/98fe0311-ffd2-418a-9d0d-507043380abd/_apis/git/repositories/ce181b11-13b7-4851-a0db-b3247860e4ca]
				[GITUSER] --> [s736639]
				[GIT_TERMINAL_PROMPT] --> [0]
				[GRADLEVERSION] --> [$(awk '/distributionUrl/ {print $0}' $(System.DefaultWorkingDirectory)/SIECO-Android/gradle/wrapper/gradle-wrapper.properties | sed 's/.*gradle-\(.*\)-.*/\1/g')]
				[GRADLE_PATH] --> [build.gradle]
				[JAVAVERSION] --> [17.0.7]
				[JAVA_HOME] --> [/opt/ferramentas/jdk/jdk17.0.7]
				[KEYSTORE] --> [Caixakeystore]
				[MOBILEFIRST] --> [SIECO-Android-ORIGINAL-HMP - Build, Firebase e Google Play]
				[MSDEPLOY_HTTP_USER_AGENT] --> [TFS_7b4c9d5c-b041-4798-8dcb-fb11786a173b_Release__563820_2621698_1]
				[N] --> [2]
				[NAMEAPP] --> [Ecobranca]
				[NAMEAPPNEXUS] --> [ecobrancamobile]
				[NEXUSURL] --> [http://binario.caixa:8081/repository/caixa-adapters-zip/]
				[OKD_KAFKA] --> [api.kafka-nprd.caixa:6443]
				[OLDVERSIONAPP] --> [1.1.0]
				[PACKAGEID] --> [$(awk '/applicationId/ {print $2}' $(System.DefaultWorkingDirectory)/SIECO-Android/app/build.gradle | sed 's/"//g')]
				[PATCH] --> [121]
				[PLATFORM] --> [android]
				[RELEASE_ARTIFACTS_SIECO-ANDROID_BUILDID] --> [77a81e62ef9930d5d861015af5f224f4b6912287]
				[RELEASE_ARTIFACTS_SIECO-ANDROID_BUILDNUMBER] --> [77a81e62]
				[RELEASE_ARTIFACTS_SIECO-ANDROID_DEFINITIONID] --> [ce181b11-13b7-4851-a0db-b3247860e4ca]
				[RELEASE_ARTIFACTS_SIECO-ANDROID_DEFINITIONNAME] --> [SIECO-Android]
				[RELEASE_ARTIFACTS_SIECO-ANDROID_DEFINTIONID] --> [ce181b11-13b7-4851-a0db-b3247860e4ca]
				[RELEASE_ARTIFACTS_SIECO-ANDROID_PROJECTID] --> [98fe0311-ffd2-418a-9d0d-507043380abd]
				[RELEASE_ARTIFACTS_SIECO-ANDROID_PROJECTNAME] --> [Caixa]
				[RELEASE_ARTIFACTS_SIECO-ANDROID_REPOSITORY_ID] --> [ce181b11-13b7-4851-a0db-b3247860e4ca]
				[RELEASE_ARTIFACTS_SIECO-ANDROID_REPOSITORY_NAME] --> [SIECO-Android]
				[RELEASE_ARTIFACTS_SIECO-ANDROID_REPOSITORY_PROVIDER] --> [Git]
				[RELEASE_ARTIFACTS_SIECO-ANDROID_REPOSITORY_URI] --> [https://devops.caixa/projetos/Caixa/_git/SIECO-Android]
				[RELEASE_ARTIFACTS_SIECO-ANDROID_SOURCEBRANCH] --> [features/1.4.8-SDK36+hibrido+24973845_CONSULTAR_GRUPO_PAGADORES_MERGED]
				[RELEASE_ARTIFACTS_SIECO-ANDROID_SOURCEVERSION] --> [77a81e62ef9930d5d861015af5f224f4b6912287]
				[RELEASE_ARTIFACTS_SIECO-ANDROID_TYPE] --> [Git]
				[RELEASE_ATTEMPTNUMBER] --> [1]
				[RELEASE_DEFINITIONENVIRONMENTID] --> [29672]
				[RELEASE_DEFINITIONID] --> [486]
				[RELEASE_DEFINITIONNAME] --> [SIECO-Android-ORIGINAL]
				[RELEASE_DEPLOYMENT_REQUESTEDFOR] --> [Felipe Arakaki Barreto]
				[RELEASE_DEPLOYMENT_REQUESTEDFOREMAIL] --> [felipe.a.barreto@caixa.gov.br]
				[RELEASE_DEPLOYMENT_REQUESTEDFORID] --> [1247d5e3-d5d4-4a50-a3b0-b041d3e3c3dd]
				[RELEASE_DEPLOYMENT_STARTTIME] --> [2026-12-01 19:28:28Z]
				[RELEASE_DEPLOYMENTID] --> [883564]
				[RELEASE_DEPLOYPHASEID] --> [869531]
				[RELEASE_ENVIRONMENTID] --> [2621698]
				[RELEASE_ENVIRONMENTNAME] --> [HMP - Build, Firebase e Google Play]
				[RELEASE_ENVIRONMENTS_DES_-_FIREBASE_STATUS] --> [NotStarted]
				[RELEASE_ENVIRONMENTS_DES_STATUS] --> [Succeeded]
				[RELEASE_ENVIRONMENTS_HMP_-_BUILD,_FIREBASE_E_GOOGLE_PLAY_STATUS] --> [InProgress]
				[RELEASE_ENVIRONMENTS_HMP_-_FIREBASE_STATUS] --> [NotStarted]
				[RELEASE_ENVIRONMENTS_HMP_-_GOOGLE_PLAY_STATUS] --> [NotStarted]
				[RELEASE_ENVIRONMENTS_HMP_STATUS] --> [NotStarted]
				[RELEASE_ENVIRONMENTS_PRD_-_BUILD_E_GOOGLE_PLAY_STATUS] --> [NotStarted]
				[RELEASE_ENVIRONMENTS_PRD_-_GOOGLE_PLAY_STATUS] --> [NotStarted]
				[RELEASE_ENVIRONMENTS_PRD_STATUS] --> [NotStarted]
				[RELEASE_ENVIRONMENTS_TQS_STATUS] --> [NotStarted]
				[RELEASE_ENVIRONMENTURI] --> [vstfs:///ReleaseManagement/Environment/2621698]
				[RELEASE_PRIMARYARTIFACTSOURCEALIAS] --> [SIECO-Android]
				[RELEASE_REASON] --> [Manual]
				[RELEASE_RELEASEDESCRIPTION] --> []
				[RELEASE_RELEASEID] --> [563820]
				[RELEASE_RELEASENAME] --> [SIECO-Android-ORIGINAL 1.4.8 | ID 563820 | Code 271563820]
				[RELEASE_RELEASEURI] --> [vstfs:///ReleaseManagement/Release/563820]
				[RELEASE_RELEASEWEBURL] --> [https://devops.caixa/projetos/98fe0311-ffd2-418a-9d0d-507043380abd/_release?releaseId=563820&_a=release-summary]
				[RELEASE_REQUESTEDFOR] --> [Felipe Arakaki Barreto]
				[RELEASE_REQUESTEDFOREMAIL] --> [felipe.a.barreto@caixa.gov.br]
				[RELEASE_REQUESTEDFORID] --> [1247d5e3-d5d4-4a50-a3b0-b041d3e3c3dd]
				[RELEASE_SKIPARTIFACTSDOWNLOAD] --> [False]
				[RELEASE_TRIGGERINGARTIFACT_ALIAS] --> []
				[REQUESTEDFORID] --> [1247d5e3-d5d4-4a50-a3b0-b041d3e3c3dd]
				[SONARPROJECTKEY] --> [SIECO-Android-ORIGINAL]
				[SONARPROJECTNAME] --> [SIECO-Android-ORIGINAL]
				[SYSTEM] --> [release]
				[SYSTEM_ACCESSTOKEN] --> [***]
				[SYSTEM_ARTIFACTSDIRECTORY] --> [/opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads/r11/a]
				[SYSTEM_COLLECTIONID] --> [7b4c9d5c-b041-4798-8dcb-fb11786a173b]
				[SYSTEM_COLLECTIONURI] --> [https://devops.caixa/projetos/]
				[SYSTEM_CULTURE] --> [en-US]
				[SYSTEM_DEBUG] --> [true]
				[SYSTEM_DEFAULTWORKINGDIRECTORY] --> [/opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads/r11/a]
				[SYSTEM_DEFINITIONID] --> [486]
				[SYSTEM_DEFINITIONNAME] --> [SIECO-Android-ORIGINAL]
				[SYSTEM_ENABLEACCESSTOKEN] --> [True]
				[SYSTEM_HOSTTYPE] --> [release]
				[SYSTEM_ISSCHEDULED] --> [False]
				[SYSTEM_JOBATTEMPT] --> [1]
				[SYSTEM_JOBDISPLAYNAME] --> [Agent job]
				[SYSTEM_JOBID] --> [f6747b18-2688-5887-6651-315062b5f5f5]
				[SYSTEM_JOBIDENTIFIER] --> [Stage_98fe0311ffd2418a9d0d507043380abd_29672_1.Phase_1.__default]
				[SYSTEM_JOBNAME] --> [__default]
				[SYSTEM_JOBPARALLELISMTAG] --> [Private]
				[SYSTEM_JOBPOSITIONINPHASE] --> [1]
				[SYSTEM_JOBTIMEOUT] --> [0]
				[SYSTEM_PHASEATTEMPT] --> [1]
				[SYSTEM_PHASEDISPLAYNAME] --> [Agent job]
				[SYSTEM_PHASEID] --> [fd8c31ab-038a-5684-877b-f7d8c7467249]
				[SYSTEM_PHASENAME] --> [Phase_1]
				[SYSTEM_PIPELINESTARTTIME] --> [2026-12-01 16:28:30-03:00]
				[SYSTEM_PLANID] --> [aa6e5368-64d3-49b7-8fec-ea28740272f7]
				[SYSTEM_SERVERTYPE] --> [OnPremises]
				[SYSTEM_STAGEATTEMPT] --> [1]
				[SYSTEM_STAGEDISPLAYNAME] --> [HMP - Build, Firebase e Google Play]
				[SYSTEM_STAGEID] --> [c3b6853e-798c-5773-524e-672192c1aba1]
				[SYSTEM_STAGENAME] --> [Stage_98fe0311ffd2418a9d0d507043380abd_29672_1]
				[SYSTEM_TASKDEFINITIONSURI] --> [https://devops.caixa/projetos/]
				[SYSTEM_TEAMFOUNDATIONCOLLECTIONURI] --> [https://devops.caixa/projetos/]
				[SYSTEM_TEAMFOUNDATIONSERVERURI] --> [https://devops.caixa/projetos/]
				[SYSTEM_TEAMPROJECT] --> [Caixa]
				[SYSTEM_TEAMPROJECTID] --> [98fe0311-ffd2-418a-9d0d-507043380abd]
				[SYSTEM_TIMELINEID] --> [aa6e5368-64d3-49b7-8fec-ea28740272f7]
				[SYSTEM_TOTALJOBSINPHASE] --> [1]
				[SYSTEM_WORKFOLDER] --> [/opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads]
				[TYPEAPP] --> [Hmp]
				[URL_CRQ] --> [https://infradevops-novoportal-backend-prd.apps.produtos4.caixa/api.php?acao=devopsCaixacriarMudancaPadrao]
				[VERSIONAPP] --> [1.4.8]
				[VERSIONBUILD] --> [563820]
				[VERSIONCODE] --> [$(( 271563820 + 2 ))]
2026-12-01T19:28:33.1622087Z Download all required tasks.
2026-12-01T19:28:33.1760379Z ##[debug]Task 'Bash' already downloaded at '/opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads/_tasks/Bash_6c731c3c-3c68-459a-a5c9-bde6e6595b5b/3.227.0'.
2026-12-01T19:28:33.1762603Z ##[debug]Task 'GooglePlayRelease' already downloaded at '/opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads/_tasks/GooglePlayRelease_8cf7cac0-620b-11e5-b4cf-8565e60f4d27/4.226.0'.
2026-12-01T19:28:33.1765980Z ##[debug]Task 'Validação de Integridade' has following condition: 'succeeded()'.
2026-12-01T19:28:33.1798337Z ##[debug]Parsing expression: <succeeded()>
2026-12-01T19:28:33.1825014Z ##[debug]succeeded
2026-12-01T19:28:33.1827866Z ##[debug](
2026-12-01T19:28:33.1830645Z ##[debug])
2026-12-01T19:28:33.1840701Z ##[debug]Task 'Log - Branch expirada' has following condition: 'failed()'.
2026-12-01T19:28:33.1841713Z ##[debug]Parsing expression: <failed()>
2026-12-01T19:28:33.1841943Z ##[debug]failed
2026-12-01T19:28:33.1842080Z ##[debug](
2026-12-01T19:28:33.1842698Z ##[debug])
2026-12-01T19:28:33.1843564Z ##[debug]Task 'Verifica Versão do Pacote no Binario' has following condition: 'succeeded()'.
2026-12-01T19:28:33.1844075Z ##[debug]Parsing expression: <succeeded()>
2026-12-01T19:28:33.1844288Z ##[debug]succeeded
2026-12-01T19:28:33.1844431Z ##[debug](
2026-12-01T19:28:33.1844745Z ##[debug])
2026-12-01T19:28:33.1845395Z ##[debug]Task 'Verifica Versão da Tag no Repositório' has following condition: 'succeeded()'.
2026-12-01T19:28:33.1845852Z ##[debug]Parsing expression: <succeeded()>
2026-12-01T19:28:33.1846060Z ##[debug]succeeded
2026-12-01T19:28:33.1846211Z ##[debug](
2026-12-01T19:28:33.1846569Z ##[debug])
2026-12-01T19:28:33.1847163Z ##[debug]Task 'Build Gradle' has following condition: 'succeeded()'.
2026-12-01T19:28:33.1847582Z ##[debug]Parsing expression: <succeeded()>
2026-12-01T19:28:33.1847789Z ##[debug]succeeded
2026-12-01T19:28:33.1847922Z ##[debug](
2026-12-01T19:28:33.1848065Z ##[debug])
2026-12-01T19:28:33.1848646Z ##[debug]Task 'Assinatura do Aplicativo - Android' has following condition: 'succeeded()'.
2026-12-01T19:28:33.1849082Z ##[debug]Parsing expression: <succeeded()>
2026-12-01T19:28:33.1849285Z ##[debug]succeeded
2026-12-01T19:28:33.1849425Z ##[debug](
2026-12-01T19:28:33.1849557Z ##[debug])
2026-12-01T19:28:33.1850114Z ##[debug]Task 'Nexus Upload - APP' has following condition: 'succeeded()'.
2026-12-01T19:28:33.1850559Z ##[debug]Parsing expression: <succeeded()>
2026-12-01T19:28:33.1850764Z ##[debug]succeeded
2026-12-01T19:28:33.1850895Z ##[debug](
2026-12-01T19:28:33.1851034Z ##[debug])
2026-12-01T19:28:33.1851606Z ##[debug]Task 'Criação de Tag - Version-typeApp-Build' has following condition: 'succeeded()'.
2026-12-01T19:28:33.1852051Z ##[debug]Parsing expression: <succeeded()>
2026-12-01T19:28:33.1852253Z ##[debug]succeeded
2026-12-01T19:28:33.1852393Z ##[debug](
2026-12-01T19:28:33.1852523Z ##[debug])
2026-12-01T19:28:33.1853197Z ##[debug]Task 'Atualiza nome da Release - Android Default' has following condition: 'succeeded()'.
2026-12-01T19:28:33.1853661Z ##[debug]Parsing expression: <succeeded()>
2026-12-01T19:28:33.1853861Z ##[debug]succeeded
2026-12-01T19:28:33.1853991Z ##[debug](
2026-12-01T19:28:33.1854129Z ##[debug])
2026-12-01T19:28:33.1854687Z ##[debug]Task 'Download App - Nexus' has following condition: 'succeeded()'.
2026-12-01T19:28:33.1855109Z ##[debug]Parsing expression: <succeeded()>
2026-12-01T19:28:33.1855302Z ##[debug]succeeded
2026-12-01T19:28:33.1855444Z ##[debug](
2026-12-01T19:28:33.1855582Z ##[debug])
2026-12-01T19:28:33.1856145Z ##[debug]Task 'Android - Firebase Distribution App' has following condition: 'succeeded()'.
2026-12-01T19:28:33.1856583Z ##[debug]Parsing expression: <succeeded()>
2026-12-01T19:28:33.1856787Z ##[debug]succeeded
2026-12-01T19:28:33.1856928Z ##[debug](
2026-12-01T19:28:33.1857059Z ##[debug])
2026-12-01T19:28:33.1857608Z ##[debug]Task 'Download App - Nexus' has following condition: 'succeeded()'.
2026-12-01T19:28:33.1858018Z ##[debug]Parsing expression: <succeeded()>
2026-12-01T19:28:33.1858210Z ##[debug]succeeded
2026-12-01T19:28:33.1858353Z ##[debug](
2026-12-01T19:28:33.1858491Z ##[debug])
2026-12-01T19:28:33.1859053Z ##[debug]Task 'Upload de App - Faixa Teste Fechado' has following condition: 'succeeded()'.
2026-12-01T19:28:33.1859478Z ##[debug]Parsing expression: <succeeded()>
2026-12-01T19:28:33.1859808Z ##[debug]succeeded
2026-12-01T19:28:33.1859955Z ##[debug](
2026-12-01T19:28:33.1860085Z ##[debug])
2026-12-01T19:28:33.1860639Z Checking job knob settings.
2026-12-01T19:28:33.1867416Z Finished checking job knob settings.
2026-12-01T19:28:33.2163384Z ##[debug]Log plugin 'TestResultLogPlugin' is disabled.
2026-12-01T19:28:33.2164048Z ##[debug]Log plugin 'TestFilePublisherPlugin' is disabled.
2026-12-01T19:28:33.2164424Z Start tracking orphan processes.
2026-12-01T19:28:33.2539256Z ##[section]Finishing: Initialize job

