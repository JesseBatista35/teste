{
  "source": "userInterface",
  "revision": 100,
  "description": null,
  "createdBy": {
    "displayName": "Valdete Hebia Franca",
    "url": "https://devops.caixa/projetos/_apis/Identities/f628bf72-f42c-42f4-b667-84ec249dc3a6",
    "_links": {
      "avatar": {
        "href": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2"
      }
    },
    "id": "f628bf72-f42c-42f4-b667-84ec249dc3a6",
    "uniqueName": "CORPCAIXA\\p550570",
    "imageUrl": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2",
    "inactive": true,
    "descriptor": "win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2"
  },
  "createdOn": "2024-07-04T13:50:16.847Z",
  "modifiedBy": {
    "displayName": "s736639",
    "url": "https://devops.caixa/projetos/_apis/Identities/a995fe5f-4e9b-4c88-bdc7-b5a360055174",
    "_links": {
      "avatar": {
        "href": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xMzIwOTgx"
      }
    },
    "id": "a995fe5f-4e9b-4c88-bdc7-b5a360055174",
    "uniqueName": "CORPCAIXA\\s736639",
    "imageUrl": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xMzIwOTgx",
    "descriptor": "win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xMzIwOTgx"
  },
  "modifiedOn": "2026-12-18T15:20:54.03Z",
  "isDeleted": false,
  "variables": {
    "AGCMNDATA": {
      "value": "18008"
    },
    "ATCMNDATA": {
      "value": "18007"
    },
    "CGC_UNIDADE_DES": {
      "value": "7390"
    },
    "CGC_UNIDADE_OPS": {
      "value": "7261"
    },
    "http_context_additional": {
      "value": ""
    },
    "http_context_default": {
      "value": "/siifx-batch"
    },
    "http_sso": {
      "value": "no"
    },
    "HTTPS_PROXY": {
      "value": "http://proxynuvem.caixa:80"
    },
    "PASSWORD_TRUSTSTORE": {
      "value": "changeit"
    },
    "produto_nome_vm": {
      "value": "Jboss EAP"
    },
    "produto_versao_vm": {
      "value": "7.1"
    },
    "sistema_nome": {
      "value": "siifx-batch-vm"
    },
    "tf_var_template_name": {
      "value": "controlm9p-openjdk17-rhel93-v006_CLONE"
    },
    "vm_destroy_before_create": {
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
      "id": 17363,
      "name": "EC DES",
      "rank": 1,
      "owner": {
        "displayName": "Valdete Hebia Franca",
        "url": "https://devops.caixa/projetos/_apis/Identities/f628bf72-f42c-42f4-b667-84ec249dc3a6",
        "_links": {
          "avatar": {
            "href": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2"
          }
        },
        "id": "f628bf72-f42c-42f4-b667-84ec249dc3a6",
        "uniqueName": "CORPCAIXA\\p550570",
        "imageUrl": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2",
        "inactive": true,
        "descriptor": "win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2"
      },
      "variables": {
        "CTMPERMHOSTS": {
          "value": "sspdeaprlx0028"
        },
        "CTMSHOST": {
          "value": "sspdeaprlx0028"
        },
        "sistema_ambiente": {
          "value": "des"
        },
        "site": {
          "value": "ctc_nprd"
        },
        "tf_var_farm": {
          "value": "1"
        },
        "tf_var_quant": {
          "value": "1"
        }
      },
      "variableGroups": [
        2648,
        2687,
        1009
      ],
      "preDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": true,
            "isNotificationOn": false,
            "id": 57570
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
        "id": 57579
      },
      "postDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": true,
            "isNotificationOn": false,
            "id": 57580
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
              "name": "Recupera Donwload Secure File Default NPRD ",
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
              "taskId": "eb88aa5b-8d4c-465f-ad16-272e013498c3",
              "version": "2.*",
              "name": "Cria_VM_Terraform ",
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
              "taskId": "bc6607cf-6055-4e83-8593-81ffd8551080",
              "version": "1.*",
              "name": "CONTROL-M",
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
                "AGCMNDATA": "$(AGCMNDATA)",
                "ATCMNDATA": "$(ATCMNDATA)",
                "CGC_UNIDADE_DES": "$(CGC_UNIDADE_DES)",
                "CGC_UNIDADE_OPS": "$(CGC_UNIDADE_OPS)",
                "CTMPERMHOSTS": "$(CTMPERMHOSTS)",
                "CTMSHOST": "$(CTMSHOST)",
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)"
              }
            },
            {
              "environment": {},
              "taskId": "bcea8d8d-783f-4b5d-a36b-3a115abbccb8",
              "version": "1.*",
              "name": "Deploy Batch",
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
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "quantidade_vm": "$(quantidade_vm)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)",
                "URL_DEPLOY": "$(URL_DEPLOY)"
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
        "id": 574056,
        "url": "https://devops.caixa/projetos/98fe0311-ffd2-418a-9d0d-507043380abd/_apis/Release/releases/574056",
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
          "$type": "System.String",
          "$value": "False"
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
      "badgeUrl": "https://devops.caixa/projetos/_apis/public/Release/badge/98fe0311-ffd2-418a-9d0d-507043380abd/3724/17363"
    },
    {
      "id": 17364,
      "name": "EC TQS",
      "rank": 2,
      "owner": {
        "displayName": "Valdete Hebia Franca",
        "url": "https://devops.caixa/projetos/_apis/Identities/f628bf72-f42c-42f4-b667-84ec249dc3a6",
        "_links": {
          "avatar": {
            "href": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2"
          }
        },
        "id": "f628bf72-f42c-42f4-b667-84ec249dc3a6",
        "uniqueName": "CORPCAIXA\\p550570",
        "imageUrl": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2",
        "inactive": true,
        "descriptor": "win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2"
      },
      "variables": {
        "CTMPERMHOSTS": {
          "value": "sspdeaprlx0028"
        },
        "CTMSHOST": {
          "value": "sspdeaprlx0028"
        },
        "sistema_ambiente": {
          "value": "tqs"
        },
        "site": {
          "value": "ctc_nprd"
        }
      },
      "variableGroups": [
        2648,
        2687,
        1232
      ],
      "preDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": true,
            "isNotificationOn": false,
            "id": 57571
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
        "id": 57578
      },
      "postDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": true,
            "isNotificationOn": false,
            "id": 57581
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
              "name": "Recupera Donwload Secure File Default NPRD ",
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
              "taskId": "eb88aa5b-8d4c-465f-ad16-272e013498c3",
              "version": "2.*",
              "name": "Cria_VM_Terraform ",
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
              "taskId": "bc6607cf-6055-4e83-8593-81ffd8551080",
              "version": "1.*",
              "name": "CONTROL-M",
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
                "AGCMNDATA": "$(AGCMNDATA)",
                "ATCMNDATA": "$(ATCMNDATA)",
                "CGC_UNIDADE_DES": "$(CGC_UNIDADE_DES)",
                "CGC_UNIDADE_OPS": "$(CGC_UNIDADE_OPS)",
                "CTMPERMHOSTS": "$(CTMPERMHOSTS)",
                "CTMSHOST": "$(CTMSHOST)",
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)"
              }
            },
            {
              "environment": {},
              "taskId": "bcea8d8d-783f-4b5d-a36b-3a115abbccb8",
              "version": "1.*",
              "name": "Deploy Batch",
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
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "quantidade_vm": "$(quantidade_vm)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)",
                "URL_DEPLOY": "$(URL_DEPLOY)"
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
        "id": 574056,
        "url": "https://devops.caixa/projetos/98fe0311-ffd2-418a-9d0d-507043380abd/_apis/Release/releases/574056",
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
          "$type": "System.String",
          "$value": "False"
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
      "badgeUrl": "https://devops.caixa/projetos/_apis/public/Release/badge/98fe0311-ffd2-418a-9d0d-507043380abd/3724/17364"
    },
    {
      "id": 17365,
      "name": "EC HMP",
      "rank": 5,
      "owner": {
        "displayName": "Valdete Hebia Franca",
        "url": "https://devops.caixa/projetos/_apis/Identities/f628bf72-f42c-42f4-b667-84ec249dc3a6",
        "_links": {
          "avatar": {
            "href": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2"
          }
        },
        "id": "f628bf72-f42c-42f4-b667-84ec249dc3a6",
        "uniqueName": "CORPCAIXA\\p550570",
        "imageUrl": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2",
        "inactive": true,
        "descriptor": "win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2"
      },
      "variables": {
        "sistema_ambiente": {
          "value": "hmp"
        }
      },
      "variableGroups": [
        2648,
        12,
        2015
      ],
      "preDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": true,
            "isNotificationOn": false,
            "id": 57572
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
        "id": 57577
      },
      "postDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": true,
            "isNotificationOn": false,
            "id": 57582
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
              "taskId": "eb88aa5b-8d4c-465f-ad16-272e013498c3",
              "version": "2.*",
              "name": "Cria_VM_Terraform ",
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
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "SITE": "$(SITE)",
                "URL_DEPLOY": "$(URL_DEPLOY)"
              }
            },
            {
              "environment": {},
              "taskId": "bcea8d8d-783f-4b5d-a36b-3a115abbccb8",
              "version": "1.*",
              "name": "Deploy Batch",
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
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "quantidade_vm": "$(quantidade_vm)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)",
                "URL_DEPLOY": "$(URL_DEPLOY)"
              }
            },
            {
              "environment": {},
              "taskId": "bc6607cf-6055-4e83-8593-81ffd8551080",
              "version": "1.*",
              "name": "CONTROL-M",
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
                "AGCMNDATA": "$(AGCMNDATA)",
                "ATCMNDATA": "$(ATCMNDATA)",
                "CGC_UNIDADE_DES": "$(CGC_UNIDADE_DES)",
                "CGC_UNIDADE_OPS": "$(CGC_UNIDADE_OPS)",
                "CTMPERMHOSTS": "$(CTMPERMHOSTS)",
                "CTMSHOST": "$(CTMSHOST)",
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)"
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
        "id": 568123,
        "url": "https://devops.caixa/projetos/98fe0311-ffd2-418a-9d0d-507043380abd/_apis/Release/releases/568123",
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
          "$type": "System.String",
          "$value": "False"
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
      "badgeUrl": "https://devops.caixa/projetos/_apis/public/Release/badge/98fe0311-ffd2-418a-9d0d-507043380abd/3724/17365"
    },
    {
      "id": 17367,
      "name": "EC PRD DTC",
      "rank": 6,
      "owner": {
        "displayName": "Valdete Hebia Franca",
        "url": "https://devops.caixa/projetos/_apis/Identities/f628bf72-f42c-42f4-b667-84ec249dc3a6",
        "_links": {
          "avatar": {
            "href": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2"
          }
        },
        "id": "f628bf72-f42c-42f4-b667-84ec249dc3a6",
        "uniqueName": "CORPCAIXA\\p550570",
        "imageUrl": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2",
        "inactive": true,
        "descriptor": "win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2"
      },
      "variables": {
        "sistema_ambiente": {
          "value": "prd"
        },
        "site": {
          "value": "dtc_pcn"
        },
        "tf_var_template_name": {
          "value": "controlm9p-openjdk17-rhel93-v006"
        }
      },
      "variableGroups": [
        2904
      ],
      "preDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": true,
            "isNotificationOn": false,
            "id": 57574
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
        "id": 57575
      },
      "postDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": false,
            "isNotificationOn": false,
            "approver": {
              "displayName": "[Caixa]\\SaoPaulo-Aprovador",
              "url": "https://devops.caixa/projetos/_apis/Identities/6fd41a22-03a1-49da-976b-bbcfa597c6aa",
              "_links": {
                "avatar": {
                  "href": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/vssgp.Uy0xLTktMTU1MTM3NDI0NS0xMDQ1OTc0MTgyLTQwMjExMDI0MTMtMjM2MjU0NzEzMy01NDU5MTE3NzktMS0xMDQ0Mzk1NDc5LTQxNTg2ODYwMjktMjYyODQwMzgyNC0zMzc1MDAwNzk1"
                }
              },
              "id": "6fd41a22-03a1-49da-976b-bbcfa597c6aa",
              "uniqueName": "vstfs:///Classification/TeamProject/98fe0311-ffd2-418a-9d0d-507043380abd\\SaoPaulo-Aprovador",
              "imageUrl": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/vssgp.Uy0xLTktMTU1MTM3NDI0NS0xMDQ1OTc0MTgyLTQwMjExMDI0MTMtMjM2MjU0NzEzMy01NDU5MTE3NzktMS0xMDQ0Mzk1NDc5LTQxNTg2ODYwMjktMjYyODQwMzgyNC0zMzc1MDAwNzk1",
              "isContainer": true,
              "descriptor": "vssgp.Uy0xLTktMTU1MTM3NDI0NS0xMDQ1OTc0MTgyLTQwMjExMDI0MTMtMjM2MjU0NzEzMy01NDU5MTE3NzktMS0xMDQ0Mzk1NDc5LTQxNTg2ODYwMjktMjYyODQwMzgyNC0zMzc1MDAwNzk1"
            },
            "id": 61761
          }
        ],
        "approvalOptions": {
          "requiredApproverCount": null,
          "releaseCreatorCanBeApprover": true,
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
              "taskId": "eb88aa5b-8d4c-465f-ad16-272e013498c3",
              "version": "2.*",
              "name": "Cria_VM_Terraform ",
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
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "SITE": "$(SITE)",
                "URL_DEPLOY": "$(URL_DEPLOY)"
              }
            },
            {
              "environment": {},
              "taskId": "bcea8d8d-783f-4b5d-a36b-3a115abbccb8",
              "version": "1.*",
              "name": "Deploy Batch",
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
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "quantidade_vm": "$(quantidade_vm)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)",
                "URL_DEPLOY": "$(URL_DEPLOY)"
              }
            },
            {
              "environment": {},
              "taskId": "1baa23cc-13c9-4bde-902f-95f156cc2e4a",
              "version": "5.*",
              "name": "Configura_JBOSS_INSTALA_MONITORACAO",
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
                "CGC_UNIDADE_DES": "$(CGC_UNIDADE_DES)",
                "CGC_UNIDADE_OPS": "$(CGC_UNIDADE_OPS)",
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
              "taskId": "bc6607cf-6055-4e83-8593-81ffd8551080",
              "version": "1.*",
              "name": "CONTROL-M",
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
                "AGCMNDATA": "$(AGCMNDATA)",
                "ATCMNDATA": "$(ATCMNDATA)",
                "CGC_UNIDADE_DES": "$(CGC_UNIDADE_DES)",
                "CGC_UNIDADE_OPS": "$(CGC_UNIDADE_OPS)",
                "CTMPERMHOSTS": "$(CTMPERMHOSTS)",
                "CTMSHOST": "$(CTMSHOST)",
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)"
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
        "id": 493205,
        "url": "https://devops.caixa/projetos/98fe0311-ffd2-418a-9d0d-507043380abd/_apis/Release/releases/493205",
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
          "$type": "System.String",
          "$value": "False"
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
      "badgeUrl": "https://devops.caixa/projetos/_apis/public/Release/badge/98fe0311-ffd2-418a-9d0d-507043380abd/3724/17367"
    },
    {
      "id": 18663,
      "name": "EC PRD CTC",
      "rank": 7,
      "owner": {
        "displayName": "[Caixa]\\.Implantacao",
        "url": "https://devops.caixa/projetos/_apis/Identities/0833baa7-083a-4ef2-bb96-82b51c3febe0",
        "_links": {
          "avatar": {
            "href": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/vssgp.Uy0xLTktMTU1MTM3NDI0NS0xMDQ1OTc0MTgyLTQwMjExMDI0MTMtMjM2MjU0NzEzMy01NDU5MTE3NzktMS0yMjQ3NjI4MzEyLTI2ODcwOTE4OS0yODQyMDA1NTg3LTQ0NTE5NzM0Ng"
          }
        },
        "id": "0833baa7-083a-4ef2-bb96-82b51c3febe0",
        "uniqueName": "vstfs:///Classification/TeamProject/98fe0311-ffd2-418a-9d0d-507043380abd\\.Implantacao",
        "imageUrl": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/vssgp.Uy0xLTktMTU1MTM3NDI0NS0xMDQ1OTc0MTgyLTQwMjExMDI0MTMtMjM2MjU0NzEzMy01NDU5MTE3NzktMS0yMjQ3NjI4MzEyLTI2ODcwOTE4OS0yODQyMDA1NTg3LTQ0NTE5NzM0Ng",
        "isContainer": true,
        "descriptor": "vssgp.Uy0xLTktMTU1MTM3NDI0NS0xMDQ1OTc0MTgyLTQwMjExMDI0MTMtMjM2MjU0NzEzMy01NDU5MTE3NzktMS0yMjQ3NjI4MzEyLTI2ODcwOTE4OS0yODQyMDA1NTg3LTQ0NTE5NzM0Ng"
      },
      "variables": {
        "AGCMNDATA": {
          "value": "8008"
        },
        "ATCMNDATA": {
          "value": "8007"
        },
        "CTMPERMHOSTS": {
          "value": "dt7261lx444"
        },
        "CTMSHOST": {
          "value": "dt7261lx444"
        },
        "sistema_ambiente": {
          "value": "prd"
        },
        "site": {
          "value": "ctc_npcn"
        },
        "tf_var_template_name": {
          "value": "controlm9p-openjdk17-rhel93-v006"
        }
      },
      "variableGroups": [
        13,
        2013,
        2722
      ],
      "preDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": false,
            "isNotificationOn": false,
            "approver": {
              "displayName": "[Caixa]\\SaoPaulo-Aprovador",
              "url": "https://devops.caixa/projetos/_apis/Identities/6fd41a22-03a1-49da-976b-bbcfa597c6aa",
              "_links": {
                "avatar": {
                  "href": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/vssgp.Uy0xLTktMTU1MTM3NDI0NS0xMDQ1OTc0MTgyLTQwMjExMDI0MTMtMjM2MjU0NzEzMy01NDU5MTE3NzktMS0xMDQ0Mzk1NDc5LTQxNTg2ODYwMjktMjYyODQwMzgyNC0zMzc1MDAwNzk1"
                }
              },
              "id": "6fd41a22-03a1-49da-976b-bbcfa597c6aa",
              "uniqueName": "vstfs:///Classification/TeamProject/98fe0311-ffd2-418a-9d0d-507043380abd\\SaoPaulo-Aprovador",
              "imageUrl": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/vssgp.Uy0xLTktMTU1MTM3NDI0NS0xMDQ1OTc0MTgyLTQwMjExMDI0MTMtMjM2MjU0NzEzMy01NDU5MTE3NzktMS0xMDQ0Mzk1NDc5LTQxNTg2ODYwMjktMjYyODQwMzgyNC0zMzc1MDAwNzk1",
              "isContainer": true,
              "descriptor": "vssgp.Uy0xLTktMTU1MTM3NDI0NS0xMDQ1OTc0MTgyLTQwMjExMDI0MTMtMjM2MjU0NzEzMy01NDU5MTE3NzktMS0xMDQ0Mzk1NDc5LTQxNTg2ODYwMjktMjYyODQwMzgyNC0zMzc1MDAwNzk1"
            },
            "id": 62287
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
        "id": 62288
      },
      "postDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": true,
            "isNotificationOn": false,
            "id": 62289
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
              "taskId": "eb88aa5b-8d4c-465f-ad16-272e013498c3",
              "version": "2.*",
              "name": "Cria_VM_Terraform ",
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
                "secureFile": "181c2002-42b1-4fed-9e74-be4fab8ff9de",
                "retryCount": "8",
                "socketTimeout": ""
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
              "taskId": "bcea8d8d-783f-4b5d-a36b-3a115abbccb8",
              "version": "1.*",
              "name": "Deploy Batch",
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
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "quantidade_vm": "$(quantidade_vm)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)",
                "URL_DEPLOY": "$(URL_DEPLOY)"
              }
            },
            {
              "environment": {},
              "taskId": "bc6607cf-6055-4e83-8593-81ffd8551080",
              "version": "1.*",
              "name": "CONTROL-M",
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
                "AGCMNDATA": "$(AGCMNDATA)",
                "ATCMNDATA": "$(ATCMNDATA)",
                "CGC_UNIDADE_DES": "$(CGC_UNIDADE_DES)",
                "CGC_UNIDADE_OPS": "$(CGC_UNIDADE_OPS)",
                "CTMPERMHOSTS": "$(CTMPERMHOSTS)",
                "CTMSHOST": "$(CTMSHOST)",
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)"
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
      "conditions": [],
      "executionPolicy": {
        "concurrencyCount": 1,
        "queueDepthCount": 0
      },
      "schedules": [],
      "currentRelease": {
        "id": 570052,
        "url": "https://devops.caixa/projetos/98fe0311-ffd2-418a-9d0d-507043380abd/_apis/Release/releases/570052",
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
          "$type": "System.String",
          "$value": "False"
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
      "badgeUrl": "https://devops.caixa/projetos/_apis/public/Release/badge/98fe0311-ffd2-418a-9d0d-507043380abd/3724/18663"
    },
    {
      "id": 24694,
      "name": "EC TGE",
      "rank": 3,
      "owner": {
        "displayName": "Valdete Hebia Franca",
        "url": "https://devops.caixa/projetos/_apis/Identities/f628bf72-f42c-42f4-b667-84ec249dc3a6",
        "_links": {
          "avatar": {
            "href": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2"
          }
        },
        "id": "f628bf72-f42c-42f4-b667-84ec249dc3a6",
        "uniqueName": "CORPCAIXA\\p550570",
        "imageUrl": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2",
        "inactive": true,
        "descriptor": "win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2"
      },
      "variables": {
        "CTMPERMHOSTS": {
          "value": "sspdeaprlx0028"
        },
        "CTMSHOST": {
          "value": "sspdeaprlx0028"
        },
        "sistema_ambiente": {
          "value": "des"
        },
        "sistema_nome": {
          "value": "siifx-batch-vm-tge"
        },
        "site": {
          "value": "ctc_nprd"
        }
      },
      "variableGroups": [
        2648,
        2687,
        3372
      ],
      "preDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": true,
            "isNotificationOn": false,
            "id": 84323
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
        "id": 84324
      },
      "postDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": true,
            "isNotificationOn": false,
            "id": 84325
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
              "taskId": "eb88aa5b-8d4c-465f-ad16-272e013498c3",
              "version": "2.*",
              "name": "Cria_VM_Terraform ",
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
                "secureFile": "ea550d4d-d78e-4d3a-8013-6c8fe7e6f383",
                "retryCount": "8",
                "socketTimeout": ""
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
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "SITE": "$(SITE)",
                "URL_DEPLOY": "$(URL_DEPLOY)"
              }
            },
            {
              "environment": {},
              "taskId": "bcea8d8d-783f-4b5d-a36b-3a115abbccb8",
              "version": "1.*",
              "name": "Deploy Batch",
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
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "quantidade_vm": "$(quantidade_vm)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)",
                "URL_DEPLOY": "$(URL_DEPLOY)"
              }
            },
            {
              "environment": {},
              "taskId": "bc6607cf-6055-4e83-8593-81ffd8551080",
              "version": "1.*",
              "name": "CONTROL-M",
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
                "AGCMNDATA": "$(AGCMNDATA)",
                "ATCMNDATA": "$(ATCMNDATA)",
                "CGC_UNIDADE_DES": "$(CGC_UNIDADE_DES)",
                "CGC_UNIDADE_OPS": "$(CGC_UNIDADE_OPS)",
                "CTMPERMHOSTS": "$(CTMPERMHOSTS)",
                "CTMSHOST": "$(CTMSHOST)",
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)"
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
        "id": 466197,
        "url": "https://devops.caixa/projetos/98fe0311-ffd2-418a-9d0d-507043380abd/_apis/Release/releases/466197",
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
          "$type": "System.String",
          "$value": "False"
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
      "badgeUrl": "https://devops.caixa/projetos/_apis/public/Release/badge/98fe0311-ffd2-418a-9d0d-507043380abd/3724/24694"
    },
    {
      "id": 29478,
      "name": "EC TGS",
      "rank": 4,
      "owner": {
        "displayName": "Valdete Hebia Franca",
        "url": "https://devops.caixa/projetos/_apis/Identities/f628bf72-f42c-42f4-b667-84ec249dc3a6",
        "_links": {
          "avatar": {
            "href": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2"
          }
        },
        "id": "f628bf72-f42c-42f4-b667-84ec249dc3a6",
        "uniqueName": "CORPCAIXA\\p550570",
        "imageUrl": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2",
        "inactive": true,
        "descriptor": "win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2"
      },
      "variables": {
        "CTMPERMHOSTS": {
          "value": "sspdeaprlx0028"
        },
        "CTMSHOST": {
          "value": "sspdeaprlx0028"
        },
        "sistema_ambiente": {
          "value": "des"
        },
        "sistema_nome": {
          "value": "siifx-batch-vm-tgs"
        },
        "site": {
          "value": "ctc_nprd"
        }
      },
      "variableGroups": [
        2648,
        2687,
        17774
      ],
      "preDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": true,
            "isNotificationOn": false,
            "id": 101577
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
        "id": 101578
      },
      "postDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": true,
            "isNotificationOn": false,
            "id": 101579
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
              "name": "Recupera Donwload Secure File Default NPRD ",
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
              "enabled": false,
              "alwaysRun": false,
              "continueOnError": false,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "task",
              "overrideInputs": {},
              "condition": "succeeded()",
              "inputs": {
                "secureFile": "ea550d4d-d78e-4d3a-8013-6c8fe7e6f383",
                "retryCount": "8",
                "socketTimeout": ""
              }
            },
            {
              "environment": {},
              "taskId": "eb88aa5b-8d4c-465f-ad16-272e013498c3",
              "version": "2.*",
              "name": "Cria_VM_Terraform ",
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
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "SITE": "$(SITE)",
                "URL_DEPLOY": "$(URL_DEPLOY)"
              }
            },
            {
              "environment": {},
              "taskId": "bc6607cf-6055-4e83-8593-81ffd8551080",
              "version": "1.*",
              "name": "CONTROL-M",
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
                "AGCMNDATA": "$(AGCMNDATA)",
                "ATCMNDATA": "$(ATCMNDATA)",
                "CGC_UNIDADE_DES": "$(CGC_UNIDADE_DES)",
                "CGC_UNIDADE_OPS": "$(CGC_UNIDADE_OPS)",
                "CTMPERMHOSTS": "$(CTMPERMHOSTS)",
                "CTMSHOST": "$(CTMSHOST)",
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)"
              }
            },
            {
              "environment": {},
              "taskId": "bcea8d8d-783f-4b5d-a36b-3a115abbccb8",
              "version": "1.*",
              "name": "Deploy Batch",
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
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "quantidade_vm": "$(quantidade_vm)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)",
                "URL_DEPLOY": "$(URL_DEPLOY)"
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
        "id": 571726,
        "url": "https://devops.caixa/projetos/98fe0311-ffd2-418a-9d0d-507043380abd/_apis/Release/releases/571726",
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
          "$type": "System.String",
          "$value": "False"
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
      "badgeUrl": "https://devops.caixa/projetos/_apis/public/Release/badge/98fe0311-ffd2-418a-9d0d-507043380abd/3724/29478"
    }
  ],
  "artifacts": [
    {
      "sourceId": "98fe0311-ffd2-418a-9d0d-507043380abd:758",
      "type": "Build",
      "alias": "_SIIFX-batch",
      "definitionReference": {
        "artifactSourceDefinitionUrl": {
          "id": "https://devops.caixa/_permalink/_build/index?collectionId=7b4c9d5c-b041-4798-8dcb-fb11786a173b&projectId=98fe0311-ffd2-418a-9d0d-507043380abd&definitionId=758",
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
          "id": "758",
          "name": "SIIFX-batch"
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
      "sourceId": "98fe0311-ffd2-418a-9d0d-507043380abd:0d0dd78a-57f0-4c6e-886e-df4c7999a448",
      "type": "Git",
      "alias": "_SIIFX-batch-config",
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
          "id": "0d0dd78a-57f0-4c6e-886e-df4c7999a448",
          "name": "SIIFX-batch-config"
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
  "comment": "Atualização automática das Task Groups para suas últimas versões disponíveis.",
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
      "$type": "System.String",
      "$value": "False"
    }
  },
  "id": 3724,
  "name": "SIIFX-batch",
  "path": "\\SIIFX",
  "projectReference": null,
  "url": "https://devops.caixa/projetos/98fe0311-ffd2-418a-9d0d-507043380abd/_apis/Release/definitions/3724",
  "_links": {
    "self": {
      "href": "https://devops.caixa/projetos/98fe0311-ffd2-418a-9d0d-507043380abd/_apis/Release/definitions/3724"
    },
    "web": {
      "href": "https://devops.caixa/projetos/98fe0311-ffd2-418a-9d0d-507043380abd/_release?definitionId=3724"
    }
  }
}



{
  "source": "userInterface",
  "revision": 101,
  "description": null,
  "createdBy": {
    "displayName": "Valdete Hebia Franca",
    "url": "https://devops.caixa/projetos/_apis/Identities/f628bf72-f42c-42f4-b667-84ec249dc3a6",
    "_links": {
      "avatar": {
        "href": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2"
      }
    },
    "id": "f628bf72-f42c-42f4-b667-84ec249dc3a6",
    "uniqueName": "CORPCAIXA\\p550570",
    "imageUrl": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2",
    "inactive": true,
    "descriptor": "win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2"
  },
  "createdOn": "2024-07-04T13:50:16.847Z",
  "modifiedBy": {
    "displayName": "Jorge Milis de Almeida Junior",
    "url": "https://devops.caixa/projetos/_apis/Identities/e3d4c00b-7ef9-496b-a8e1-ce15d336fa62",
    "_links": {
      "avatar": {
        "href": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNzg4MjYz"
      }
    },
    "id": "e3d4c00b-7ef9-496b-a8e1-ce15d336fa62",
    "uniqueName": "CORPCAIXA\\p635388",
    "imageUrl": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNzg4MjYz",
    "descriptor": "win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNzg4MjYz"
  },
  "modifiedOn": "2026-12-18T19:55:01.337Z",
  "isDeleted": false,
  "variables": {
    "AGCMNDATA": {
      "value": "18008"
    },
    "ATCMNDATA": {
      "value": "18007"
    },
    "CGC_UNIDADE_DES": {
      "value": "7390"
    },
    "CGC_UNIDADE_OPS": {
      "value": "7261"
    },
    "http_context_additional": {
      "value": ""
    },
    "http_context_default": {
      "value": "/siifx-batch"
    },
    "http_sso": {
      "value": "no"
    },
    "HTTPS_PROXY": {
      "value": "http://proxynuvem.caixa:80"
    },
    "PASSWORD_TRUSTSTORE": {
      "value": "changeit"
    },
    "produto_nome_vm": {
      "value": "Jboss EAP"
    },
    "produto_versao_vm": {
      "value": "7.1"
    },
    "sistema_nome": {
      "value": "siifx-batch-vm"
    },
    "tf_var_template_name": {
      "value": "controlm9p-openjdk17-rhel93-v040"
    },
    "vm_destroy_before_create": {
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
      "id": 17363,
      "name": "EC DES",
      "rank": 1,
      "owner": {
        "displayName": "Valdete Hebia Franca",
        "url": "https://devops.caixa/projetos/_apis/Identities/f628bf72-f42c-42f4-b667-84ec249dc3a6",
        "_links": {
          "avatar": {
            "href": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2"
          }
        },
        "id": "f628bf72-f42c-42f4-b667-84ec249dc3a6",
        "uniqueName": "CORPCAIXA\\p550570",
        "imageUrl": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2",
        "inactive": true,
        "descriptor": "win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2"
      },
      "variables": {
        "CTMPERMHOSTS": {
          "value": "sspdeaprlx0028"
        },
        "CTMSHOST": {
          "value": "sspdeaprlx0028"
        },
        "sistema_ambiente": {
          "value": "des"
        },
        "site": {
          "value": "ctc_nprd"
        },
        "tf_var_farm": {
          "value": "1"
        },
        "tf_var_quant": {
          "value": "1"
        }
      },
      "variableGroups": [
        2648,
        2687,
        1009
      ],
      "preDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": true,
            "isNotificationOn": false,
            "id": 57570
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
        "id": 57579
      },
      "postDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": true,
            "isNotificationOn": false,
            "id": 57580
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
              "name": "Recupera Donwload Secure File Default NPRD ",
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
              "taskId": "eb88aa5b-8d4c-465f-ad16-272e013498c3",
              "version": "2.*",
              "name": "Cria_VM_Terraform ",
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
                "echo \"$ip\" | xargs": "",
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
              "taskId": "bc6607cf-6055-4e83-8593-81ffd8551080",
              "version": "1.*",
              "name": "CONTROL-M",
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
                "AGCMNDATA": "$(AGCMNDATA)",
                "ATCMNDATA": "$(ATCMNDATA)",
                "CGC_UNIDADE_DES": "$(CGC_UNIDADE_DES)",
                "CGC_UNIDADE_OPS": "$(CGC_UNIDADE_OPS)",
                "CTMPERMHOSTS": "$(CTMPERMHOSTS)",
                "CTMSHOST": "$(CTMSHOST)",
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)"
              }
            },
            {
              "environment": {},
              "taskId": "bcea8d8d-783f-4b5d-a36b-3a115abbccb8",
              "version": "1.*",
              "name": "Deploy Batch",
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
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "quantidade_vm": "$(quantidade_vm)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)",
                "URL_DEPLOY": "$(URL_DEPLOY)"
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
        "id": 574640,
        "url": "https://devops.caixa/projetos/98fe0311-ffd2-418a-9d0d-507043380abd/_apis/Release/releases/574640",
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
      "badgeUrl": "https://devops.caixa/projetos/_apis/public/Release/badge/98fe0311-ffd2-418a-9d0d-507043380abd/3724/17363"
    },
    {
      "id": 17364,
      "name": "EC TQS",
      "rank": 2,
      "owner": {
        "displayName": "Valdete Hebia Franca",
        "url": "https://devops.caixa/projetos/_apis/Identities/f628bf72-f42c-42f4-b667-84ec249dc3a6",
        "_links": {
          "avatar": {
            "href": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2"
          }
        },
        "id": "f628bf72-f42c-42f4-b667-84ec249dc3a6",
        "uniqueName": "CORPCAIXA\\p550570",
        "imageUrl": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2",
        "inactive": true,
        "descriptor": "win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2"
      },
      "variables": {
        "CTMPERMHOSTS": {
          "value": "sspdeaprlx0028"
        },
        "CTMSHOST": {
          "value": "sspdeaprlx0028"
        },
        "sistema_ambiente": {
          "value": "tqs"
        },
        "site": {
          "value": "ctc_nprd"
        }
      },
      "variableGroups": [
        2648,
        2687,
        1232
      ],
      "preDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": true,
            "isNotificationOn": false,
            "id": 57571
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
        "id": 57578
      },
      "postDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": true,
            "isNotificationOn": false,
            "id": 57581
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
              "name": "Recupera Donwload Secure File Default NPRD ",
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
              "taskId": "eb88aa5b-8d4c-465f-ad16-272e013498c3",
              "version": "2.*",
              "name": "Cria_VM_Terraform ",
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
                "echo \"$ip\" | xargs": "",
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
              "taskId": "bc6607cf-6055-4e83-8593-81ffd8551080",
              "version": "1.*",
              "name": "CONTROL-M",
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
                "AGCMNDATA": "$(AGCMNDATA)",
                "ATCMNDATA": "$(ATCMNDATA)",
                "CGC_UNIDADE_DES": "$(CGC_UNIDADE_DES)",
                "CGC_UNIDADE_OPS": "$(CGC_UNIDADE_OPS)",
                "CTMPERMHOSTS": "$(CTMPERMHOSTS)",
                "CTMSHOST": "$(CTMSHOST)",
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)"
              }
            },
            {
              "environment": {},
              "taskId": "bcea8d8d-783f-4b5d-a36b-3a115abbccb8",
              "version": "1.*",
              "name": "Deploy Batch",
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
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "quantidade_vm": "$(quantidade_vm)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)",
                "URL_DEPLOY": "$(URL_DEPLOY)"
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
        "id": 574640,
        "url": "https://devops.caixa/projetos/98fe0311-ffd2-418a-9d0d-507043380abd/_apis/Release/releases/574640",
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
      "badgeUrl": "https://devops.caixa/projetos/_apis/public/Release/badge/98fe0311-ffd2-418a-9d0d-507043380abd/3724/17364"
    },
    {
      "id": 17365,
      "name": "EC HMP",
      "rank": 5,
      "owner": {
        "displayName": "Valdete Hebia Franca",
        "url": "https://devops.caixa/projetos/_apis/Identities/f628bf72-f42c-42f4-b667-84ec249dc3a6",
        "_links": {
          "avatar": {
            "href": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2"
          }
        },
        "id": "f628bf72-f42c-42f4-b667-84ec249dc3a6",
        "uniqueName": "CORPCAIXA\\p550570",
        "imageUrl": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2",
        "inactive": true,
        "descriptor": "win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2"
      },
      "variables": {
        "sistema_ambiente": {
          "value": "hmp"
        }
      },
      "variableGroups": [
        2648,
        12,
        2015
      ],
      "preDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": true,
            "isNotificationOn": false,
            "id": 57572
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
        "id": 57577
      },
      "postDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": true,
            "isNotificationOn": false,
            "id": 57582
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
              "taskId": "eb88aa5b-8d4c-465f-ad16-272e013498c3",
              "version": "2.*",
              "name": "Cria_VM_Terraform ",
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
                "echo \"$ip\" | xargs": "",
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
              "taskId": "bcea8d8d-783f-4b5d-a36b-3a115abbccb8",
              "version": "1.*",
              "name": "Deploy Batch",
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
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "quantidade_vm": "$(quantidade_vm)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)",
                "URL_DEPLOY": "$(URL_DEPLOY)"
              }
            },
            {
              "environment": {},
              "taskId": "bc6607cf-6055-4e83-8593-81ffd8551080",
              "version": "1.*",
              "name": "CONTROL-M",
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
                "AGCMNDATA": "$(AGCMNDATA)",
                "ATCMNDATA": "$(ATCMNDATA)",
                "CGC_UNIDADE_DES": "$(CGC_UNIDADE_DES)",
                "CGC_UNIDADE_OPS": "$(CGC_UNIDADE_OPS)",
                "CTMPERMHOSTS": "$(CTMPERMHOSTS)",
                "CTMSHOST": "$(CTMSHOST)",
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)"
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
        "id": 568123,
        "url": "https://devops.caixa/projetos/98fe0311-ffd2-418a-9d0d-507043380abd/_apis/Release/releases/568123",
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
      "badgeUrl": "https://devops.caixa/projetos/_apis/public/Release/badge/98fe0311-ffd2-418a-9d0d-507043380abd/3724/17365"
    },
    {
      "id": 17367,
      "name": "EC PRD DTC",
      "rank": 6,
      "owner": {
        "displayName": "Valdete Hebia Franca",
        "url": "https://devops.caixa/projetos/_apis/Identities/f628bf72-f42c-42f4-b667-84ec249dc3a6",
        "_links": {
          "avatar": {
            "href": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2"
          }
        },
        "id": "f628bf72-f42c-42f4-b667-84ec249dc3a6",
        "uniqueName": "CORPCAIXA\\p550570",
        "imageUrl": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2",
        "inactive": true,
        "descriptor": "win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2"
      },
      "variables": {
        "sistema_ambiente": {
          "value": "prd"
        },
        "site": {
          "value": "dtc_pcn"
        },
        "tf_var_template_name": {
          "value": "controlm9p-openjdk17-rhel93-v006"
        }
      },
      "variableGroups": [
        2904
      ],
      "preDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": true,
            "isNotificationOn": false,
            "id": 57574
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
        "id": 57575
      },
      "postDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": false,
            "isNotificationOn": false,
            "approver": {
              "displayName": "[Caixa]\\SaoPaulo-Aprovador",
              "url": "https://devops.caixa/projetos/_apis/Identities/6fd41a22-03a1-49da-976b-bbcfa597c6aa",
              "_links": {
                "avatar": {
                  "href": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/vssgp.Uy0xLTktMTU1MTM3NDI0NS0xMDQ1OTc0MTgyLTQwMjExMDI0MTMtMjM2MjU0NzEzMy01NDU5MTE3NzktMS0xMDQ0Mzk1NDc5LTQxNTg2ODYwMjktMjYyODQwMzgyNC0zMzc1MDAwNzk1"
                }
              },
              "id": "6fd41a22-03a1-49da-976b-bbcfa597c6aa",
              "uniqueName": "vstfs:///Classification/TeamProject/98fe0311-ffd2-418a-9d0d-507043380abd\\SaoPaulo-Aprovador",
              "imageUrl": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/vssgp.Uy0xLTktMTU1MTM3NDI0NS0xMDQ1OTc0MTgyLTQwMjExMDI0MTMtMjM2MjU0NzEzMy01NDU5MTE3NzktMS0xMDQ0Mzk1NDc5LTQxNTg2ODYwMjktMjYyODQwMzgyNC0zMzc1MDAwNzk1",
              "isContainer": true,
              "descriptor": "vssgp.Uy0xLTktMTU1MTM3NDI0NS0xMDQ1OTc0MTgyLTQwMjExMDI0MTMtMjM2MjU0NzEzMy01NDU5MTE3NzktMS0xMDQ0Mzk1NDc5LTQxNTg2ODYwMjktMjYyODQwMzgyNC0zMzc1MDAwNzk1"
            },
            "id": 61761
          }
        ],
        "approvalOptions": {
          "requiredApproverCount": null,
          "releaseCreatorCanBeApprover": true,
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
              "taskId": "eb88aa5b-8d4c-465f-ad16-272e013498c3",
              "version": "2.*",
              "name": "Cria_VM_Terraform ",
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
                "echo \"$ip\" | xargs": "",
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
              "taskId": "bcea8d8d-783f-4b5d-a36b-3a115abbccb8",
              "version": "1.*",
              "name": "Deploy Batch",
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
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "quantidade_vm": "$(quantidade_vm)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)",
                "URL_DEPLOY": "$(URL_DEPLOY)"
              }
            },
            {
              "environment": {},
              "taskId": "1baa23cc-13c9-4bde-902f-95f156cc2e4a",
              "version": "5.*",
              "name": "Configura_JBOSS_INSTALA_MONITORACAO",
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
                "CGC_UNIDADE_DES": "$(CGC_UNIDADE_DES)",
                "CGC_UNIDADE_OPS": "$(CGC_UNIDADE_OPS)",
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
              "taskId": "bc6607cf-6055-4e83-8593-81ffd8551080",
              "version": "1.*",
              "name": "CONTROL-M",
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
                "AGCMNDATA": "$(AGCMNDATA)",
                "ATCMNDATA": "$(ATCMNDATA)",
                "CGC_UNIDADE_DES": "$(CGC_UNIDADE_DES)",
                "CGC_UNIDADE_OPS": "$(CGC_UNIDADE_OPS)",
                "CTMPERMHOSTS": "$(CTMPERMHOSTS)",
                "CTMSHOST": "$(CTMSHOST)",
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)"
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
        "id": 493205,
        "url": "https://devops.caixa/projetos/98fe0311-ffd2-418a-9d0d-507043380abd/_apis/Release/releases/493205",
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
      "badgeUrl": "https://devops.caixa/projetos/_apis/public/Release/badge/98fe0311-ffd2-418a-9d0d-507043380abd/3724/17367"
    },
    {
      "id": 18663,
      "name": "EC PRD CTC",
      "rank": 7,
      "owner": {
        "displayName": "[Caixa]\\.Implantacao",
        "url": "https://devops.caixa/projetos/_apis/Identities/0833baa7-083a-4ef2-bb96-82b51c3febe0",
        "_links": {
          "avatar": {
            "href": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/vssgp.Uy0xLTktMTU1MTM3NDI0NS0xMDQ1OTc0MTgyLTQwMjExMDI0MTMtMjM2MjU0NzEzMy01NDU5MTE3NzktMS0yMjQ3NjI4MzEyLTI2ODcwOTE4OS0yODQyMDA1NTg3LTQ0NTE5NzM0Ng"
          }
        },
        "id": "0833baa7-083a-4ef2-bb96-82b51c3febe0",
        "uniqueName": "vstfs:///Classification/TeamProject/98fe0311-ffd2-418a-9d0d-507043380abd\\.Implantacao",
        "imageUrl": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/vssgp.Uy0xLTktMTU1MTM3NDI0NS0xMDQ1OTc0MTgyLTQwMjExMDI0MTMtMjM2MjU0NzEzMy01NDU5MTE3NzktMS0yMjQ3NjI4MzEyLTI2ODcwOTE4OS0yODQyMDA1NTg3LTQ0NTE5NzM0Ng",
        "isContainer": true,
        "descriptor": "vssgp.Uy0xLTktMTU1MTM3NDI0NS0xMDQ1OTc0MTgyLTQwMjExMDI0MTMtMjM2MjU0NzEzMy01NDU5MTE3NzktMS0yMjQ3NjI4MzEyLTI2ODcwOTE4OS0yODQyMDA1NTg3LTQ0NTE5NzM0Ng"
      },
      "variables": {
        "AGCMNDATA": {
          "value": "8008"
        },
        "ATCMNDATA": {
          "value": "8007"
        },
        "CTMPERMHOSTS": {
          "value": "dt7261lx444"
        },
        "CTMSHOST": {
          "value": "dt7261lx444"
        },
        "sistema_ambiente": {
          "value": "prd"
        },
        "site": {
          "value": "ctc_npcn"
        },
        "tf_var_template_name": {
          "value": "controlm9p-openjdk17-rhel93-v006"
        }
      },
      "variableGroups": [
        13,
        2013,
        2722
      ],
      "preDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": false,
            "isNotificationOn": false,
            "approver": {
              "displayName": "[Caixa]\\SaoPaulo-Aprovador",
              "url": "https://devops.caixa/projetos/_apis/Identities/6fd41a22-03a1-49da-976b-bbcfa597c6aa",
              "_links": {
                "avatar": {
                  "href": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/vssgp.Uy0xLTktMTU1MTM3NDI0NS0xMDQ1OTc0MTgyLTQwMjExMDI0MTMtMjM2MjU0NzEzMy01NDU5MTE3NzktMS0xMDQ0Mzk1NDc5LTQxNTg2ODYwMjktMjYyODQwMzgyNC0zMzc1MDAwNzk1"
                }
              },
              "id": "6fd41a22-03a1-49da-976b-bbcfa597c6aa",
              "uniqueName": "vstfs:///Classification/TeamProject/98fe0311-ffd2-418a-9d0d-507043380abd\\SaoPaulo-Aprovador",
              "imageUrl": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/vssgp.Uy0xLTktMTU1MTM3NDI0NS0xMDQ1OTc0MTgyLTQwMjExMDI0MTMtMjM2MjU0NzEzMy01NDU5MTE3NzktMS0xMDQ0Mzk1NDc5LTQxNTg2ODYwMjktMjYyODQwMzgyNC0zMzc1MDAwNzk1",
              "isContainer": true,
              "descriptor": "vssgp.Uy0xLTktMTU1MTM3NDI0NS0xMDQ1OTc0MTgyLTQwMjExMDI0MTMtMjM2MjU0NzEzMy01NDU5MTE3NzktMS0xMDQ0Mzk1NDc5LTQxNTg2ODYwMjktMjYyODQwMzgyNC0zMzc1MDAwNzk1"
            },
            "id": 62287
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
        "id": 62288
      },
      "postDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": true,
            "isNotificationOn": false,
            "id": 62289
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
              "taskId": "eb88aa5b-8d4c-465f-ad16-272e013498c3",
              "version": "2.*",
              "name": "Cria_VM_Terraform ",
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
                "echo \"$ip\" | xargs": "",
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
                "secureFile": "181c2002-42b1-4fed-9e74-be4fab8ff9de",
                "retryCount": "8",
                "socketTimeout": ""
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
              "taskId": "bcea8d8d-783f-4b5d-a36b-3a115abbccb8",
              "version": "1.*",
              "name": "Deploy Batch",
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
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "quantidade_vm": "$(quantidade_vm)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)",
                "URL_DEPLOY": "$(URL_DEPLOY)"
              }
            },
            {
              "environment": {},
              "taskId": "bc6607cf-6055-4e83-8593-81ffd8551080",
              "version": "1.*",
              "name": "CONTROL-M",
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
                "AGCMNDATA": "$(AGCMNDATA)",
                "ATCMNDATA": "$(ATCMNDATA)",
                "CGC_UNIDADE_DES": "$(CGC_UNIDADE_DES)",
                "CGC_UNIDADE_OPS": "$(CGC_UNIDADE_OPS)",
                "CTMPERMHOSTS": "$(CTMPERMHOSTS)",
                "CTMSHOST": "$(CTMSHOST)",
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)"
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
      "conditions": [],
      "executionPolicy": {
        "concurrencyCount": 1,
        "queueDepthCount": 0
      },
      "schedules": [],
      "currentRelease": {
        "id": 570052,
        "url": "https://devops.caixa/projetos/98fe0311-ffd2-418a-9d0d-507043380abd/_apis/Release/releases/570052",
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
      "badgeUrl": "https://devops.caixa/projetos/_apis/public/Release/badge/98fe0311-ffd2-418a-9d0d-507043380abd/3724/18663"
    },
    {
      "id": 24694,
      "name": "EC TGE",
      "rank": 3,
      "owner": {
        "displayName": "Valdete Hebia Franca",
        "url": "https://devops.caixa/projetos/_apis/Identities/f628bf72-f42c-42f4-b667-84ec249dc3a6",
        "_links": {
          "avatar": {
            "href": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2"
          }
        },
        "id": "f628bf72-f42c-42f4-b667-84ec249dc3a6",
        "uniqueName": "CORPCAIXA\\p550570",
        "imageUrl": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2",
        "inactive": true,
        "descriptor": "win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2"
      },
      "variables": {
        "CTMPERMHOSTS": {
          "value": "sspdeaprlx0028"
        },
        "CTMSHOST": {
          "value": "sspdeaprlx0028"
        },
        "sistema_ambiente": {
          "value": "des"
        },
        "sistema_nome": {
          "value": "siifx-batch-vm-tge"
        },
        "site": {
          "value": "ctc_nprd"
        }
      },
      "variableGroups": [
        2648,
        2687,
        3372
      ],
      "preDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": true,
            "isNotificationOn": false,
            "id": 84323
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
        "id": 84324
      },
      "postDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": true,
            "isNotificationOn": false,
            "id": 84325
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
              "taskId": "eb88aa5b-8d4c-465f-ad16-272e013498c3",
              "version": "2.*",
              "name": "Cria_VM_Terraform ",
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
                "echo \"$ip\" | xargs": "",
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
                "secureFile": "ea550d4d-d78e-4d3a-8013-6c8fe7e6f383",
                "retryCount": "8",
                "socketTimeout": ""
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
              "taskId": "bcea8d8d-783f-4b5d-a36b-3a115abbccb8",
              "version": "1.*",
              "name": "Deploy Batch",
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
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "quantidade_vm": "$(quantidade_vm)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)",
                "URL_DEPLOY": "$(URL_DEPLOY)"
              }
            },
            {
              "environment": {},
              "taskId": "bc6607cf-6055-4e83-8593-81ffd8551080",
              "version": "1.*",
              "name": "CONTROL-M",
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
                "AGCMNDATA": "$(AGCMNDATA)",
                "ATCMNDATA": "$(ATCMNDATA)",
                "CGC_UNIDADE_DES": "$(CGC_UNIDADE_DES)",
                "CGC_UNIDADE_OPS": "$(CGC_UNIDADE_OPS)",
                "CTMPERMHOSTS": "$(CTMPERMHOSTS)",
                "CTMSHOST": "$(CTMSHOST)",
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)"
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
        "id": 466197,
        "url": "https://devops.caixa/projetos/98fe0311-ffd2-418a-9d0d-507043380abd/_apis/Release/releases/466197",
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
      "badgeUrl": "https://devops.caixa/projetos/_apis/public/Release/badge/98fe0311-ffd2-418a-9d0d-507043380abd/3724/24694"
    },
    {
      "id": 29478,
      "name": "EC TGS",
      "rank": 4,
      "owner": {
        "displayName": "Valdete Hebia Franca",
        "url": "https://devops.caixa/projetos/_apis/Identities/f628bf72-f42c-42f4-b667-84ec249dc3a6",
        "_links": {
          "avatar": {
            "href": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2"
          }
        },
        "id": "f628bf72-f42c-42f4-b667-84ec249dc3a6",
        "uniqueName": "CORPCAIXA\\p550570",
        "imageUrl": "https://devops.caixa/projetos/_apis/GraphProfile/MemberAvatars/win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2",
        "inactive": true,
        "descriptor": "win.Uy0xLTUtMjEtMjk5NDYzNzUxMS03OTAwMzE5NzgtMTc5Nzc0NDY2NS0xNDQ3ODQ2"
      },
      "variables": {
        "CTMPERMHOSTS": {
          "value": "sspdeaprlx0028"
        },
        "CTMSHOST": {
          "value": "sspdeaprlx0028"
        },
        "sistema_ambiente": {
          "value": "des"
        },
        "sistema_nome": {
          "value": "siifx-batch-vm-tgs"
        },
        "site": {
          "value": "ctc_nprd"
        }
      },
      "variableGroups": [
        2648,
        2687,
        17774
      ],
      "preDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": true,
            "isNotificationOn": false,
            "id": 101577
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
        "id": 101578
      },
      "postDeployApprovals": {
        "approvals": [
          {
            "rank": 1,
            "isAutomated": true,
            "isNotificationOn": false,
            "id": 101579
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
              "name": "Recupera Donwload Secure File Default NPRD ",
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
              "enabled": false,
              "alwaysRun": false,
              "continueOnError": false,
              "timeoutInMinutes": 0,
              "retryCountOnTaskFailure": 0,
              "definitionType": "task",
              "overrideInputs": {},
              "condition": "succeeded()",
              "inputs": {
                "secureFile": "ea550d4d-d78e-4d3a-8013-6c8fe7e6f383",
                "retryCount": "8",
                "socketTimeout": ""
              }
            },
            {
              "environment": {},
              "taskId": "eb88aa5b-8d4c-465f-ad16-272e013498c3",
              "version": "2.*",
              "name": "Cria_VM_Terraform ",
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
                "echo \"$ip\" | xargs": "",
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
              "taskId": "bc6607cf-6055-4e83-8593-81ffd8551080",
              "version": "1.*",
              "name": "CONTROL-M",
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
                "AGCMNDATA": "$(AGCMNDATA)",
                "ATCMNDATA": "$(ATCMNDATA)",
                "CGC_UNIDADE_DES": "$(CGC_UNIDADE_DES)",
                "CGC_UNIDADE_OPS": "$(CGC_UNIDADE_OPS)",
                "CTMPERMHOSTS": "$(CTMPERMHOSTS)",
                "CTMSHOST": "$(CTMSHOST)",
                "DIR_ANSIBLE": "$(DIR_ANSIBLE)",
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)"
              }
            },
            {
              "environment": {},
              "taskId": "bcea8d8d-783f-4b5d-a36b-3a115abbccb8",
              "version": "1.*",
              "name": "Deploy Batch",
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
                "HOME_ADS_AGENT": "$(HOME_ADS_AGENT)",
                "quantidade_vm": "$(quantidade_vm)",
                "sistema_ambiente": "$(sistema_ambiente)",
                "sistema_nome": "$(sistema_nome)",
                "site": "$(site)",
                "URL_DEPLOY": "$(URL_DEPLOY)"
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
        "id": 574640,
        "url": "https://devops.caixa/projetos/98fe0311-ffd2-418a-9d0d-507043380abd/_apis/Release/releases/574640",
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
      "badgeUrl": "https://devops.caixa/projetos/_apis/public/Release/badge/98fe0311-ffd2-418a-9d0d-507043380abd/3724/29478"
    }
  ],
  "artifacts": [
    {
      "sourceId": "98fe0311-ffd2-418a-9d0d-507043380abd:758",
      "type": "Build",
      "alias": "_SIIFX-batch",
      "definitionReference": {
        "artifactSourceDefinitionUrl": {
          "id": "https://devops.caixa/_permalink/_build/index?collectionId=7b4c9d5c-b041-4798-8dcb-fb11786a173b&projectId=98fe0311-ffd2-418a-9d0d-507043380abd&definitionId=758",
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
          "id": "758",
          "name": "SIIFX-batch"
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
      "sourceId": "98fe0311-ffd2-418a-9d0d-507043380abd:0d0dd78a-57f0-4c6e-886e-df4c7999a448",
      "type": "Git",
      "alias": "_SIIFX-batch-config",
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
          "id": "0d0dd78a-57f0-4c6e-886e-df4c7999a448",
          "name": "SIIFX-batch-config"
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
  "comment": "WO0000082715768",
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
  "id": 3724,
  "name": "SIIFX-batch",
  "path": "\\SIIFX",
  "projectReference": null,
  "url": "https://devops.caixa/projetos/98fe0311-ffd2-418a-9d0d-507043380abd/_apis/Release/definitions/3724",
  "_links": {
    "self": {
      "href": "https://devops.caixa/projetos/98fe0311-ffd2-418a-9d0d-507043380abd/_apis/Release/definitions/3724"
    },
    "web": {
      "href": "https://devops.caixa/projetos/98fe0311-ffd2-418a-9d0d-507043380abd/_release?definitionId=3724"
    }
  }
}



<img width="1849" height="892" alt="image" src="https://github.com/user-attachments/assets/332ffc8a-37ec-4bc3-98bc-c217e96d297c" />


Skip to main content
projetos
/
Caixa
/
Pipelines
/
Releases
/
SIIFX-batch
Search








All pipelines

SIIFX

SIIFX-batch
Predefined variables
Filter by keywords
Scope


AGCMNDATA
18008
AGCMNDATA
8008
ATCMNDATA
18007
ATCMNDATA
8007
CGC_UNIDADE_DES
7390
CGC_UNIDADE_OPS
7261
CTMPERMHOSTS
sspdeaprlx0028
CTMPERMHOSTS
sspdeaprlx0028
CTMPERMHOSTS
sspdeaprlx0028
CTMPERMHOSTS
sspdeaprlx0028
CTMPERMHOSTS
dt7261lx444
CTMSHOST
sspdeaprlx0028
CTMSHOST
sspdeaprlx0028
CTMSHOST
sspdeaprlx0028
CTMSHOST
sspdeaprlx0028
CTMSHOST
dt7261lx444
http_context_additional
http_context_default
/siifx-batch
http_sso
no
HTTPS_PROXY
http://proxynuvem.caixa:80
PASSWORD_TRUSTSTORE
changeit
produto_nome_vm
Jboss EAP
produto_versao_vm
7.1
sistema_ambiente
des
sistema_ambiente
tqs
sistema_ambiente
des
sistema_ambiente
des
sistema_ambiente
hmp
sistema_ambiente
prd
sistema_ambiente
prd
sistema_nome
siifx-batch-vm
sistema_nome
siifx-batch-vm-tge
sistema_nome
siifx-batch-vm-tgs
site
ctc_nprd
site
ctc_nprd
site
ctc_nprd
site
ctc_nprd
site
dtc_pcn
site
ctc_npcn
tf_var_farm
1
tf_var_quant
1
tf_var_template_name
controlm9p-openjdk17-rhel93-v006
tf_var_template_name
controlm9p-openjdk17-rhel93-v006
tf_var_template_name
controlm9p-openjdk17-rhel93-v006
vm_destroy_before_create

Select a release pipeline to view its releases

1 pipelines found

Showing filters 1 through 2

Showing filters 1 through 2

Showing filters 1 through 2

Expanded

Collapsed

No pipelines match your search

Select a release pipeline to view its releases

4 pipelines found

Row 2

Row 2

Row 9

Row 2

Row 3

Showing 26 deployments

Row 2

Row 8

Row 2

Showing filters 1 through 2

Skip to main content
projetos
/
Caixa
/
Pipelines
/
Releases
/
SIIFX-batch
Search








All pipelines

SIIFX

SIIFX-batch
Predefined variables
Usuario-Azure-DevOps (12)
Scopes: Release
OKD-PRODUTOS (8)
Credenciais para o Cluster OKD4 de PRODUTOS
Scopes: Release
SonarQube Variables (1)
Variáveis com dados do SonarQube
Scopes: Release
MONITORACAO_LOGS (4)
REQ000143540550 - Conforme autorizado na req por FLAVIO ALMEIDA GAGLIARDI, removido as variáveis JAVA_OPTS_MONITORING e URL_APM_SERVER, por entrar em conflitos com releases que utilizam o Application Insights
Scopes: Release
TERRAFORM-ESTEIRA-COMMON (8)
WO0000079295714 - add variável INFRAFACIL
Scopes: Release
ANSIBLE_JBOSS_VM_VERSION_3 (11)
WO0000072264656 - Config Portal Infrafácil NO_PROXY cadsvgerap027-1.intra.caixa.gov.br, 10.122.144.168
Scopes: Release
Compartilhamentos (4)
Scopes: Release
TERRAFORM-ESTEIRA-NPRD (15)
Variáveis do terraform para automação de ambientes
Scopes: EC DES,EC TQS,EC TGE,EC TGS,EC HMP
sample-java-des (13)
WO0000081293906 - SISME
Scopes: EC DES,EC TQS,EC TGE,EC TGS
JVM_HEAP_MAX
4096m
JVM_HEAP_MIN
4096m
JVM_METASPACE_MAX
512m
JVM_METASPACE_MIN
512M
PASSWORD_TRUSTSTORE
changeit
PATH_DESTINO
/sample
PATH_NFS
/ifs/CADSVISISD4/SERVIDORES/CESTI/SAMPLE_DES
SERVER_NFS
nfsctcnprd.ctc.caixa
SIZE_VOLUME
50Gi
SSO_URL_INTERNET
https://login.des.caixa.gov.br
SSO_URL_INTRANET
https://login.des.caixa
TESTE_TRUST
caixa-truststore-acteste-nprd.jks
VERSAO
$(Build.BuildNumber)
SIIFX-batch-des (40)

Scopes: EC DES
DB_ALIAS
alias_sifxds01
DB_IDLE
3
DB_PASS
********
DB_POOL_MAX
32
DB_POOL_MIN
8
DB_URL
jdbc:oracle:thin:@(DESCRIPTION=(ADDRESS_LIST=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)))(CONNECT_DATA=(SERVICE_NAME=orad01bc)))
DB_USER
SIFXDS01
DEEP_LINK_SIGMS
/SIIBC/internamobile#!/rendaFixa_consulta_aplica_resgata.processa
JAVA_OPTIONS_APPEND
-Djavax.net.ssl.trustStore=/opt/batch/securefiles/caixa-truststore-acteste-nprd.jks -Djavax.net.ssl.trustStorePassword=changeit
JVM_HEAP_MAX
2048m
JVM_HEAP_MIN
1024m
JVM_METASPACE_MAX
512m
JVM_METASPACE_MIN
256m
KEYSTORE
/opt/jboss/standalone/configuration/dskeystore_des_siifx.jceks
LOG_LEVEL
ERROR
NFS_ENDPOINT_ISILON
nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH
NFS_ENDPOINT_ISILON_2
nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX
NFS_ENDPOINT_ISILON_3
nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF
NFS_ENDPOINT_ISILON_4
nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA
NFS_MOUNT_POINT_ISILON
/SIIFX
NFS_MOUNT_POINT_ISILON_2
/SIIFX_B2B
NFS_MOUNT_POINT_ISILON_3
/SIIFX_SIISF
NFS_MOUNT_POINT_ISILON_4
/SIIFX_SIGMS
NSGD_DESFAZ_CREDITO
https://api.des.caixa:8443/conta-deposito/lancamentos-financeiros/v1/desfazimento/credito
NSGD_DESFAZ_DEBITO
https://api.des.caixa:8443/conta-deposito/lancamentos-financeiros/v1/desfazimento/debito
NSGD_KEY
********
ORA_DRIVE
oracle.jdbc.driver.OracleDriver
PARALLEL
8
SERVER_LOG_LEVEL
INFO
SICLI_LISTA_SEGMENTO
https://api.des.caixa:8443/cadastro/dominios/v1/segmentos
SIIFX_DATAGRID_HOST
caddeapllx2221.agil.nprd.caixa.gov.br
SIIFX_DATAGRID_PASS
********
SIIFX_DATAGRID_PORT
11222
SIIFX_DATAGRID_USER
sifxds04
SIZE_GERA_RENDIMENTOS
1000
TASK_CORE_POOL_SIZE
16
TASK_MAX_POOL_SIZE
32
TASK_QUEUE_CAPACITY
32
TOKEN_HOST
https://login.des.caixa/auth/realms/intranet/protocol/openid-connect/token
TOKEN_KEY
********
SIIFX-batch-tqs (40)
Scopes: EC TQS
SIIFX-batch-tge (38)
Scopes: EC TGE
SIIFX-batch-tgs (40)
Scopes: EC TGS
sample-java-hmp (13)
WO0000081430821
Scopes: EC HMP
SIIFX-batch-hmp (14)
Scopes: EC HMP
TERRAFORM-ESTEIRA-PRD-DTC-PCN (13)
Variáveis do terraform para automação de ambientes
Scopes: EC PRD DTC
sample-java-prd (10)
Scopes: EC PRD CTC
SIIFX-batch-prd (51)
Scopes: EC PRD CTC
TERRAFORM-ESTEIRA-PRD-CTC-NPCN (17)
Variáveis do terraform para automação de ambientes TERRAFORM_VSPHERE_POOL - RP_ESTEIRAS_AGEIS_NPCN_CTC_V7 13/03/2025
Scopes: EC PRD CTC
|Manage variable groups
Select a release pipeline to view its releases

1 pipelines found

Showing filters 1 through 2

Showing filters 1 through 2

Showing filters 1 through 2

Expanded

Collapsed

No pipelines match your search

Select a release pipeline to view its releases

4 pipelines found

Row 2

Row 2

Row 9

Row 2

Row 3

Showing 26 deployments

Row 2

Row 8

Row 2

Showing filters 1 through 2


Skip to main content
projetos
/
Caixa
/
Pipelines
/
Releases
/
SIIFX-batch
Search








All pipelines

SIIFX

SIIFX-batch
Predefined variables
Usuario-Azure-DevOps (12)
Scopes: Release
OKD-PRODUTOS (8)
Credenciais para o Cluster OKD4 de PRODUTOS
Scopes: Release
SonarQube Variables (1)
Variáveis com dados do SonarQube
Scopes: Release
MONITORACAO_LOGS (4)
REQ000143540550 - Conforme autorizado na req por FLAVIO ALMEIDA GAGLIARDI, removido as variáveis JAVA_OPTS_MONITORING e URL_APM_SERVER, por entrar em conflitos com releases que utilizam o Application Insights
Scopes: Release
TERRAFORM-ESTEIRA-COMMON (8)
WO0000079295714 - add variável INFRAFACIL
Scopes: Release
ANSIBLE_JBOSS_VM_VERSION_3 (11)
WO0000072264656 - Config Portal Infrafácil NO_PROXY cadsvgerap027-1.intra.caixa.gov.br, 10.122.144.168
Scopes: Release
Compartilhamentos (4)
Scopes: Release
TERRAFORM-ESTEIRA-NPRD (15)
Variáveis do terraform para automação de ambientes
Scopes: EC DES,EC TQS,EC TGE,EC TGS,EC HMP
sample-java-des (13)
WO0000081293906 - SISME
Scopes: EC DES,EC TQS,EC TGE,EC TGS
JVM_HEAP_MAX
4096m
JVM_HEAP_MIN
4096m
JVM_METASPACE_MAX
512m
JVM_METASPACE_MIN
512M
PASSWORD_TRUSTSTORE
changeit
PATH_DESTINO
/sample
PATH_NFS
/ifs/CADSVISISD4/SERVIDORES/CESTI/SAMPLE_DES
SERVER_NFS
nfsctcnprd.ctc.caixa
SIZE_VOLUME
50Gi
SSO_URL_INTERNET
https://login.des.caixa.gov.br
SSO_URL_INTRANET
https://login.des.caixa
TESTE_TRUST
caixa-truststore-acteste-nprd.jks
VERSAO
$(Build.BuildNumber)
SIIFX-batch-des (40)

Scopes: EC DES
DB_ALIAS
alias_sifxds01
DB_IDLE
3
DB_PASS
********
DB_POOL_MAX
32
DB_POOL_MIN
8
DB_URL
jdbc:oracle:thin:@(DESCRIPTION=(ADDRESS_LIST=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)))(CONNECT_DATA=(SERVICE_NAME=orad01bc)))
DB_USER
SIFXDS01
DEEP_LINK_SIGMS
/SIIBC/internamobile#!/rendaFixa_consulta_aplica_resgata.processa
JAVA_OPTIONS_APPEND
-Djavax.net.ssl.trustStore=/opt/batch/securefiles/caixa-truststore-acteste-nprd.jks -Djavax.net.ssl.trustStorePassword=changeit
JVM_HEAP_MAX
2048m
JVM_HEAP_MIN
1024m
JVM_METASPACE_MAX
512m
JVM_METASPACE_MIN
256m
KEYSTORE
/opt/jboss/standalone/configuration/dskeystore_des_siifx.jceks
LOG_LEVEL
ERROR
NFS_ENDPOINT_ISILON
nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH
NFS_ENDPOINT_ISILON_2
nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX
NFS_ENDPOINT_ISILON_3
nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF
NFS_ENDPOINT_ISILON_4
nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA
NFS_MOUNT_POINT_ISILON
/SIIFX
NFS_MOUNT_POINT_ISILON_2
/SIIFX_B2B
NFS_MOUNT_POINT_ISILON_3
/SIIFX_SIISF
NFS_MOUNT_POINT_ISILON_4
/SIIFX_SIGMS
NSGD_DESFAZ_CREDITO
https://api.des.caixa:8443/conta-deposito/lancamentos-financeiros/v1/desfazimento/credito
NSGD_DESFAZ_DEBITO
https://api.des.caixa:8443/conta-deposito/lancamentos-financeiros/v1/desfazimento/debito
NSGD_KEY
********
ORA_DRIVE
oracle.jdbc.driver.OracleDriver
PARALLEL
8
SERVER_LOG_LEVEL
INFO
SICLI_LISTA_SEGMENTO
https://api.des.caixa:8443/cadastro/dominios/v1/segmentos
SIIFX_DATAGRID_HOST
caddeapllx2221.agil.nprd.caixa.gov.br
SIIFX_DATAGRID_PASS
********
SIIFX_DATAGRID_PORT
11222
SIIFX_DATAGRID_USER
sifxds04
SIZE_GERA_RENDIMENTOS
1000
TASK_CORE_POOL_SIZE
16
TASK_MAX_POOL_SIZE
32
TASK_QUEUE_CAPACITY
32
TOKEN_HOST
https://login.des.caixa/auth/realms/intranet/protocol/openid-connect/token
TOKEN_KEY
********
SIIFX-batch-tqs (40)
Scopes: EC TQS
SIIFX-batch-tge (38)
Scopes: EC TGE
SIIFX-batch-tgs (40)
Scopes: EC TGS
sample-java-hmp (13)
WO0000081430821
Scopes: EC HMP
SIIFX-batch-hmp (14)
Scopes: EC HMP
TERRAFORM-ESTEIRA-PRD-DTC-PCN (13)
Variáveis do terraform para automação de ambientes
Scopes: EC PRD DTC
sample-java-prd (10)
Scopes: EC PRD CTC
SIIFX-batch-prd (51)
Scopes: EC PRD CTC
TERRAFORM-ESTEIRA-PRD-CTC-NPCN (17)
Variáveis do terraform para automação de ambientes TERRAFORM_VSPHERE_POOL - RP_ESTEIRAS_AGEIS_NPCN_CTC_V7 13/03/2025
Scopes: EC PRD CTC
|Manage variable groups
Select a release pipeline to view its releases

1 pipelines found

Showing filters 1 through 2

Showing filters 1 through 2

Showing filters 1 through 2

Expanded

Collapsed

No pipelines match your search

Select a release pipeline to view its releases

4 pipelines found

Row 2

Row 2

Row 9

Row 2

Row 3

Showing 26 deployments

Row 2

Row 8

Row 2

Showing filters 1 through 2

