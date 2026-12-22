{
  "source": "userInterface",
  "revision": 252,
  "description": null,
  "createdBy": {
    "displayName": "Rafael Augusto Soares",
    "url": "https://devops.caixa/projetos/_apis/Identities/5bea3596-bbbe-4b3c-a3c5-943cc01bc0c6",
    "_links": {
      "avatar": {
        "href": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xMDMxMDc"
      }
    },
    "id": "5bea3596-bbbe-4b3c-a3c5-943cc01bc0c6",
    "uniqueName": "CORPCAIXA\\c112141",
    "imageUrl": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xMDMxMDc",
    "descriptor": "win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xMDMxMDc"
  },
  "createdOn": "2020-09-14T19:10:19.887Z",
  "modifiedBy": {
    "displayName": "Ricardo Lopes de Bastos",
    "url": "https://devops.caixa/projetos/_apis/Identities/b584acd0-1eee-47b0-a232-aa6da1aa1427",
    "_links": {
      "avatar": {
        "href": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xMTczNDQ1"
      }
    },
    "id": "b584acd0-1eee-47b0-a232-aa6da1aa1427",
    "uniqueName": "CORPCAIXA\\p791314",
    "imageUrl": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xMTczNDQ1",
    "descriptor": "win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xMTczNDQ1"
  },
  "modifiedOn": "2026-10-16T01:57:36.12Z",
  "isDeleted": false,
  "variables": {
    "CGC_UNIDADE_DES": {
      "value": "7390"
    },
    "CGC_UNIDADE_OPS": {
      "value": "7259"
    },
    "DB_PASSWORD": {
      "value": null,
      "isSecret": true
    },
    "DEPLOY": {
      "value": "sample-jmeter"
    },
    "http_context_additional": {
      "value": ""
    },
    "http_context_default": {
      "value": "fes-web"
    },
    "http_sso": {
      "value": "no"
    },
    "is_destroy": {
      "value": ""
    },
    "NAMESPACE": {
      "value": "jmeter"
    },
    "OKD_API": {
      "value": "https://25.128.0.1:443"
    },
    "OKD_INSECURE": {
      "value": "true"
    },
    "OKD_TOKEN": {
      "value": null,
      "isSecret": true
    },
    "produto_nome_vm": {
      "value": "Jboss EAP"
    },
    "produto_versao_vm": {
      "value": "7.1"
    },
    "sistema_nome": {
      "value": "sifes-internet"
    },
    "site": {
      "value": "ctc_nprd"
    },
    "tf_var_template_name": {
      "value": "eap71-jdk8-apache24-rhel79-v012_CLONE"
    },
    "URL_APM_SERVER": {
      "value": "http://apm-server-devops.produtos.caixa"
    },
    "URL_DEPLOY": {
      "value": "nexus.com"
    },
    "URL_REWRITE": {
      "value": "fies\\.caixa\\.gov\\.br"
    },
    "USE_WMQ": {
      "value": "no"
    },
    "VERSAO": {
      "value": "$(Build.BuildNumber)"
    },
    "vm_destroy_before_create": {
      "value": "",
      "allowOverride": true
    },
    "vm_servers_recreate": {
      "value": "",
      "allowOverride": true
    }
  },
  "variableGroups": [
    28,
    54,
    55,
    262,
    2717,
    2916,
    366
  ],
  "environments": [
    {
      "id": 912,
      "name": "EC DES",
      "rank": 1,
      "owner": {
        "displayName": "Rafael Augusto Soares",
        "url": "https://devops.caixa/projetos/_apis/Identities/5bea3596-bbbe-4b3c-a3c5-943cc01bc0c6",
        "_links": {
          "avatar": {
            "href": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xMDMxMDc"
          }
        },
        "id": "5bea3596-bbbe-4b3c-a3c5-943cc01bc0c6",
        "uniqueName": "CORPCAIXA\\c112141",
        "imageUrl": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xMDMxMDc",
        "descriptor": "win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xMDMxMDc"
      },
      "variables": {
        "sistema_ambiente": {
          "value": "des"
        },
        "URL_ALIAS": {
          "value": "sifes-internet.esteiras.des.caixa"
        },
        "URL_CUSTOMIZADA": {
          "value": "sifes-internet.esteiras.des.caixa"
        },
        "URL_REDIRECT": {
          "value": "sifes-internet.esteiras.des.caixa"
        },
        "URL_REWRITE": {
          "value": "sifes-internet\\.esteiras\\.des\\.caixa"
        }
      },
      "variableGroups": [
        339,
        558,
        2648,
        2105
      ],
      "preDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": true,
            "isNotificationOn": false,
            "id": 3008
          }
        ],
        "approvalOptions": {
          "requiredApproverCount": null,
          "releaseCreatorCanBeApprover": false,
          "autoTriggeredAndPreviousEnvironmentApprovedCanBeSkipped": false,
          "enforceIdentityRevalidation": false,
          "timeoutInMinutes": 0,
          "executionOrder": "beforeGates"
        }
      },
      "deployStep": {
        "id": 3015
      },
      "postDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": true,
            "isNotificationOn": false,
            "id": 3016
          }
        ],
        "approvalOptions": {
          "requiredApproverCount": null,
          "releaseCreatorCanBeApprover": false,
          "autoTriggeredAndPreviousEnvironmentApprovedCanBeSkipped": false,
          "enforceIdentityRevalidation": false,
          "timeoutInMinutes": 0,
          "executionOrder": "afterSuccessfulGates"
        }
      },
      "deployPhases": [
        {
          "deploymentInput": {
            "parallelExecution": {
              "parallelExecutionType": "none"
            },
            "agentSpecification": null,
            "skipArtifactsDownload": false,
            "artifactsDownloadInput": {
              "downloadInputs": []
            },
            "queueId": 10,
            "demands": [],
            "enableAccessToken": true,
            "timeoutInMinutes": 0,
            "jobCancelTimeoutInMinutes": 1,
            "condition": "succeeded()",
            "overrideInputs": {}
          },
          "rank": 1,
          "phaseType": "agentBasedDeployment",
          "name": "Agent job",
          "refName": null,
          "workflowTasks": [
            {
              "environment": {},
              "taskId": "6f78f1ae-aa21-46be-9023-4a1e6c930fa9",
              "version": "1.*",
              "name": "Recupera Donwload Secure File Default NPRD",
              "refName": "",
              "enabled": true,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {}
            },
            {
              "environment": {},
              "taskId": "2a6ca863-f2ce-4f4d-8bcb-15e64608ec4b",
              "version": "1.*",
              "name": "Download secure file",
              "refName": "",
              "enabled": true,
              "alwaysRun": false,
              "continueOnError": false,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "task",
              "overrideInputs": {},
              "condition": "succeeded()",
              "inputs": {
                "secureFile": "a6987713-136a-46ee-9a93-bcb728bfa64d",
                "retryCount": "8",
                "socketTimeout": ""
              }
            },
            {
              "environment": {},
              "taskId": "2a6ca863-f2ce-4f4d-8bcb-15e64608ec4b",
              "version": "1.*",
              "name": "Download secure file",
              "refName": "",
              "enabled": true,
              "alwaysRun": false,
              "continueOnError": false,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "task",
              "overrideInputs": {},
              "condition": "succeeded()",
              "inputs": {
                "secureFile": "70f9f420-6405-441a-b5c1-7dc0739ac512",
                "retryCount": "8",
                "socketTimeout": ""
              }
            },
            {
              "environment": {},
              "taskId": "2a6ca863-f2ce-4f4d-8bcb-15e64608ec4b",
              "version": "1.*",
              "name": "Download secure file",
              "refName": "",
              "enabled": true,
              "alwaysRun": false,
              "continueOnError": false,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "task",
              "overrideInputs": {},
              "condition": "succeeded()",
              "inputs": {
                "secureFile": "b5bb8ca2-0263-4c9a-bbae-bafdcafde2da",
                "retryCount": "8",
                "socketTimeout": ""
              }
            },
            {
              "environment": {},
              "taskId": "2a6ca863-f2ce-4f4d-8bcb-15e64608ec4b",
              "version": "1.*",
              "name": "Download secure file",
              "refName": "",
              "enabled": true,
              "alwaysRun": false,
              "continueOnError": false,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "task",
              "overrideInputs": {},
              "condition": "succeeded()",
              "inputs": {
                "secureFile": "62209d1c-9476-4f5e-ae90-1d9dca326a18",
                "retryCount": "8",
                "socketTimeout": ""
              }
            },
            {
              "environment": {},
              "taskId": "eb88aa5b-8d4c-465f-ad16-272e013498c3",
              "version": "2.*",
              "name": "Cria_VM_Terraform",
              "refName": "",
              "enabled": true,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {
                "AZPAT": "$(AZPAT)",
                "AZUSER": "$(AZUSER)",
                "CGC_UNIDADE_DES": "$(CGC_UNIDADE_DES)",
                "CGC_UNIDADE_OPS": "$(CGC_UNIDADE_OPS)",
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)",
                "tf_var_quant": "$(tf_var_quant)",
                "TOKEN_INFRAFACIL_MUDANCA": "$(TOKEN_INFRAFACIL_MUDANCA)",
                "VALIDA_VEC": "$(VALIDA_VEC)",
                "vm_destroy_before_create": "$(vm_destroy_before_create)",
                "vm_servers_recreate": "$(vm_servers_recreate)"
              }
            },
            {
              "environment": {},
              "taskId": "7a79e771-fefb-48ad-94de-3041b4fe2b04",
              "version": "14.*",
              "name": "Recupera_Pacote_AlteraConfig",
              "refName": "",
              "enabled": true,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {
                "AMBIENTE": "$(AMBIENTE)",
                "AZPAT": "$(AZPAT)",
                "AZUSER": "$(AZUSER)",
                "HASH_BUILD": "$(HASH_BUILD)",
                "HASH_RELEASE": "$(HASH_RELEASE)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "SITE": "$(SITE)",
                "URL_DEPLOY": "$(URL_DEPLOY)"
              }
            },
            {
              "environment": {},
              "taskId": "8393f172-f35f-4494-96c4-677c40a11b16",
              "version": "1.*",
              "name": "VALIDA_XML_JBOSS ",
              "refName": "",
              "enabled": true,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {}
            },
            {
              "environment": {},
              "taskId": "94ec2736-b3e6-41fe-b59d-6206677c5ce0",
              "version": "1.*",
              "name": "LOGS",
              "refName": "",
              "enabled": true,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {
                "AZPAT": "$(AZPAT)",
                "AZUSER": "$(AZUSER)",
                "branch_name": "",
                "CGC_UNIDADE_DES": "$(CGC_UNIDADE_DES)",
                "CGC_UNIDADE_OPS": "$(CGC_UNIDADE_OPS)",
                "DIR_LOGS": "$(DIR_LOGS)",
                "git_folder_name": "$(DIR_LOGS)",
                "GRAYLOG_PASSWORD": "$(GRAYLOG_PASSWORD)",
                "repository_url": "$(REPOSITORY_LOGS)",
                "SISTEMAAMBIENTE": "$(CGC_UNIDADE_DES)",
                "SISTEMANOME": "$(SISTEMANOME)",
                "SITE": "$(SITE)",
                "UNIDADE": "$(UNIDADE)"
              }
            },
            {
              "environment": {},
              "taskId": "1baa23cc-13c9-4bde-902f-95f156cc2e4a",
              "version": "5.*",
              "name": "Configura_JBOSS_INSTALA_MONITORACAO ",
              "refName": "",
              "enabled": false,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {
                "CGC_UNIDADE_DES": "7390",
                "CGC_UNIDADE_OPS": "7259",
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "http_sso": "$(http_sso)",
                "quantidade_vm": "$(quantidade_vm)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)",
                "UNIDADE": "$(UNIDADE)"
              }
            },
            {
              "environment": {},
              "taskId": "a6907575-c85f-4913-b9b3-262ee5ba7147",
              "version": "1.*",
              "name": "Configura_APACHE_LOCAL",
              "refName": "",
              "enabled": true,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {
                "apache_local": "$(apache_local)",
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "http_context_additional": "$(http_context_additional)",
                "http_context_default": "$(http_context_default)",
                "http_sso": "$(http_sso)",
                "quantidade_vm": "$(quantidade_vm)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)"
              }
            },
            {
              "environment": {},
              "taskId": "dbb7b104-e39c-45ae-9ea3-792ebf057290",
              "version": "1.*",
              "name": "DEPLOY_SECURE_FILES_VM",
              "refName": "",
              "enabled": true,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)"
              }
            },
            {
              "environment": {},
              "taskId": "bfa2ef99-8aea-46f9-a7a6-e13e39bb5db6",
              "version": "4.*",
              "name": "Deploy_Config_Pacote_JBOSS ",
              "refName": "",
              "enabled": true,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {
                "AZPAT": "$(AZPAT)",
                "AZUSER": "$(AZUSER)",
                "coProjeto": "$(coProjeto)",
                "coVersaoProjetoInspecao": "$(coVersaoProjetoInspecao)",
                "dhGeracaoPacote": "$(dhGeracaoPacote)",
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HASH_BUILD": "$(HASH_BUILD)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "http_context_additional": "$(http_context_additional)",
                "http_context_default": "$(http_context_default)",
                "INFRAFACIL": "$(INFRAFACIL)",
                "JKS_FILE_PATH": "$(JKS_FILE_PATH)",
                "noPacoteImplantacao": "$(noPacoteImplantacao)",
                "noUrlPacoteImplantacao": "$(noUrlPacoteImplantacao)",
                "quantidade_vm": "$(quantidade_vm)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)",
                "URL_DEPLOY": "$(URL_DEPLOY)",
                "USE_WMQ": "$(USE_WMQ)"
              }
            }
          ]
        }
      ],
      "environmentOptions": {
        "emailNotificationType": "OnlyOnFailure",
        "emailRecipients": "release.environment.owner;release.creator",
        "skipArtifactsDownload": false,
        "timeoutInMinutes": 0,
        "enableAccessToken": false,
        "publishDeploymentStatus": true,
        "badgeEnabled": false,
        "autoLinkWorkItems": false,
        "pullRequestDeploymentEnabled": false
      },
      "demands": [],
      "conditions": [
        {
          "name": "ReleaseStarted",
          "conditionType": "event",
          "value": ""
        }
      ],
      "executionPolicy": {
        "concurrencyCount": 1,
        "queueDepthCount": 0
      },
      "schedules": [],
      "currentRelease": {
        "id": 540785,
        "url": "https://devops.caixa/projetos/98fe0311-ffd2-418a-9d0d-507043380abd/_apis/Release/releases/540785",
        "_links": {}
      },
      "retentionPolicy": {
        "daysToKeep": 30,
        "releasesToKeep": 3,
        "retainBuild": true
      },
      "processParameters": {},
      "properties": {
        "LinkBoardsWorkItems": {
          "$type": "System.Boolean",
          "$value": false
        }
      },
      "preDeploymentGates": {
        "id": 0,
        "gatesOptions": null,
        "gates": []
      },
      "postDeploymentGates": {
        "id": 0,
        "gatesOptions": null,
        "gates": []
      },
      "environmentTriggers": [],
      "badgeUrl": "https://devops.caixa/projetos/_apis/public/Release/badge/98fe0311-ffd2-418a-9d0d-507043380abd/233/912"
    },
    {
      "id": 913,
      "name": "EC TQS",
      "rank": 3,
      "owner": {
        "displayName": "Rafael Augusto Soares",
        "url": "https://devops.caixa/projetos/_apis/Identities/5bea3596-bbbe-4b3c-a3c5-943cc01bc0c6",
        "_links": {
          "avatar": {
            "href": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xMDMxMDc"
          }
        },
        "id": "5bea3596-bbbe-4b3c-a3c5-943cc01bc0c6",
        "uniqueName": "CORPCAIXA\\c112141",
        "imageUrl": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xMDMxMDc",
        "descriptor": "win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xMDMxMDc"
      },
      "variables": {
        "sistema_ambiente": {
          "value": "tqs"
        },
        "URL_ALIAS": {
          "value": "sifes-internet.esteiras.tqs.caixa"
        },
        "URL_CUSTOMIZADA": {
          "value": "sifes-internet.esteiras.tqs.caixa"
        },
        "URL_REDIRECT": {
          "value": "sifes-internet.esteiras.tqs.caixa"
        },
        "URL_REWRITE": {
          "value": "sifes-internet\\.esteiras\\.tqs\\.caixa"
        }
      },
      "variableGroups": [
        2648,
        2105,
        1259,
        6999
      ],
      "preDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": true,
            "isNotificationOn": false,
            "id": 3009
          }
        ],
        "approvalOptions": {
          "requiredApproverCount": null,
          "releaseCreatorCanBeApprover": false,
          "autoTriggeredAndPreviousEnvironmentApprovedCanBeSkipped": false,
          "enforceIdentityRevalidation": false,
          "timeoutInMinutes": 0,
          "executionOrder": "beforeGates"
        }
      },
      "deployStep": {
        "id": 3014
      },
      "postDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": true,
            "isNotificationOn": false,
            "id": 3017
          }
        ],
        "approvalOptions": {
          "requiredApproverCount": null,
          "releaseCreatorCanBeApprover": false,
          "autoTriggeredAndPreviousEnvironmentApprovedCanBeSkipped": false,
          "enforceIdentityRevalidation": false,
          "timeoutInMinutes": 0,
          "executionOrder": "afterSuccessfulGates"
        }
      },
      "deployPhases": [
        {
          "deploymentInput": {
            "parallelExecution": {
              "parallelExecutionType": "none"
            },
            "agentSpecification": null,
            "skipArtifactsDownload": false,
            "artifactsDownloadInput": {
              "downloadInputs": []
            },
            "queueId": 10,
            "demands": [],
            "enableAccessToken": true,
            "timeoutInMinutes": 0,
            "jobCancelTimeoutInMinutes": 1,
            "condition": "succeeded()",
            "overrideInputs": {}
          },
          "rank": 1,
          "phaseType": "agentBasedDeployment",
          "name": "Agent job",
          "refName": null,
          "workflowTasks": [
            {
              "environment": {},
              "taskId": "6f78f1ae-aa21-46be-9023-4a1e6c930fa9",
              "version": "1.*",
              "name": "Recupera Donwload Secure File Default NPRD",
              "refName": "",
              "enabled": true,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {}
            },
            {
              "environment": {},
              "taskId": "2a6ca863-f2ce-4f4d-8bcb-15e64608ec4b",
              "version": "1.*",
              "name": "Download secure file",
              "refName": "",
              "enabled": true,
              "alwaysRun": false,
              "continueOnError": false,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "task",
              "overrideInputs": {},
              "condition": "succeeded()",
              "inputs": {
                "secureFile": "a6987713-136a-46ee-9a93-bcb728bfa64d",
                "retryCount": "8",
                "socketTimeout": ""
              }
            },
            {
              "environment": {},
              "taskId": "2a6ca863-f2ce-4f4d-8bcb-15e64608ec4b",
              "version": "1.*",
              "name": "Download secure file",
              "refName": "",
              "enabled": true,
              "alwaysRun": false,
              "continueOnError": false,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "task",
              "overrideInputs": {},
              "condition": "succeeded()",
              "inputs": {
                "secureFile": "b5bb8ca2-0263-4c9a-bbae-bafdcafde2da",
                "retryCount": "8",
                "socketTimeout": ""
              }
            },
            {
              "environment": {},
              "taskId": "2a6ca863-f2ce-4f4d-8bcb-15e64608ec4b",
              "version": "1.*",
              "name": "Download secure file",
              "refName": "",
              "enabled": true,
              "alwaysRun": false,
              "continueOnError": false,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "task",
              "overrideInputs": {},
              "condition": "succeeded()",
              "inputs": {
                "secureFile": "70f9f420-6405-441a-b5c1-7dc0739ac512",
                "retryCount": "8",
                "socketTimeout": ""
              }
            },
            {
              "environment": {},
              "taskId": "eb88aa5b-8d4c-465f-ad16-272e013498c3",
              "version": "2.*",
              "name": "Cria_VM_Terraform",
              "refName": "",
              "enabled": true,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {
                "AZPAT": "$(AZPAT)",
                "AZUSER": "$(AZUSER)",
                "CGC_UNIDADE_DES": "$(CGC_UNIDADE_DES)",
                "CGC_UNIDADE_OPS": "$(CGC_UNIDADE_OPS)",
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)",
                "tf_var_quant": "$(tf_var_quant)",
                "TOKEN_INFRAFACIL_MUDANCA": "$(TOKEN_INFRAFACIL_MUDANCA)",
                "VALIDA_VEC": "$(VALIDA_VEC)",
                "vm_destroy_before_create": "$(vm_destroy_before_create)",
                "vm_servers_recreate": "$(vm_servers_recreate)"
              }
            },
            {
              "environment": {},
              "taskId": "7a79e771-fefb-48ad-94de-3041b4fe2b04",
              "version": "14.*",
              "name": "Recupera_Pacote_AlteraConfig",
              "refName": "",
              "enabled": true,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {
                "AMBIENTE": "$(AMBIENTE)",
                "AZPAT": "$(AZPAT)",
                "AZUSER": "$(AZUSER)",
                "HASH_BUILD": "$(HASH_BUILD)",
                "HASH_RELEASE": "$(HASH_RELEASE)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "SITE": "$(SITE)",
                "URL_DEPLOY": "$(URL_DEPLOY)"
              }
            },
            {
              "environment": {},
              "taskId": "8393f172-f35f-4494-96c4-677c40a11b16",
              "version": "1.*",
              "name": "VALIDA_XML_JBOSS ",
              "refName": "",
              "enabled": true,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {}
            },
            {
              "environment": {},
              "taskId": "94ec2736-b3e6-41fe-b59d-6206677c5ce0",
              "version": "1.*",
              "name": "LOGS",
              "refName": "",
              "enabled": true,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {
                "AZPAT": "$(AZPAT)",
                "AZUSER": "$(AZUSER)",
                "branch_name": "",
                "CGC_UNIDADE_DES": "$(CGC_UNIDADE_DES)",
                "CGC_UNIDADE_OPS": "$(CGC_UNIDADE_OPS)",
                "DIR_LOGS": "$(DIR_LOGS)",
                "git_folder_name": "$(DIR_LOGS)",
                "GRAYLOG_PASSWORD": "$(GRAYLOG_PASSWORD)",
                "repository_url": "$(REPOSITORY_LOGS)",
                "SISTEMAAMBIENTE": "$(CGC_UNIDADE_DES)",
                "SISTEMANOME": "$(SISTEMANOME)",
                "SITE": "$(SITE)",
                "UNIDADE": "$(UNIDADE)"
              }
            },
            {
              "environment": {},
              "taskId": "1baa23cc-13c9-4bde-902f-95f156cc2e4a",
              "version": "5.*",
              "name": "Configura_JBOSS_INSTALA_MONITORACAO ",
              "refName": "",
              "enabled": false,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {
                "CGC_UNIDADE_DES": "7390",
                "CGC_UNIDADE_OPS": "7259",
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "http_sso": "$(http_sso)",
                "quantidade_vm": "$(quantidade_vm)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)",
                "UNIDADE": "$(UNIDADE)"
              }
            },
            {
              "environment": {},
              "taskId": "a6907575-c85f-4913-b9b3-262ee5ba7147",
              "version": "1.*",
              "name": "Configura_APACHE_LOCAL",
              "refName": "",
              "enabled": true,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {
                "apache_local": "$(apache_local)",
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "http_context_additional": "$(http_context_additional)",
                "http_context_default": "$(http_context_default)",
                "http_sso": "$(http_sso)",
                "quantidade_vm": "$(quantidade_vm)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)"
              }
            },
            {
              "environment": {},
              "taskId": "dbb7b104-e39c-45ae-9ea3-792ebf057290",
              "version": "1.*",
              "name": "DEPLOY_SECURE_FILES_VM",
              "refName": "",
              "enabled": true,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)"
              }
            },
            {
              "environment": {},
              "taskId": "bfa2ef99-8aea-46f9-a7a6-e13e39bb5db6",
              "version": "4.*",
              "name": "Deploy_Config_Pacote_JBOSS",
              "refName": "",
              "enabled": true,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {
                "AZPAT": "$(AZPAT)",
                "AZUSER": "$(AZUSER)",
                "coProjeto": "$(coProjeto)",
                "coVersaoProjetoInspecao": "$(coVersaoProjetoInspecao)",
                "dhGeracaoPacote": "$(dhGeracaoPacote)",
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HASH_BUILD": "$(HASH_BUILD)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "http_context_additional": "$(http_context_additional)",
                "http_context_default": "$(http_context_default)",
                "INFRAFACIL": "$(INFRAFACIL)",
                "JKS_FILE_PATH": "$(JKS_FILE_PATH)",
                "noPacoteImplantacao": "$(noPacoteImplantacao)",
                "noUrlPacoteImplantacao": "$(noUrlPacoteImplantacao)",
                "quantidade_vm": "$(quantidade_vm)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)",
                "URL_DEPLOY": "$(URL_DEPLOY)",
                "USE_WMQ": "$(USE_WMQ)"
              }
            }
          ]
        }
      ],
      "environmentOptions": {
        "emailNotificationType": "OnlyOnFailure",
        "emailRecipients": "release.environment.owner;release.creator",
        "skipArtifactsDownload": false,
        "timeoutInMinutes": 0,
        "enableAccessToken": false,
        "publishDeploymentStatus": true,
        "badgeEnabled": false,
        "autoLinkWorkItems": false,
        "pullRequestDeploymentEnabled": false
      },
      "demands": [],
      "conditions": [
        {
          "name": "QA-PERFORMANCE-CUSTOM",
          "conditionType": "environmentState",
          "value": "4"
        }
      ],
      "executionPolicy": {
        "concurrencyCount": 1,
        "queueDepthCount": 0
      },
      "schedules": [],
      "currentRelease": {
        "id": 540785,
        "url": "https://devops.caixa/projetos/98fe0311-ffd2-418a-9d0d-507043380abd/_apis/Release/releases/540785",
        "_links": {}
      },
      "retentionPolicy": {
        "daysToKeep": 30,
        "releasesToKeep": 3,
        "retainBuild": true
      },
      "processParameters": {},
      "properties": {
        "LinkBoardsWorkItems": {
          "$type": "System.Boolean",
          "$value": false
        }
      },
      "preDeploymentGates": {
        "id": 0,
        "gatesOptions": null,
        "gates": []
      },
      "postDeploymentGates": {
        "id": 0,
        "gatesOptions": null,
        "gates": []
      },
      "environmentTriggers": [],
      "badgeUrl": "https://devops.caixa/projetos/_apis/public/Release/badge/98fe0311-ffd2-418a-9d0d-507043380abd/233/913"
    },
    {
      "id": 915,
      "name": "EC PRD",
      "rank": 5,
      "owner": {
        "displayName": "Rafael Augusto Soares",
        "url": "https://devops.caixa/projetos/_apis/Identities/5bea3596-bbbe-4b3c-a3c5-943cc01bc0c6",
        "_links": {
          "avatar": {
            "href": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xMDMxMDc"
          }
        },
        "id": "5bea3596-bbbe-4b3c-a3c5-943cc01bc0c6",
        "uniqueName": "CORPCAIXA\\c112141",
        "imageUrl": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xMDMxMDc",
        "descriptor": "win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xMDMxMDc"
      },
      "variables": {
        "ambiente": {
          "value": "PRD"
        },
        "sistema_ambiente": {
          "value": "prd"
        },
        "site": {
          "value": "ctc_npcn"
        },
        "URL_ALIAS": {
          "value": "sifes-internet.esteiras.caixa"
        },
        "URL_CUSTOMIZADA": {
          "value": "sifes-internet.esteiras.caixa"
        },
        "URL_REDIRECT": {
          "value": "fies.caixa.gov.br"
        }
      },
      "variableGroups": [
        2107,
        2722,
        2219,
        18105
      ],
      "preDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": false,
            "isNotificationOn": false,
            "approver": {
              "displayName": "[Caixa]\\.Aprovador",
              "url": "https://devops.caixa/projetos/_apis/Identities/a7dc3cad-2f6a-47c3-a4d8-43c77eb319c7",
              "_links": {
                "avatar": {
                  "href": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/vssgp.Uy0xLTktMTU1MTM3NDI0NS0xMDQ1OTc0MTgyLTQwMjExMDI0MTMtMjM2MjU0NzEzMy01NDU5MTE3NzktMS0yMDc2MDQxNjg4LTMyOTY0MDAxOTUtMjgwOTcwOTA4Mi0yOTk0ODU1MDQw"
                }
              },
              "id": "a7dc3cad-2f6a-47c3-a4d8-43c77eb319c7",
              "uniqueName": "vstfs:///Classification/TeamProject/98fe0311-ffd2-418a-9d0d-507043380abd\\.Aprovador",
              "imageUrl": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/vssgp.Uy0xLTktMTU1MTM3NDI0NS0xMDQ1OTc0MTgyLTQwMjExMDI0MTMtMjM2MjU0NzEzMy01NDU5MTE3NzktMS0yMDc2MDQxNjg4LTMyOTY0MDAxOTUtMjgwOTcwOTA4Mi0yOTk0ODU1MDQw",
              "isContainer": true,
              "descriptor": "vssgp.Uy0xLTktMTU1MTM3NDI0NS0xMDQ1OTc0MTgyLTQwMjExMDI0MTMtMjM2MjU0NzEzMy01NDU5MTE3NzktMS0yMDc2MDQxNjg4LTMyOTY0MDAxOTUtMjgwOTcwOTA4Mi0yOTk0ODU1MDQw"
            },
            "id": 10000
          }
        ],
        "approvalOptions": {
          "requiredApproverCount": null,
          "releaseCreatorCanBeApprover": true,
          "autoTriggeredAndPreviousEnvironmentApprovedCanBeSkipped": false,
          "enforceIdentityRevalidation": false,
          "timeoutInMinutes": 0,
          "executionOrder": "beforeGates"
        }
      },
      "deployStep": {
        "id": 3012
      },
      "postDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": true,
            "isNotificationOn": false,
            "id": 3019
          }
        ],
        "approvalOptions": {
          "requiredApproverCount": null,
          "releaseCreatorCanBeApprover": false,
          "autoTriggeredAndPreviousEnvironmentApprovedCanBeSkipped": false,
          "enforceIdentityRevalidation": false,
          "timeoutInMinutes": 0,
          "executionOrder": "afterSuccessfulGates"
        }
      },
      "deployPhases": [
        {
          "deploymentInput": {
            "parallelExecution": {
              "parallelExecutionType": "none"
            },
            "agentSpecification": null,
            "skipArtifactsDownload": false,
            "artifactsDownloadInput": {
              "downloadInputs": []
            },
            "queueId": 10,
            "demands": [],
            "enableAccessToken": true,
            "timeoutInMinutes": 0,
            "jobCancelTimeoutInMinutes": 1,
            "condition": "succeeded()",
            "overrideInputs": {}
          },
          "rank": 1,
          "phaseType": "agentBasedDeployment",
          "name": "Agent job",
          "refName": null,
          "workflowTasks": [
            {
              "environment": {},
              "taskId": "2a6ca863-f2ce-4f4d-8bcb-15e64608ec4b",
              "version": "1.*",
              "name": "Download secure file",
              "refName": "caCertificate",
              "enabled": true,
              "alwaysRun": false,
              "continueOnError": false,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "task",
              "overrideInputs": {},
              "condition": "succeeded()",
              "inputs": {
                "secureFile": "4a93f195-b8bd-45b1-9a99-76b83dc3150e",
                "retryCount": "8",
                "socketTimeout": ""
              }
            },
            {
              "environment": {},
              "taskId": "2a6ca863-f2ce-4f4d-8bcb-15e64608ec4b",
              "version": "1.*",
              "name": "Download secure file",
              "refName": "",
              "enabled": true,
              "alwaysRun": false,
              "continueOnError": false,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "task",
              "overrideInputs": {},
              "condition": "succeeded()",
              "inputs": {
                "secureFile": "9cf5f41b-d81b-4023-8935-e384307c3fdd",
                "retryCount": "8",
                "socketTimeout": ""
              }
            },
            {
              "environment": {},
              "taskId": "2a6ca863-f2ce-4f4d-8bcb-15e64608ec4b",
              "version": "1.*",
              "name": "Download secure file",
              "refName": "",
              "enabled": true,
              "alwaysRun": false,
              "continueOnError": false,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "task",
              "overrideInputs": {},
              "condition": "succeeded()",
              "inputs": {
                "secureFile": "6331b1a2-7296-4788-9529-b057d8a81d4f",
                "retryCount": "8",
                "socketTimeout": ""
              }
            },
            {
              "environment": {},
              "taskId": "2a6ca863-f2ce-4f4d-8bcb-15e64608ec4b",
              "version": "1.*",
              "name": "Download secure file",
              "refName": "",
              "enabled": true,
              "alwaysRun": false,
              "continueOnError": false,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "task",
              "overrideInputs": {},
              "condition": "succeeded()",
              "inputs": {
                "secureFile": "7b4a2a11-5617-4d4b-9675-58eed5f17e01",
                "retryCount": "8",
                "socketTimeout": ""
              }
            },
            {
              "environment": {},
              "taskId": "eb88aa5b-8d4c-465f-ad16-272e013498c3",
              "version": "2.*",
              "name": "Cria_VM_Terraform",
              "refName": "",
              "enabled": true,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {
                "AZPAT": "$(AZPAT)",
                "AZUSER": "$(AZUSER)",
                "CGC_UNIDADE_DES": "$(CGC_UNIDADE_DES)",
                "CGC_UNIDADE_OPS": "$(CGC_UNIDADE_OPS)",
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)",
                "tf_var_quant": "$(tf_var_quant)",
                "TOKEN_INFRAFACIL_MUDANCA": "$(TOKEN_INFRAFACIL_MUDANCA)",
                "VALIDA_VEC": "$(VALIDA_VEC)",
                "vm_destroy_before_create": "$(vm_destroy_before_create)",
                "vm_servers_recreate": "$(vm_servers_recreate)"
              }
            },
            {
              "environment": {},
              "taskId": "6c731c3c-3c68-459a-a5c9-bde6e6595b5b",
              "version": "3.*",
              "name": "Exportando as variáveis do arquivo Trust Store",
              "refName": "",
              "enabled": true,
              "alwaysRun": false,
              "continueOnError": false,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "task",
              "overrideInputs": {},
              "condition": "succeeded()",
              "inputs": {
                "targetType": "inline",
                "filePath": "",
                "arguments": "",
                "script": "JKS_FILE=`basename $(caCertificate.secureFilePath)`\nJKS_FILE_PATH=`echo $(caCertificate.secureFilePath)`\n\necho \"##vso[task.setvariable variable=JKS_FILE]$JKS_FILE\"\necho \"##vso[task.setvariable variable=JKS_FILE_PATH]$JKS_FILE_PATH\"",
                "workingDirectory": "",
                "failOnStderr": "false",
                "bashEnvValue": ""
              }
            },
            {
              "environment": {},
              "taskId": "7a79e771-fefb-48ad-94de-3041b4fe2b04",
              "version": "15.*",
              "name": "Recupera_Pacote_AlteraConfig",
              "refName": "",
              "enabled": true,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {
                "AMBIENTE": "$(AMBIENTE)",
                "AZPAT": "$(AZPAT)",
                "AZUSER": "$(AZUSER)",
                "HASH_BUILD": "$(HASH_BUILD)",
                "HASH_RELEASE": "$(HASH_RELEASE)",
                "REPO_FINAL_NAME": "$(REPO_FINAL_NAME)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "SITE": "$(SITE)",
                "URL_DEPLOY": "$(URL_DEPLOY)"
              }
            },
            {
              "environment": {},
              "taskId": "8393f172-f35f-4494-96c4-677c40a11b16",
              "version": "1.*",
              "name": "VALIDA_XML_JBOSS ",
              "refName": "",
              "enabled": true,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {}
            },
            {
              "environment": {},
              "taskId": "94ec2736-b3e6-41fe-b59d-6206677c5ce0",
              "version": "1.*",
              "name": "LOGS",
              "refName": "",
              "enabled": true,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {
                "AZPAT": "$(AZPAT)",
                "AZUSER": "$(AZUSER)",
                "branch_name": "",
                "CGC_UNIDADE_DES": "$(CGC_UNIDADE_DES)",
                "CGC_UNIDADE_OPS": "$(CGC_UNIDADE_OPS)",
                "DIR_LOGS": "$(DIR_LOGS)",
                "git_folder_name": "$(DIR_LOGS)",
                "GRAYLOG_PASSWORD": "$(GRAYLOG_PASSWORD)",
                "repository_url": "$(REPOSITORY_LOGS)",
                "SISTEMAAMBIENTE": "$(CGC_UNIDADE_DES)",
                "SISTEMANOME": "$(SISTEMANOME)",
                "SITE": "$(SITE)",
                "UNIDADE": "$(UNIDADE)"
              }
            },
            {
              "environment": {},
              "taskId": "bbb79e2a-d884-487e-b555-bc61ad78873f",
              "version": "1.*",
              "name": "NFS",
              "refName": "",
              "enabled": false,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {
                "ANSIBLE_VAULT": "$(ANSIBLE_VAULT)",
                "NFS_PATH": "",
                "PW_ALOCAIP": "$(PW_ALOCAIP)",
                "PW_ISILON": "$(PW_ISILON)"
              }
            },
            {
              "environment": {},
              "taskId": "fadb4fdc-c9ba-4956-8550-8acf59c1d3d8",
              "version": "10.*",
              "name": "Cria_VM_Configura_DNS",
              "refName": "",
              "enabled": false,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {
                "CGC_UNIDADE_DES": "$(CGC_UNIDADE_DES)",
                "CGC_UNIDADE_OPS": "$(CGC_UNIDADE_OPS)",
                "control_m": "$(control_m)",
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "quantidade_vm": "$(quantidade_vm)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)",
                "TemplateRelease": "$(TemplateRelease)",
                "vm_cpus": "",
                "vm_memory_mb": ""
              }
            },
            {
              "environment": {},
              "taskId": "1baa23cc-13c9-4bde-902f-95f156cc2e4a",
              "version": "5.*",
              "name": "Configura_JBOSS_INSTALA_MONITORACAO ",
              "refName": "",
              "enabled": true,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {
                "CGC_UNIDADE_DES": "7390",
                "CGC_UNIDADE_OPS": "7259",
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "http_sso": "$(http_sso)",
                "quantidade_vm": "$(quantidade_vm)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)",
                "UNIDADE": "$(UNIDADE)"
              }
            },
            {
              "environment": {},
              "taskId": "cc052d02-9f17-484d-bc64-781ece1622f9",
              "version": "2.*",
              "name": "Configura_APACHE",
              "refName": "",
              "enabled": false,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "http_context_additional": "$(http_context_additional)",
                "http_context_default": "$(http_context_default)",
                "http_sso": "$(http_sso)",
                "quantidade_vm": "$(quantidade_vm)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)"
              }
            },
            {
              "environment": {},
              "taskId": "a6907575-c85f-4913-b9b3-262ee5ba7147",
              "version": "1.*",
              "name": "Configura_APACHE_LOCAL",
              "refName": "",
              "enabled": true,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {
                "apache_local": "$(apache_local)",
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "http_context_additional": "$(http_context_additional)",
                "http_context_default": "$(http_context_default)",
                "http_sso": "$(http_sso)",
                "quantidade_vm": "$(quantidade_vm)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)"
              }
            },
            {
              "environment": {},
              "taskId": "b0a80fe7-0fa9-473a-bf5c-502c881748b6",
              "version": "2.*",
              "name": "Secret_Cert_JKS_JBOSS_Multiple $(AMBIENTE)",
              "refName": "",
              "enabled": false,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {
                "AMBIENTE": "$(AMBIENTE)",
                "KIND_DEPLOY": "$(KIND_DEPLOY)",
                "PROJETO": "$(PROJETO)",
                "REPOSITORIO": "$(REPOSITORIO)",
                "SITE": "$(SITE)"
              }
            },
            {
              "environment": {},
              "taskId": "dbb7b104-e39c-45ae-9ea3-792ebf057290",
              "version": "1.*",
              "name": "DEPLOY_SECURE_FILES_VM $(DIR_ANSIBLE)",
              "refName": "",
              "enabled": true,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)"
              }
            },
            {
              "environment": {},
              "taskId": "bfa2ef99-8aea-46f9-a7a6-e13e39bb5db6",
              "version": "4.*",
              "name": "Deploy_Config_Pacote_JBOSS",
              "refName": "",
              "enabled": true,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {
                "AZPAT": "$(AZPAT)",
                "AZUSER": "$(AZUSER)",
                "coProjeto": "$(coProjeto)",
                "coVersaoProjetoInspecao": "$(coVersaoProjetoInspecao)",
                "dhGeracaoPacote": "$(dhGeracaoPacote)",
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HASH_BUILD": "$(HASH_BUILD)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "http_context_additional": "$(http_context_additional)",
                "http_context_default": "$(http_context_default)",
                "INFRAFACIL": "$(INFRAFACIL)",
                "JKS_FILE_PATH": "$(JKS_FILE_PATH)",
                "noPacoteImplantacao": "$(noPacoteImplantacao)",
                "noUrlPacoteImplantacao": "$(noUrlPacoteImplantacao)",
                "quantidade_vm": "$(quantidade_vm)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)",
                "URL_DEPLOY": "$(URL_DEPLOY)",
                "USE_WMQ": "$(USE_WMQ)"
              }
            }
          ]
        }
      ],
      "environmentOptions": {
        "emailNotificationType": "OnlyOnFailure",
        "emailRecipients": "release.environment.owner;release.creator",
        "skipArtifactsDownload": false,
        "timeoutInMinutes": 0,
        "enableAccessToken": false,
        "publishDeploymentStatus": true,
        "badgeEnabled": false,
        "autoLinkWorkItems": false,
        "pullRequestDeploymentEnabled": false
      },
      "demands": [],
      "conditions": [
        {
          "name": "EC HMP",
          "conditionType": "environmentState",
          "value": "4"
        }
      ],
      "executionPolicy": {
        "concurrencyCount": 1,
        "queueDepthCount": 0
      },
      "schedules": [],
      "currentRelease": {
        "id": 541850,
        "url": "https://devops.caixa/projetos/98fe0311-ffd2-418a-9d0d-507043380abd/_apis/Release/releases/541850",
        "_links": {}
      },
      "retentionPolicy": {
        "daysToKeep": 60,
        "releasesToKeep": 3,
        "retainBuild": true
      },
      "processParameters": {},
      "properties": {
        "LinkBoardsWorkItems": {
          "$type": "System.Boolean",
          "$value": false
        }
      },
      "preDeploymentGates": {
        "id": 0,
        "gatesOptions": null,
        "gates": []
      },
      "postDeploymentGates": {
        "id": 0,
        "gatesOptions": null,
        "gates": []
      },
      "environmentTriggers": [],
      "badgeUrl": "https://devops.caixa/projetos/_apis/public/Release/badge/98fe0311-ffd2-418a-9d0d-507043380abd/233/915"
    },
    {
      "id": 14712,
      "name": "EC HMP",
      "rank": 4,
      "owner": {
        "displayName": "Ricardo Brigagao Lima",
        "url": "https://devops.caixa/projetos/_apis/Identities/53d0b452-9d7a-4af4-8d9b-d7bd564bcb5e",
        "_links": {
          "avatar": {
            "href": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xODYwMjQ1"
          }
        },
        "id": "53d0b452-9d7a-4af4-8d9b-d7bd564bcb5e",
        "uniqueName": "CORPCAIXA\\p752104",
        "imageUrl": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xODYwMjQ1",
        "inactive": true,
        "descriptor": "win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xODYwMjQ1"
      },
      "variables": {
        "sistema_ambiente": {
          "value": "hmp"
        },
        "URL_ALIAS": {
          "value": "sifes-internet.esteiras.hmp.caixa"
        },
        "URL_CUSTOMIZADA": {
          "value": "sifes-internet.esteiras.hmp.caixa"
        },
        "URL_REDIRECT": {
          "value": "sifes-internet.esteiras.hmp.caixa"
        },
        "URL_REWRITE": {
          "value": "sifes-internet\\.esteiras\\.hmp\\.caixa"
        }
      },
      "variableGroups": [
        2648,
        2107,
        2108,
        2232,
        570
      ],
      "preDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": false,
            "isNotificationOn": false,
            "approver": {
              "displayName": "[Caixa]\\.Aprovador",
              "url": "https://devops.caixa/projetos/_apis/Identities/a7dc3cad-2f6a-47c3-a4d8-43c77eb319c7",
              "_links": {
                "avatar": {
                  "href": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/vssgp.Uy0xLTktMTU1MTM3NDI0NS0xMDQ1OTc0MTgyLTQwMjExMDI0MTMtMjM2MjU0NzEzMy01NDU5MTE3NzktMS0yMDc2MDQxNjg4LTMyOTY0MDAxOTUtMjgwOTcwOTA4Mi0yOTk0ODU1MDQw"
                }
              },
              "id": "a7dc3cad-2f6a-47c3-a4d8-43c77eb319c7",
              "uniqueName": "vstfs:///Classification/TeamProject/98fe0311-ffd2-418a-9d0d-507043380abd\\.Aprovador",
              "imageUrl": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/vssgp.Uy0xLTktMTU1MTM3NDI0NS0xMDQ1OTc0MTgyLTQwMjExMDI0MTMtMjM2MjU0NzEzMy01NDU5MTE3NzktMS0yMDc2MDQxNjg4LTMyOTY0MDAxOTUtMjgwOTcwOTA4Mi0yOTk0ODU1MDQw",
              "isContainer": true,
              "descriptor": "vssgp.Uy0xLTktMTU1MTM3NDI0NS0xMDQ1OTc0MTgyLTQwMjExMDI0MTMtMjM2MjU0NzEzMy01NDU5MTE3NzktMS0yMDc2MDQxNjg4LTMyOTY0MDAxOTUtMjgwOTcwOTA4Mi0yOTk0ODU1MDQw"
            },
            "id": 48111
          }
        ],
        "approvalOptions": {
          "requiredApproverCount": null,
          "releaseCreatorCanBeApprover": true,
          "autoTriggeredAndPreviousEnvironmentApprovedCanBeSkipped": false,
          "enforceIdentityRevalidation": false,
          "timeoutInMinutes": 0,
          "executionOrder": "beforeGates"
        }
      },
      "deployStep": {
        "id": 48113
      },
      "postDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": true,
            "isNotificationOn": false,
            "id": 48114
          }
        ],
        "approvalOptions": {
          "requiredApproverCount": null,
          "releaseCreatorCanBeApprover": false,
          "autoTriggeredAndPreviousEnvironmentApprovedCanBeSkipped": false,
          "enforceIdentityRevalidation": false,
          "timeoutInMinutes": 0,
          "executionOrder": "afterSuccessfulGates"
        }
      },
      "deployPhases": [
        {
          "deploymentInput": {
            "parallelExecution": {
              "parallelExecutionType": "none"
            },
            "agentSpecification": null,
            "skipArtifactsDownload": false,
            "artifactsDownloadInput": {
              "downloadInputs": []
            },
            "queueId": 10,
            "demands": [],
            "enableAccessToken": true,
            "timeoutInMinutes": 0,
            "jobCancelTimeoutInMinutes": 1,
            "condition": "succeeded()",
            "overrideInputs": {}
          },
          "rank": 1,
          "phaseType": "agentBasedDeployment",
          "name": "Agent job",
          "refName": null,
          "workflowTasks": [
            {
              "environment": {},
              "taskId": "2a6ca863-f2ce-4f4d-8bcb-15e64608ec4b",
              "version": "1.*",
              "name": "Download secure file",
              "refName": "caCertificate",
              "enabled": true,
              "alwaysRun": false,
              "continueOnError": false,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "task",
              "overrideInputs": {},
              "condition": "succeeded()",
              "inputs": {
                "secureFile": "c8b662b0-6765-46d1-ae98-20e8230ef59d",
                "retryCount": "8",
                "socketTimeout": ""
              }
            },
            {
              "environment": {},
              "taskId": "2a6ca863-f2ce-4f4d-8bcb-15e64608ec4b",
              "version": "1.*",
              "name": "Download secure file",
              "refName": "",
              "enabled": true,
              "alwaysRun": false,
              "continueOnError": false,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "task",
              "overrideInputs": {},
              "condition": "succeeded()",
              "inputs": {
                "secureFile": "6e49efc0-c20c-422f-bc6a-f9fa906d342c",
                "retryCount": "8",
                "socketTimeout": ""
              }
            },
            {
              "environment": {},
              "taskId": "eb88aa5b-8d4c-465f-ad16-272e013498c3",
              "version": "2.*",
              "name": "Cria_VM_Terraform",
              "refName": "",
              "enabled": true,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {
                "AZPAT": "$(AZPAT)",
                "AZUSER": "$(AZUSER)",
                "CGC_UNIDADE_DES": "$(CGC_UNIDADE_DES)",
                "CGC_UNIDADE_OPS": "$(CGC_UNIDADE_OPS)",
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)",
                "tf_var_quant": "$(tf_var_quant)",
                "TOKEN_INFRAFACIL_MUDANCA": "$(TOKEN_INFRAFACIL_MUDANCA)",
                "VALIDA_VEC": "$(VALIDA_VEC)",
                "vm_destroy_before_create": "$(vm_destroy_before_create)",
                "vm_servers_recreate": "$(vm_servers_recreate)"
              }
            },
            {
              "environment": {},
              "taskId": "6c731c3c-3c68-459a-a5c9-bde6e6595b5b",
              "version": "3.*",
              "name": "Exportando as variáveis do arquivo Trust Store",
              "refName": "",
              "enabled": true,
              "alwaysRun": false,
              "continueOnError": false,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "task",
              "overrideInputs": {},
              "condition": "succeeded()",
              "inputs": {
                "targetType": "inline",
                "filePath": "",
                "arguments": "",
                "script": "JKS_FILE=`basename $(caCertificate.secureFilePath)`\nJKS_FILE_PATH=`echo $(caCertificate.secureFilePath)`\n\necho \"##vso[task.setvariable variable=JKS_FILE]$JKS_FILE\"\necho \"##vso[task.setvariable variable=JKS_FILE_PATH]$JKS_FILE_PATH\"",
                "workingDirectory": "",
                "failOnStderr": "false",
                "bashEnvValue": ""
              }
            },
            {
              "environment": {},
              "taskId": "7a79e771-fefb-48ad-94de-3041b4fe2b04",
              "version": "14.*",
              "name": "Recupera_Pacote_AlteraConfig",
              "refName": "",
              "enabled": true,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {
                "AMBIENTE": "$(AMBIENTE)",
                "AZPAT": "$(AZPAT)",
                "AZUSER": "$(AZUSER)",
                "HASH_BUILD": "$(HASH_BUILD)",
                "HASH_RELEASE": "$(HASH_RELEASE)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "SITE": "$(SITE)",
                "URL_DEPLOY": "$(URL_DEPLOY)"
              }
            },
            {
              "environment": {},
              "taskId": "8393f172-f35f-4494-96c4-677c40a11b16",
              "version": "1.*",
              "name": "VALIDA_XML_JBOSS ",
              "refName": "",
              "enabled": true,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {}
            },
            {
              "environment": {},
              "taskId": "94ec2736-b3e6-41fe-b59d-6206677c5ce0",
              "version": "1.*",
              "name": "LOGS",
              "refName": "",
              "enabled": true,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {
                "AZPAT": "$(AZPAT)",
                "AZUSER": "$(AZUSER)",
                "branch_name": "",
                "CGC_UNIDADE_DES": "$(CGC_UNIDADE_DES)",
                "CGC_UNIDADE_OPS": "$(CGC_UNIDADE_OPS)",
                "DIR_LOGS": "$(DIR_LOGS)",
                "git_folder_name": "$(DIR_LOGS)",
                "GRAYLOG_PASSWORD": "$(GRAYLOG_PASSWORD)",
                "repository_url": "$(REPOSITORY_LOGS)",
                "SISTEMAAMBIENTE": "$(CGC_UNIDADE_DES)",
                "SISTEMANOME": "$(SISTEMANOME)",
                "SITE": "$(SITE)",
                "UNIDADE": "$(UNIDADE)"
              }
            },
            {
              "environment": {},
              "taskId": "1baa23cc-13c9-4bde-902f-95f156cc2e4a",
              "version": "5.*",
              "name": "Configura_JBOSS_INSTALA_MONITORACAO ",
              "refName": "",
              "enabled": true,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {
                "CGC_UNIDADE_DES": "7390",
                "CGC_UNIDADE_OPS": "7259",
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "http_sso": "$(http_sso)",
                "quantidade_vm": "$(quantidade_vm)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)",
                "UNIDADE": "$(UNIDADE)"
              }
            },
            {
              "environment": {},
              "taskId": "a6907575-c85f-4913-b9b3-262ee5ba7147",
              "version": "1.*",
              "name": "Configura_APACHE_LOCAL",
              "refName": "",
              "enabled": true,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {
                "apache_local": "$(apache_local)",
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "http_context_additional": "$(http_context_additional)",
                "http_context_default": "$(http_context_default)",
                "http_sso": "$(http_sso)",
                "quantidade_vm": "$(quantidade_vm)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)"
              }
            },
            {
              "environment": {},
              "taskId": "dbb7b104-e39c-45ae-9ea3-792ebf057290",
              "version": "1.*",
              "name": "DEPLOY_SECURE_FILES_VM",
              "refName": "",
              "enabled": true,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)"
              }
            },
            {
              "environment": {},
              "taskId": "bfa2ef99-8aea-46f9-a7a6-e13e39bb5db6",
              "version": "4.*",
              "name": "Deploy_Config_Pacote_JBOSS",
              "refName": "",
              "enabled": true,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {
                "AZPAT": "$(AZPAT)",
                "AZUSER": "$(AZUSER)",
                "coProjeto": "$(coProjeto)",
                "coVersaoProjetoInspecao": "$(coVersaoProjetoInspecao)",
                "dhGeracaoPacote": "$(dhGeracaoPacote)",
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HASH_BUILD": "$(HASH_BUILD)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "http_context_additional": "$(http_context_additional)",
                "http_context_default": "$(http_context_default)",
                "INFRAFACIL": "$(INFRAFACIL)",
                "JKS_FILE_PATH": "$(JKS_FILE_PATH)",
                "noPacoteImplantacao": "$(noPacoteImplantacao)",
                "noUrlPacoteImplantacao": "$(noUrlPacoteImplantacao)",
                "quantidade_vm": "$(quantidade_vm)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)",
                "URL_DEPLOY": "$(URL_DEPLOY)",
                "USE_WMQ": "$(USE_WMQ)"
              }
            }
          ]
        }
      ],
      "environmentOptions": {
        "emailNotificationType": "OnlyOnFailure",
        "emailRecipients": "release.environment.owner;release.creator",
        "skipArtifactsDownload": false,
        "timeoutInMinutes": 0,
        "enableAccessToken": false,
        "publishDeploymentStatus": true,
        "badgeEnabled": false,
        "autoLinkWorkItems": false,
        "pullRequestDeploymentEnabled": false
      },
      "demands": [],
      "conditions": [
        {
          "name": "EC TQS",
          "conditionType": "environmentState",
          "value": "4"
        }
      ],
      "executionPolicy": {
        "concurrencyCount": 1,
        "queueDepthCount": 0
      },
      "schedules": [],
      "currentRelease": {
        "id": 502578,
        "url": "https://devops.caixa/projetos/98fe0311-ffd2-418a-9d0d-507043380abd/_apis/Release/releases/502578",
        "_links": {}
      },
      "retentionPolicy": {
        "daysToKeep": 30,
        "releasesToKeep": 3,
        "retainBuild": true
      },
      "processParameters": {},
      "properties": {
        "LinkBoardsWorkItems": {
          "$type": "System.Boolean",
          "$value": false
        },
        "BoardsEnvironmentType": {
          "$type": "System.String",
          "$value": "unmapped"
        }
      },
      "preDeploymentGates": {
        "id": 0,
        "gatesOptions": null,
        "gates": []
      },
      "postDeploymentGates": {
        "id": 0,
        "gatesOptions": null,
        "gates": []
      },
      "environmentTriggers": [],
      "badgeUrl": "https://devops.caixa/projetos/_apis/public/Release/badge/98fe0311-ffd2-418a-9d0d-507043380abd/233/14712"
    },
    {
      "id": 30766,
      "name": "QA-PERFORMANCE-CUSTOM",
      "rank": 2,
      "owner": {
        "displayName": "Sandro dos Santos Alves",
        "url": "https://devops.caixa/projetos/_apis/Identities/47ae5650-ee6f-4d72-b9a9-2d5e989f0657",
        "_links": {
          "avatar": {
            "href": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xODAwNzQ2"
          }
        },
        "id": "47ae5650-ee6f-4d72-b9a9-2d5e989f0657",
        "uniqueName": "CORPCAIXA\\f766999",
        "imageUrl": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xODAwNzQ2",
        "descriptor": "win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xODAwNzQ2"
      },
      "variables": {},
      "variableGroups": [
        19412
      ],
      "preDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": true,
            "isNotificationOn": false,
            "id": 106194
          }
        ],
        "approvalOptions": {
          "requiredApproverCount": null,
          "releaseCreatorCanBeApprover": false,
          "autoTriggeredAndPreviousEnvironmentApprovedCanBeSkipped": false,
          "enforceIdentityRevalidation": false,
          "timeoutInMinutes": 0,
          "executionOrder": "beforeGates"
        }
      },
      "deployStep": {
        "id": 106195
      },
      "postDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": true,
            "isNotificationOn": false,
            "id": 106196
          }
        ],
        "approvalOptions": {
          "requiredApproverCount": null,
          "releaseCreatorCanBeApprover": false,
          "autoTriggeredAndPreviousEnvironmentApprovedCanBeSkipped": false,
          "enforceIdentityRevalidation": false,
          "timeoutInMinutes": 0,
          "executionOrder": "afterSuccessfulGates"
        }
      },
      "deployPhases": [
        {
          "deploymentInput": {
            "parallelExecution": {
              "parallelExecutionType": "none"
            },
            "agentSpecification": null,
            "skipArtifactsDownload": false,
            "artifactsDownloadInput": {
              "downloadInputs": []
            },
            "queueId": 427,
            "demands": [],
            "enableAccessToken": false,
            "timeoutInMinutes": 0,
            "jobCancelTimeoutInMinutes": 1,
            "condition": "succeeded()",
            "overrideInputs": {}
          },
          "rank": 1,
          "phaseType": "agentBasedDeployment",
          "name": "Agent job",
          "refName": null,
          "workflowTasks": [
            {
              "environment": {},
              "taskId": "7e33c4d4-a5da-4277-9fae-eaf94a085f60",
              "version": "1.*",
              "name": "Task group: QA-PERFORMANCE-CUSTOM ",
              "refName": "",
              "enabled": true,
              "alwaysRun": true,
              "continueOnError": true,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "metaTask",
              "overrideInputs": {},
              "condition": "succeededOrFailed()",
              "inputs": {}
            }
          ]
        }
      ],
      "environmentOptions": {
        "emailNotificationType": "OnlyOnFailure",
        "emailRecipients": "release.environment.owner;release.creator",
        "skipArtifactsDownload": false,
        "timeoutInMinutes": 0,
        "enableAccessToken": false,
        "publishDeploymentStatus": true,
        "badgeEnabled": false,
        "autoLinkWorkItems": false,
        "pullRequestDeploymentEnabled": false
      },
      "demands": [],
      "conditions": [
        {
          "name": "EC DES",
          "conditionType": "environmentState",
          "value": "4"
        }
      ],
      "executionPolicy": {
        "concurrencyCount": 1,
        "queueDepthCount": 0
      },
      "schedules": [],
      "currentRelease": {
        "id": 535470,
        "url": "https://devops.caixa/projetos/98fe0311-ffd2-418a-9d0d-507043380abd/_apis/Release/releases/535470",
        "_links": {}
      },
      "retentionPolicy": {
        "daysToKeep": 30,
        "releasesToKeep": 5,
        "retainBuild": true
      },
      "processParameters": {},
      "properties": {
        "LinkBoardsWorkItems": {
          "$type": "System.Boolean",
          "$value": false
        },
        "BoardsEnvironmentType": {
          "$type": "System.String",
          "$value": "unmapped"
        }
      },
      "preDeploymentGates": {
        "id": 0,
        "gatesOptions": null,
        "gates": []
      },
      "postDeploymentGates": {
        "id": 0,
        "gatesOptions": null,
        "gates": []
      },
      "environmentTriggers": [],
      "badgeUrl": "https://devops.caixa/projetos/_apis/public/Release/badge/98fe0311-ffd2-418a-9d0d-507043380abd/233/30766"
    }
  ],
  "artifacts": [
    {
      "sourceId": "98fe0311-ffd2-418a-9d0d-507043380abd:251",
      "type": "Build",
      "alias": "_SIFES-internet",
      "definitionReference": {
        "artifactSourceDefinitionUrl": {
          "id": "https://devops.caixa/_permalink/_build/index?collectionId=7b4c9d5c-b041-4798-8dcb-fb11786a173b&projectId=98fe0311-ffd2-418a-9d0d-507043380abd&definitionId=251",
          "name": ""
        },
        "defaultVersionBranch": {
          "id": "",
          "name": ""
        },
        "defaultVersionSpecific": {
          "id": "",
          "name": ""
        },
        "defaultVersionTags": {
          "id": "",
          "name": ""
        },
        "defaultVersionType": {
          "id": "latestType",
          "name": "Latest"
        },
        "definition": {
          "id": "251",
          "name": "SIFES"
        },
        "definitions": {
          "id": "",
          "name": ""
        },
        "IsMultiDefinitionType": {
          "id": "False",
          "name": "False"
        },
        "project": {
          "id": "98fe0311-ffd2-418a-9d0d-507043380abd",
          "name": "Caixa"
        },
        "repository": {
          "id": "",
          "name": ""
        }
      },
      "isPrimary": true,
      "isRetained": false
    },
    {
      "sourceId": "98fe0311-ffd2-418a-9d0d-507043380abd:71c7045f-751d-4371-b59e-c915250ed080",
      "type": "Git",
      "alias": "_SIFES-internet-config",
      "definitionReference": {
        "branches": {
          "id": "master",
          "name": "master"
        },
        "checkoutNestedSubmodules": {
          "id": "True",
          "name": "Any nested submodules within"
        },
        "checkoutSubmodules": {
          "id": "",
          "name": ""
        },
        "defaultVersionSpecific": {
          "id": "",
          "name": ""
        },
        "defaultVersionType": {
          "id": "latestFromBranchType",
          "name": "Latest from the default branch"
        },
        "definition": {
          "id": "71c7045f-751d-4371-b59e-c915250ed080",
          "name": "SIFES-internet-config"
        },
        "fetchDepth": {
          "id": "",
          "name": ""
        },
        "gitLfsSupport": {
          "id": "",
          "name": ""
        },
        "project": {
          "id": "98fe0311-ffd2-418a-9d0d-507043380abd",
          "name": "Caixa"
        }
      },
      "isRetained": false
    },
    {
      "sourceId": "98fe0311-ffd2-418a-9d0d-507043380abd:302a1c07-9127-418b-818d-090f8c96b857",
      "type": "Git",
      "alias": "_sifes-qualidade",
      "definitionReference": {
        "branches": {
          "id": "main",
          "name": "main"
        },
        "checkoutNestedSubmodules": {
          "id": "True",
          "name": "Any nested submodules within"
        },
        "checkoutSubmodules": {
          "id": "",
          "name": ""
        },
        "defaultVersionSpecific": {
          "id": "",
          "name": ""
        },
        "defaultVersionType": {
          "id": "latestFromBranchType",
          "name": "Latest from the default branch"
        },
        "definition": {
          "id": "302a1c07-9127-418b-818d-090f8c96b857",
          "name": "sifes-qualidade"
        },
        "fetchDepth": {
          "id": "",
          "name": ""
        },
        "gitLfsSupport": {
          "id": "",
          "name": ""
        },
        "project": {
          "id": "98fe0311-ffd2-418a-9d0d-507043380abd",
          "name": "Caixa"
        }
      },
      "isRetained": false
    },
    {
      "sourceId": "98fe0311-ffd2-418a-9d0d-507043380abd:f8b8540d-ee0d-41ff-980f-4c8f35c478dd",
      "type": "Git",
      "alias": "_SINOP-performance",
      "definitionReference": {
        "branches": {
          "id": "main",
          "name": "main"
        },
        "checkoutNestedSubmodules": {
          "id": "True",
          "name": "Any nested submodules within"
        },
        "checkoutSubmodules": {
          "id": "",
          "name": ""
        },
        "defaultVersionSpecific": {
          "id": "",
          "name": ""
        },
        "defaultVersionType": {
          "id": "latestFromBranchType",
          "name": "Latest from the default branch"
        },
        "definition": {
          "id": "f8b8540d-ee0d-41ff-980f-4c8f35c478dd",
          "name": "SINOP-performance"
        },
        "fetchDepth": {
          "id": "",
          "name": ""
        },
        "gitLfsSupport": {
          "id": "",
          "name": ""
        },
        "project": {
          "id": "98fe0311-ffd2-418a-9d0d-507043380abd",
          "name": "Caixa"
        }
      },
      "isRetained": false
    },
    {
      "sourceId": "d90bc0d4-90c2-46f7-8c37-c656389278e8:a7cb53b6-b5a3-49bf-b1e5-1f68233e8704",
      "type": "Git",
      "alias": "esteira-jboss-vm-v2",
      "definitionReference": {
        "branches": {
          "id": "master",
          "name": "master"
        },
        "checkoutNestedSubmodules": {
          "id": "True",
          "name": "Any nested submodules within"
        },
        "checkoutSubmodules": {
          "id": "",
          "name": ""
        },
        "defaultVersionSpecific": {
          "id": "",
          "name": ""
        },
        "defaultVersionType": {
          "id": "latestFromBranchType",
          "name": "Latest from the default branch"
        },
        "definition": {
          "id": "a7cb53b6-b5a3-49bf-b1e5-1f68233e8704",
          "name": "esteira-jboss-vm-v2"
        },
        "fetchDepth": {
          "id": "",
          "name": ""
        },
        "gitLfsSupport": {
          "id": "",
          "name": ""
        },
        "project": {
          "id": "d90bc0d4-90c2-46f7-8c37-c656389278e8",
          "name": "Infraestrutura"
        }
      },
      "isRetained": false
    },
    {
      "sourceId": "d90bc0d4-90c2-46f7-8c37-c656389278e8:480084d9-f83f-41ea-a204-898969c490fd",
      "type": "Git",
      "alias": "esteira-vm-release-terraform",
      "definitionReference": {
        "branches": {
          "id": "main",
          "name": "main"
        },
        "checkoutNestedSubmodules": {
          "id": "True",
          "name": "Any nested submodules within"
        },
        "checkoutSubmodules": {
          "id": "",
          "name": ""
        },
        "defaultVersionSpecific": {
          "id": "",
          "name": ""
        },
        "defaultVersionType": {
          "id": "latestFromBranchType",
          "name": "Latest from the default branch"
        },
        "definition": {
          "id": "480084d9-f83f-41ea-a204-898969c490fd",
          "name": "esteira-vm-release-terraform"
        },
        "fetchDepth": {
          "id": "",
          "name": ""
        },
        "gitLfsSupport": {
          "id": "",
          "name": ""
        },
        "project": {
          "id": "d90bc0d4-90c2-46f7-8c37-c656389278e8",
          "name": "Infraestrutura"
        }
      },
      "isRetained": false
    }
  ],
  "triggers": [],
  "releaseNameFormat": "$(Build.DefinitionName)-$(rev:r)",
  "comment": "CRQ000001510345",
  "tags": [],
  "properties": {
    "DefinitionCreationSource": {
      "$type": "System.String",
      "$value": "ReleaseClone"
    },
    "System.EnvironmentRankLogicVersion": {
      "$type": "System.String",
      "$value": "2"
    },
    "IntegrateBoardsWorkItems": {
      "$type": "System.Boolean",
      "$value": false
    }
  },
  "id": 233,
  "name": "SIFES-internet",
  "path": "\\SIFES",
  "projectReference": null,
  "url": "https://devops.caixa/projetos/98fe0311-ffd2-418a-9d0d-507043380abd/_apis/Release/definitions/233",
  "_links": {
    "self": {
      "href": "https://devops.caixa/projetos/98fe0311-ffd2-418a-9d0d-507043380abd/_apis/Release/definitions/233"
    },
    "web": {
      "href": "https://devops.caixa/projetos/98fe0311-ffd2-418a-9d0d-507043380abd/_release?definitionId=233"
    }
  }
}
