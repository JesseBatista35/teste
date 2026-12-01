Prezados(as),

Solicitamos adequação da esteira DevOps do Android, do projeto do SIECO-Android <https://devops.caixa/projetos/Caixa/_release?_a=releases&view=mine&definitionId=486>, de tal forma a corrigir os erros a seguir:

2026-12-01T19:30:59.9132340Z ##[error]Error: Target SDK of artifact is too low: 271563824.

O erro acima ocorre no stage HMP, porém, por se tratar de exigência da política da loja Google Play Console, deve afetar o stage PRD também.

Agradeço desde já.


2026-12-01T19:30:45.4376311Z ##[debug]Evaluating condition for step: 'Upload de App - Faixa Teste Fechado'
2026-12-01T19:30:45.4377896Z ##[debug]Evaluating: succeeded()
2026-12-01T19:30:45.4378369Z ##[debug]Evaluating succeeded:
2026-12-01T19:30:45.4379050Z ##[debug]=> True
2026-12-01T19:30:45.4379478Z ##[debug]Result: True
2026-12-01T19:30:45.4380099Z ##[section]Starting: Upload de App - Faixa Teste Fechado
2026-12-01T19:30:45.4389599Z ==============================================================================
2026-12-01T19:30:45.4389863Z Task         : Google Play - Release
2026-12-01T19:30:45.4390033Z Description  : Release an app to the Google Play Store
2026-12-01T19:30:45.4390232Z Version      : 4.226.0
2026-12-01T19:30:45.4390405Z Author       : Microsoft Corporation
2026-12-01T19:30:45.4390679Z Help         : https://marketplace.visualstudio.com/items?itemName=ms-vsclient.google-play
2026-12-01T19:30:45.4390896Z ==============================================================================
2026-12-01T19:30:45.4441968Z ##[debug]Using node path: /opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/externals/node10/bin/node
2026-12-01T19:30:46.0095449Z ##[debug]agent.TempDirectory=/opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads/_temp
2026-12-01T19:30:46.0102381Z ##[debug]loading inputs and endpoints
2026-12-01T19:30:46.0102937Z ##[debug]loading INPUT_AUTHTYPE
2026-12-01T19:30:46.0103634Z ##[debug]loading INPUT_SERVICEACCOUNTKEY
2026-12-01T19:30:46.0104188Z ##[debug]loading INPUT_APPLICATIONID
2026-12-01T19:30:46.0104747Z ##[debug]loading INPUT_ACTION
2026-12-01T19:30:46.0105267Z ##[debug]loading INPUT_APKFILE
2026-12-01T19:30:46.0105798Z ##[debug]loading INPUT_SHOULDPICKOBBFILE
2026-12-01T19:30:46.0106342Z ##[debug]loading INPUT_TRACK
2026-12-01T19:30:46.0106847Z ##[debug]loading INPUT_SHOULDATTACHMETADATA
2026-12-01T19:30:46.0107351Z ##[debug]loading INPUT_CHANGELOGFILE
2026-12-01T19:30:46.0107839Z ##[debug]loading INPUT_LANGUAGECODE
2026-12-01T19:30:46.0108398Z ##[debug]loading INPUT_RELEASENOTESCONTAINLANGUAGETAGS
2026-12-01T19:30:46.0108960Z ##[debug]loading INPUT_METADATAROOTPATH
2026-12-01T19:30:46.0109469Z ##[debug]loading INPUT_CHANGEUPDATEPRIORITY
2026-12-01T19:30:46.0109972Z ##[debug]loading INPUT_UPDATEPRIORITY
2026-12-01T19:30:46.0110513Z ##[debug]loading INPUT_ROLLOUTTOUSERFRACTION
2026-12-01T19:30:46.0111228Z ##[debug]loading INPUT_USERFRACTION
2026-12-01T19:30:46.0111752Z ##[debug]loading INPUT_SHOULDUPLOADMAPPINGFILE
2026-12-01T19:30:46.0112284Z ##[debug]loading INPUT_SHOULDUPLOADNATIVEDEBUGSYMBOLS
2026-12-01T19:30:46.0112890Z ##[debug]loading INPUT_CHANGESNOTSENTFORREVIEW
2026-12-01T19:30:46.0113550Z ##[debug]loading INPUT_RESCUECHANGESNOTSENTFORREVIEW
2026-12-01T19:30:46.0114082Z ##[debug]loading INPUT_VERSIONCODEFILTERTYPE
2026-12-01T19:30:46.0114630Z ##[debug]loading INPUT_ISDRAFTRELEASE
2026-12-01T19:30:46.0115196Z ##[debug]loading ENDPOINT_AUTH_SYSTEMVSSCONNECTION
2026-12-01T19:30:46.0115742Z ##[debug]loading ENDPOINT_AUTH_SCHEME_SYSTEMVSSCONNECTION
2026-12-01T19:30:46.0116337Z ##[debug]loading ENDPOINT_AUTH_PARAMETER_SYSTEMVSSCONNECTION_ACCESSTOKEN
2026-12-01T19:30:46.0117144Z ##[debug]loading SECRET_OKD_TOKEN_KAFKA
2026-12-01T19:30:46.0117721Z ##[debug]loading SECRET_GITTOKEN
2026-12-01T19:30:46.0118224Z ##[debug]loading SECRET_TOKEN_CRQ
2026-12-01T19:30:46.0118752Z ##[debug]loading SECRET_AZPAT
2026-12-01T19:30:46.0119250Z ##[debug]loading SECRET_FORTIFY_PASS
2026-12-01T19:30:46.0119763Z ##[debug]loading SECRET_BT_SECRETS_PATH
2026-12-01T19:30:46.0120342Z ##[debug]loading SECRET_FIREBASE_TOKEN
2026-12-01T19:30:46.0120854Z ##[debug]loading SECRET_KEYSTOREPASS
2026-12-01T19:30:46.0121363Z ##[debug]loading SECRET_FORTIFY_APITOKEN
2026-12-01T19:30:46.0121865Z ##[debug]loading SECRET_APIJSONGOOGLE
2026-12-01T19:30:46.0122405Z ##[debug]loaded 35
2026-12-01T19:30:46.0122899Z ##[debug]Agent.ProxyUrl=undefined
2026-12-01T19:30:46.0123496Z ##[debug]Agent.CAInfo=undefined
2026-12-01T19:30:46.0124044Z ##[debug]Agent.ClientCert=undefined
2026-12-01T19:30:46.0124591Z ##[debug]Agent.SkipCertValidation=True
2026-12-01T19:30:46.3422303Z ##[debug]check path : /opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads/_tasks/GooglePlayRelease_8cf7cac0-620b-11e5-b4cf-8565e60f4d27/4.226.0/task.json
2026-12-01T19:30:46.3423645Z ##[debug]adding resource file: /opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads/_tasks/GooglePlayRelease_8cf7cac0-620b-11e5-b4cf-8565e60f4d27/4.226.0/task.json
2026-12-01T19:30:46.3439820Z ##[debug]system.culture=en-US
2026-12-01T19:30:46.3442717Z ##[debug]Prepare task inputs.
2026-12-01T19:30:46.3443731Z ##[debug]authType=JsonFile
2026-12-01T19:30:46.3449490Z ##[debug]serviceAccountKey=***
2026-12-01T19:30:46.3452363Z ##[debug]check path : ***
2026-12-01T19:30:46.3459069Z ##[debug]action=SingleApk
2026-12-01T19:30:46.3465648Z ##[debug]Action: SingleApk
2026-12-01T19:30:46.3466415Z ##[debug]applicationId=br.gov.caixa.ecobrancamobile
2026-12-01T19:30:46.3475633Z ##[debug]Application identifier: br.gov.caixa.ecobrancamobile
2026-12-01T19:30:46.3476388Z ##[debug]Bundles: 
2026-12-01T19:30:46.3480471Z ##[debug]apkFile=/opt/temp/Ecobranca/app-1.4.8.563820/Ecobranca-1.4.8-Hmp.563820.apk
2026-12-01T19:30:46.3483227Z ##[debug]APKs: /opt/temp/Ecobranca/app-1.4.8.563820/Ecobranca-1.4.8-Hmp.563820.apk
2026-12-01T19:30:46.3483834Z ##[debug]shouldPickObbFile=false
2026-12-01T19:30:46.3484479Z ##[debug]track=alpha
2026-12-01T19:30:46.3485112Z ##[debug]shouldAttachMetadata=false
2026-12-01T19:30:46.3485831Z ##[debug]changelogFile=/opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads/r11/a
2026-12-01T19:30:46.3486493Z ##[debug]languageCode=pt-BR
2026-12-01T19:30:46.3487044Z ##[debug]releaseNotesContainLanguageTags=false
2026-12-01T19:30:46.3487596Z ##[debug]changeUpdatePriority=false
2026-12-01T19:30:46.3488164Z ##[debug]rolloutToUserFraction=false
2026-12-01T19:30:46.3488732Z ##[debug]shouldUploadMappingFile=false
2026-12-01T19:30:46.3489335Z ##[debug]mappingFilePath=undefined
2026-12-01T19:30:46.3489798Z ##[debug]shouldUploadNativeDebugSymbols=false
2026-12-01T19:30:46.3528374Z ##[debug]nativeDebugSymbolsFile=undefined
2026-12-01T19:30:46.3529122Z ##[debug]changesNotSentForReview=true
2026-12-01T19:30:46.3529637Z ##[debug]changesNotSentForReview: true
2026-12-01T19:30:46.3530168Z ##[debug]rescueChangesNotSentForReview=true
2026-12-01T19:30:46.3587885Z ##[debug]rescueChangesNotSentForReview: true
2026-12-01T19:30:46.3588641Z ##[debug]releaseName=undefined
2026-12-01T19:30:46.3589136Z ##[debug]versionCodeFilterType=all
2026-12-01T19:30:46.3589696Z ##[debug]Checking if unused input bundleFile is set...
2026-12-01T19:30:46.3590168Z ##[debug]bundleFile=undefined
2026-12-01T19:30:46.3590643Z ##[debug]Checking if unused input bundleFiles is set...
2026-12-01T19:30:46.3591125Z ##[debug]bundleFiles=undefined
2026-12-01T19:30:46.3591590Z ##[debug]Checking if unused input apkFiles is set...
2026-12-01T19:30:46.3592054Z ##[debug]apkFiles=undefined
2026-12-01T19:30:46.3592501Z ##[debug]Updating Global Parameters
2026-12-01T19:30:46.3593097Z ##[debug]SETTING packageName TO "br.gov.caixa.ecobrancamobile"
2026-12-01T19:30:46.3594036Z ##[debug]Global Params set to {"auth":null,"params":{"packageName":"br.gov.caixa.ecobrancamobile"}}
2026-12-01T19:30:46.3594555Z ##[debug]Initializing JWT.
2026-12-01T19:30:46.3595013Z ##[debug]Initializing Google Play publisher API.
2026-12-01T19:30:46.3595480Z ##[debug]Authorize JWT.
2026-12-01T19:30:47.5080574Z ##[debug]Processed: ##vso[task.setsecret]***
2026-12-01T19:30:47.5081235Z Authenticated with Google Play and getting new edit
2026-12-01T19:30:47.5081892Z ##[debug]Creating a new edit transaction in Google Play.
2026-12-01T19:30:47.5082377Z ##[debug]Creating a new edit
2026-12-01T19:30:47.5082870Z ##[debug]Additional Parameters: {"packageName":"br.gov.caixa.ecobrancamobile"}
2026-12-01T19:30:48.3716418Z ##[debug]Updating Global Parameters
2026-12-01T19:30:48.3717374Z ##[debug]SETTING editId TO "01275488273143135056"
2026-12-01T19:30:48.3729287Z ##[debug]Global Params set to {"auth":{"_events":{},"_eventsCount":0,"transporter":{},"credentials":{"access_token":"***","token_type":"Bearer","expiry_date":1796157045000,"refresh_token":"jwt-placeholder"},"eagerRefreshThresholdMillis":300000,"forceRefreshOnFailure":false,"certificateCache":{},"certificateExpiry":null,"certificateCacheFormat":"PEM","refreshTokenPromises":{},"email":"integracao-continua-geceq-599@api-6332033116394374004-556229.iam.gserviceaccount.com","keyFile":null,"key":"-----BEGIN PRIVATE KEY-----\nMIIEvAIBADANBgkqhkiG9w0BAQEFAASCBKYwggSiAgEAAoIBAQC3ij4BtpbW4yP1\nEWT7EFQZWSfIKvxqdlBgfWSm8S6dvlEzSF5CTzbzHG2yVBxazUux6g/2vHf/pNsH\nIDW9H6ueqKPgQmliKgborSZIJ7NkTFlza4awopcVq1troF80NhO4hjf9kYKzicB1\nQFEnpMwTMeM35RPGkkpcHrL4NpUXlbKd15Nce5Is02XJ6tGbA1lenR8Juov2nsLI\nHAgNLNGIovIfje322NzIjzxCVxmzXId8FI231MlRgN+fPYbxpSutG3UAwdlxMKZ3\nmEuEkIZ4vIhN6db3coZE70Ms5bu4mtB7Gav5te4t8KX0wxHhMR0l0uth7V5LGHwQ\ndDuV0/kfAgMBAAECggEAA9X4y8e0Hqjqmcw+RFz9VPZJtY49w5UrbYjRWgfVBejy\nANS0sPAU4ZR+L77q73Q2Q8afhMmVkcXb6f82AE4xeQRklbhC7uaanwbss49Y2XIb\nCyV70CSQbHHYsZwiwTrsGJbS2WgkHM/L3Od2NWeP+Eq6SUhurF9m/HE2ePzdtXtw\ntkhp5P0JiP7SngjXxiSO9IuvKrp00T6nKDlUBp9BBF7gEl3xyr1iCUdcdGYNosOF\nMyo+bJtz9fMmu8mMjW2KqO+hYsD3MNPQARAVL9/qxqv+mIRVgVkGcauHyDsowzuB\nMKKZi7ucKIuuYoXMCZLMVGS5wvSL22n1hCuL55Ef+QKBgQDa4+rvkjx8zl9zcBu4\nawP2Nko1+c+2UGBrxWiajWCkX8P1aUeqGR2LTNpuWREjIzqhJxW8QkVxsahNSDdU\ncT4SfTD7b0wP1RVef/553y918K/WX7p8oKenKgPPe5qpnDoCl+2QMwc9TKjWBlBL\nxXEOq6To4vGIQ0IxAdkjHlpCMwKBgQDWqBUaZpNXxu3h3g2PoHQPpy0livjv/y9/\nx3w+WH6tcqgz/bttC23LOQfnMEPmleW4+PRNt791RG14jus4HPNi/QXj2KsQ/A0r\nhLMBMMrLY/UIT3OxvwyznOMUydnuVqSif7cCO3hSRq0g8tZ6N6FMHuWF835k9Z3s\nNXiA/Ru5ZQKBgGKpgOfjXmhTDSsXSSdi9TIxXlnd9AYVTKDHJlMjjoAIumcPwUGm\neG6lgX9jnhncczzYRS/KH0sT7OyItIfXU0c6Lq3miL5KKYui3a1JMDdU+a0DESfD\nsk3i3jzTVe9Ff9BTcr0ggw7aUu/FgMPmhwM50uc2A/CLgHZeguUVdVGJAoGAWxFc\nQqMaB7dh3N10K2cLVki6op7fFhLReAiN8XVh6Pwn2EbhaVXb8sfzTmXvqLgXie40\n13QJShsJxof7ywadS3XFNfEKQl5sx/W4a9zjbH6vyiLLFrHTFbCNtpgcWT1xA2/j\nmJLabS2G7d+YlqlbSQwinD29dd+ubDQTN8YqKPECgYARPTSQO5GqejP/1lZ5LhS0\nVrylnl4FrEdQSgm47JVHqf5z2Tjlf//wo4/sW22xEaASkYfbJ4cAVrw1+9WiYBST\nsoSrRXHTKAH0zsk6fT991JaGhxB2EpC+lLUAG5e3SRzxvg2iEPqLj7K4W8SS1avO\n4ZOjnuVlewaXgm2F+9vXQQ==\n-----END PRIVATE KEY-----\n","scopes":["https://www.googleapis.com/auth/androidpublisher"],"subject":null,"gtoken":{"keyFile":null,"key":"-----BEGIN PRIVATE KEY-----\nMIIEvAIBADANBgkqhkiG9w0BAQEFAASCBKYwggSiAgEAAoIBAQC3ij4BtpbW4yP1\nEWT7EFQZWSfIKvxqdlBgfWSm8S6dvlEzSF5CTzbzHG2yVBxazUux6g/2vHf/pNsH\nIDW9H6ueqKPgQmliKgborSZIJ7NkTFlza4awopcVq1troF80NhO4hjf9kYKzicB1\nQFEnpMwTMeM35RPGkkpcHrL4NpUXlbKd15Nce5Is02XJ6tGbA1lenR8Juov2nsLI\nHAgNLNGIovIfje322NzIjzxCVxmzXId8FI231MlRgN+fPYbxpSutG3UAwdlxMKZ3\nmEuEkIZ4vIhN6db3coZE70Ms5bu4mtB7Gav5te4t8KX0wxHhMR0l0uth7V5LGHwQ\ndDuV0/kfAgMBAAECggEAA9X4y8e0Hqjqmcw+RFz9VPZJtY49w5UrbYjRWgfVBejy\nANS0sPAU4ZR+L77q73Q2Q8afhMmVkcXb6f82AE4xeQRklbhC7uaanwbss49Y2XIb\nCyV70CSQbHHYsZwiwTrsGJbS2WgkHM/L3Od2NWeP+Eq6SUhurF9m/HE2ePzdtXtw\ntkhp5P0JiP7SngjXxiSO9IuvKrp00T6nKDlUBp9BBF7gEl3xyr1iCUdcdGYNosOF\nMyo+bJtz9fMmu8mMjW2KqO+hYsD3MNPQARAVL9/qxqv+mIRVgVkGcauHyDsowzuB\nMKKZi7ucKIuuYoXMCZLMVGS5wvSL22n1hCuL55Ef+QKBgQDa4+rvkjx8zl9zcBu4\nawP2Nko1+c+2UGBrxWiajWCkX8P1aUeqGR2LTNpuWREjIzqhJxW8QkVxsahNSDdU\ncT4SfTD7b0wP1RVef/553y918K/WX7p8oKenKgPPe5qpnDoCl+2QMwc9TKjWBlBL\nxXEOq6To4vGIQ0IxAdkjHlpCMwKBgQDWqBUaZpNXxu3h3g2PoHQPpy0livjv/y9/\nx3w+WH6tcqgz/bttC23LOQfnMEPmleW4+PRNt791RG14jus4HPNi/QXj2KsQ/A0r\nhLMBMMrLY/UIT3OxvwyznOMUydnuVqSif7cCO3hSRq0g8tZ6N6FMHuWF835k9Z3s\nNXiA/Ru5ZQKBgGKpgOfjXmhTDSsXSSdi9TIxXlnd9AYVTKDHJlMjjoAIumcPwUGm\neG6lgX9jnhncczzYRS/KH0sT7OyItIfXU0c6Lq3miL5KKYui3a1JMDdU+a0DESfD\nsk3i3jzTVe9Ff9BTcr0ggw7aUu/FgMPmhwM50uc2A/CLgHZeguUVdVGJAoGAWxFc\nQqMaB7dh3N10K2cLVki6op7fFhLReAiN8XVh6Pwn2EbhaVXb8sfzTmXvqLgXie40\n13QJShsJxof7ywadS3XFNfEKQl5sx/W4a9zjbH6vyiLLFrHTFbCNtpgcWT1xA2/j\nmJLabS2G7d+YlqlbSQwinD29dd+ubDQTN8YqKPECgYARPTSQO5GqejP/1lZ5LhS0\nVrylnl4FrEdQSgm47JVHqf5z2Tjlf//wo4/sW22xEaASkYfbJ4cAVrw1+9WiYBST\nsoSrRXHTKAH0zsk6fT991JaGhxB2EpC+lLUAG5e3SRzxvg2iEPqLj7K4W8SS1avO\n4ZOjnuVlewaXgm2F+9vXQQ==\n-----END PRIVATE KEY-----\n","rawToken":{"access_token":"***","expires_in":3599,"token_type":"Bearer"},"iss":"integracao-continua-geceq-599@api-6332033116394374004-556229.iam.gserviceaccount.com","sub":null,"scope":"https://www.googleapis.com/auth/androidpublisher","expiresAt":1796157045000}},"params":{"packageName":"br.gov.caixa.ecobrancamobile","editId":"01275488273143135056"}}
2026-12-01T19:30:48.3737618Z ##[debug]Uploading 0 AAB(s).
2026-12-01T19:30:48.3738233Z ##[debug]Uploading 1 APK(s).
2026-12-01T19:30:48.3739724Z ##[debug]Uploading APK /opt/temp/Ecobranca/app-1.4.8.563820/Ecobranca-1.4.8-Hmp.563820.apk
2026-12-01T19:30:48.3741901Z ##[debug]Request Parameters: {"packageName":"br.gov.caixa.ecobrancamobile","media":{"body":{"_readableState":{"objectMode":false,"highWaterMark":65536,"buffer":{"head":null,"tail":null,"length":0},"length":0,"pipes":null,"pipesCount":0,"flowing":null,"ended":false,"endEmitted":false,"reading":false,"sync":true,"needReadable":false,"emittedReadable":false,"readableListening":false,"resumeScheduled":false,"paused":true,"emitClose":false,"autoDestroy":false,"destroyed":false,"defaultEncoding":"utf8","awaitDrain":0,"readingMore":false,"decoder":null,"encoding":null},"readable":true,"_events":{},"_eventsCount":1,"path":"/opt/temp/Ecobranca/app-1.4.8.563820/Ecobranca-1.4.8-Hmp.563820.apk","fd":null,"flags":"r","mode":438,"end":null,"autoClose":true,"bytesRead":0,"closed":false},"mimeType":"application/vnd.android.package-archive"}}
2026-12-01T19:30:56.6227173Z ##[debug]Returned: {"config":{"params":{"uploadType":"media"},"url":"https://androidpublisher.googleapis.com/upload/androidpublisher/v3/applications/br.gov.caixa.ecobrancamobile/edits/01275488273143135056/apks?uploadType=media","method":"POST","userAgentDirectives":[{"product":"google-api-nodejs-client","version":"5.1.0","comment":"gzip"}],"data":{"_readableState":{"objectMode":false,"highWaterMark":65536,"buffer":{"head":null,"tail":null,"length":0},"length":0,"pipes":null,"pipesCount":0,"flowing":false,"ended":true,"endEmitted":true,"reading":false,"sync":false,"needReadable":false,"emittedReadable":false,"readableListening":false,"resumeScheduled":false,"paused":true,"emitClose":false,"autoDestroy":false,"destroyed":true,"defaultEncoding":"utf8","awaitDrain":0,"readingMore":false,"decoder":null,"encoding":null},"readable":false,"_events":{},"_eventsCount":2,"path":"/opt/temp/Ecobranca/app-1.4.8.563820/Ecobranca-1.4.8-Hmp.563820.apk","fd":null,"flags":"r","mode":438,"end":null,"autoClose":true,"bytesRead":11352498,"closed":true},"headers":{"x-goog-api-client":"gdcl/5.1.0 gl-node/10.23.3 auth/7.14.1","content-type":"application/vnd.android.package-archive","Accept-Encoding":"gzip","User-Agent":"google-api-nodejs-client/5.1.0 (gzip)","Authorization":"Bearer ***","Accept":"application/json"},"retry":true,"body":{"_readableState":{"objectMode":false,"highWaterMark":65536,"buffer":{"head":null,"tail":null,"length":0},"length":0,"pipes":null,"pipesCount":0,"flowing":false,"ended":true,"endEmitted":true,"reading":false,"sync":false,"needReadable":false,"emittedReadable":false,"readableListening":false,"resumeScheduled":false,"paused":true,"emitClose":false,"autoDestroy":false,"destroyed":true,"defaultEncoding":"utf8","awaitDrain":0,"readingMore":false,"decoder":null,"encoding":null},"readable":false,"_events":{},"_eventsCount":2,"path":"/opt/temp/Ecobranca/app-1.4.8.563820/Ecobranca-1.4.8-Hmp.563820.apk","fd":null,"flags":"r","mode":438,"end":null,"autoClose":true,"bytesRead":11352498,"closed":true},"responseType":"json","agent":{"_events":{},"_eventsCount":0,"timeout":null,"maxFreeSockets":1,"maxSockets":1,"maxTotalSockets":null,"sockets":{},"freeSockets":{},"requests":{},"options":{},"secureProxy":false,"proxy":{"protocol":"http:","slashes":true,"auth":null,"host":"proxyprd.caixa","port":80,"hostname":"proxyprd.caixa","hash":null,"search":null,"query":null,"href":"http://proxyprd.caixa:80/"}}},"data":{"versionCode":271563824,"binary":{"sha1":"dea28aa74e2d1a68d48f5bccf67164aa13d74a76","sha256":"1e08c387a6541b2224434988a5b5c9e113e04d50faef049643eb5a0babcabb10"}},"headers":{"alt-svc":"h3=\":443\"; ma=2592000,h3-29=\":443\"; ma=2592000","connection":"close","content-length":"187","content-type":"application/json; charset=UTF-8","date":"Tue, 01 Dec 2026 19:30:56 GMT","server":"UploadServer","vary":"Origin, X-Origin, Referer","x-guploader-uploadid":"AFy3sg3Jr0iXl4NmJvW5TWexwxorwchJwDyF50NpEefJ-r8L1QB9K6yIDoAQdGzMEVgNuctqgD8r"},"status":200,"statusText":"OK","request":{"responseURL":"https://androidpublisher.googleapis.com/upload/androidpublisher/v3/applications/br.gov.caixa.ecobrancamobile/edits/01275488273143135056/apks?uploadType=media"}}
2026-12-01T19:30:56.6232610Z ##[debug]Uploaded /opt/temp/Ecobranca/app-1.4.8.563820/Ecobranca-1.4.8-Hmp.563820.apk with the version code 271563824
2026-12-01T19:30:56.6233447Z ##[debug]Uploading the common change log /opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads/r11/a to all versions
2026-12-01T19:30:56.6234391Z ##[debug]The change log path /opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads/r11/a either does not exist or points to a directory. Ignoring...
2026-12-01T19:30:56.6235032Z ##[debug]isDraftRelease=false
2026-12-01T19:30:56.6235399Z Updating track information...
2026-12-01T19:30:56.6235805Z ##[debug]Updating the track alpha.
2026-12-01T19:30:56.6236342Z ##[debug]New alpha track version codes: [271563824]
2026-12-01T19:30:56.6236819Z ##[debug]Updating track
2026-12-01T19:30:56.6237299Z ##[debug]User fraction is more than 100%AZP25 marking rollout "completed"
2026-12-01T19:30:56.6240780Z ##[warning]%AZP25 detected in ##vso command. In March 2021, the agent command parser will be updated to unescape this to %. To opt out of this behavior, set a job level variable DECODE_PERCENTS to false. Setting to true will force this behavior immediately. More information can be found at https://github.com/microsoft/azure-pipelines-agent/blob/master/docs/design/percentEncoding.md
2026-12-01T19:30:56.6243517Z ##[debug]Additional Parameters: {"packageName":"br.gov.caixa.ecobrancamobile","track":"alpha","requestBody":{"track":"alpha","releases":[{"versionCodes":["271563824"],"inAppUpdatePriority":0,"status":"completed"}]}}
2026-12-01T19:30:57.2515901Z ##[debug]Updated track info: {"track":"alpha","releases":[{"versionCodes":["271563824"],"status":"completed"}]}
2026-12-01T19:30:57.2516520Z ##[debug]Committing the edit transaction in Google Play.
2026-12-01T19:30:57.9530644Z ##[debug]Try to rescue commit enabled.
2026-12-01T19:30:57.9531082Z Try to rescue commit without sending changesNotSentForReview flag.
2026-12-01T19:30:59.9131388Z ##[debug]task result: Failed
2026-12-01T19:30:59.9132340Z ##[error]Error: Target SDK of artifact is too low: 271563824.
2026-12-01T19:30:59.9133170Z ##[debug]Processed: ##vso[task.issue type=error;]Error: Target SDK of artifact is too low: 271563824.
2026-12-01T19:30:59.9134344Z ##[debug]Processed: ##vso[task.complete result=Failed;]Error: Target SDK of artifact is too low: 271563824.
2026-12-01T19:30:59.9202298Z ##[section]Finishing: Upload de App - Faixa Teste Fechado



<img width="1035" height="684" alt="Captura+de+tela+2026-12-01+164216" src="https://github.com/user-attachments/assets/dca6534d-b440-4503-a67e-4b421df06797" />


