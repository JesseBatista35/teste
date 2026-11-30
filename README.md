Solicitando um Cloud Shell.Succeeded. 
Connecting terminal...

Welcome to Azure Cloud Shell

Type "az" to use Azure CLI
Type "help" to learn about Cloud Shell

Your Cloud Shell session will be ephemeral so no files or system changes will persist beyond your current session.
jesse [ ~ ]$ az graph query -q "Resources | where properties contains '10.245.112.6' | project name, type, resourceGroup, subscriptionId" -o table
Preview version of extension is disabled by default for extension installation, enabled for modules without stable versions. 
Please run 'az config set extension.dynamic_install_allow_preview=true or false' to config it specifically. 
The command requires the extension resource-graph. Do you want to install it now? The command will continue to run after the extension is installed. (Y/n): y
Run 'az config set extension.use_dynamic_install=yes_without_prompt' to allow installing extensions without prompt.
Count    Total_records
-------  ---------------
4        4
jesse [ ~ ]$ az aks list --query "[].{nome:name, rg:resourceGroup, privado:apiServerAccessProfile.enablePrivateCluster}" -o table

jesse [ ~ ]$ az aks command invoke -g RG -n AKS --command "kubectl get ingress,svc,pods -A -o wide | grep -i gestao-canais"
(ResourceGroupNotFound) Resource group 'RG' could not be found.
Code: ResourceGroupNotFound
Message: Resource group 'RG' could not be found.
jesse [ ~ ]$ az aks command invoke -g RG -n AKS --command "kubectl get virtualservice,gateway -A | grep -i gestao-canais"
(ResourceGroupNotFound) Resource group 'RG' could not be found.
Code: ResourceGroupNotFound
Message: Resource group 'RG' could not be found.
jesse [ ~ ]$ az graph query -q "Resources | where properties contains '10.245.112.6' | project name, type, resourceGroup, subscriptionId" --query "data" -o table
Name                            ResourceGroup                        SubscriptionId
------------------------------  -----------------------------------  ------------------------------------
VNET-ADIMPLENCIA-NPRD           rg-vnet-adimplencia-nprd             c1cc33e3-506b-4e6b-bba9-d51fe3a3d799
kubernetes-internal             rg-managed-aks-pla-brazilsouth-nprd  c1cc33e3-506b-4e6b-bba9-d51fe3a3d799
pve-satfstate-pla-iam-nprd-nic  rg-terraform-remote-state            c1cc33e3-506b-4e6b-bba9-d51fe3a3d799
pve-satfstate-pla-lz-nprd-nic   rg-terraform-remote-state            c1cc33e3-506b-4e6b-bba9-d51fe3a3d799
jesse [ ~ ]$ 
jesse [ ~ ]$ 
jesse [ ~ ]$ az graph query -q "Resources | where type =~ 'microsoft.containerservice/managedclusters' | project name, resourceGroup, subscriptionId, location" --first 200 --query "data" -o table
Name                      ResourceGroup                                  SubscriptionId                        Location
------------------------  ---------------------------------------------  ------------------------------------  ---------------
AKS-CREDITO-DES003        rg-credito-dev                                 9b13a2f3-1e49-4e3e-b750-a6c8e3bc6998  brazilsouth
aks-aiops-lab-des-001     rg-superapp-des                                15864989-4f51-4a5c-94bb-4c41ec4a7df3  brazilsouth
aks-aixa-des              rg-aixa-des                                    79d9bbaa-3859-44cf-b27c-279bee846294  brazilsouth
aks-aixa-prd              rg-aixa-prd                                    2b6707e3-0bf0-40dc-8135-9d1316abd025  brazilsouth
aks-arrec-des             rg-arrecadacao-des                             283c0889-ce87-445a-9622-65197975cbaa  brazilsouth
aks-besu-piloto-des       rg-besu-piloto-des                             c4cbb4dc-8acb-46e0-b4d8-15044bf8ce13  brazilsouth
aks-ccf-nprd              rg-ccf-nprd                                    3ea7562e-7fa5-4275-8cba-4955b076ca97  brazilsouth
aks-ccl-nprd              rg-ccl-nprd                                    4627909c-c616-4a53-9150-5ce59a2bffe3  brazilsouth
aks-cme-nprd              rg-cme-nprd                                    b3a48c65-4fb5-4ff9-92bb-6d501a1299b3  brazilsouth
aks-cme-prd               rg-cme-prd                                     d8293a29-8273-44ca-8bb6-a1a649c32049  brazilsouth
aks-cob-nprd              rg-cob-nprd                                    60490cc2-3d73-422c-a6ad-3260bce76946  brazilsouth
aks-coe-des               rg-coe-des                                     d636ee99-712e-41a6-ba43-e85b5875e98f  brazilsouth
aks-coi-nprd              rg-coi-nprd                                    12647517-fda4-4768-a636-6e0ae97cdd8f  brazilsouth
aks-coi-prd               rg-coi-prd                                     c2380550-4b40-46f1-b358-74b4fe3bdf8f  brazilsouth
aks-crc-nprd              rg-crc-nprd                                    7dadff02-62b0-464d-9d6f-0617326bb053  brazilsouth
aks-crc-prd               rg-crc-prd                                     34aa77cb-76c0-4182-8b73-79de7b235e85  brazilsouth
aks-credito-prd-01        rg-iac-prd                                     bed7ee96-9a9b-4d35-8f42-fa4c68aa8d79  brazilsouth
aks-cri-nprd              rg-cri-nprd                                    785448ff-534e-44b6-8a8a-58209bee3205  brazilsouth
aks-crm-nprd              rg-crm-nprd                                    daa74d95-b1e0-4107-a10b-7fc657081034  brazilsouth
aks-dvi-prd               rg-dvi-prd                                     81a52b3d-08fc-41ba-a6bc-ee10f6f60483  brazilsouth
aks-edo-nprd              rg-edo-nprd                                    f918b949-df2d-4a93-a830-4040378eae21  brazilsouth
aks-edo-prd               rg-edo-prd                                     87d5a657-1884-44fe-a5fb-cf59596b652b  brazilsouth
aks-eds-nprd              rg-eds-nprd                                    dd669b46-a967-4a48-badf-b3a1dc6cbd3a  brazilsouth
aks-front-token-imov-des  rg_front_token_imov_des                        c4cbb4dc-8acb-46e0-b4d8-15044bf8ce13  brazilsouth
aks-fusionx-sandbox       rg-fusionx-sandbox                             f9d1c8c9-193a-4576-bbe0-f875796acc7c  brazilsouth
aks-gam-des               rg-gam-des                                     15864989-4f51-4a5c-94bb-4c41ec4a7df3  brazilsouth
aks-gam-prd               rg-gam-prd                                     fbf9ec42-a646-4ec5-8878-d1207e9ed057  brazilsouth
aks-gestao-nprd           rg-gestao-nprd                                 f87e0bb1-a297-48b2-ab4d-7e5dd6a3962d  brazilsouth
aks-gestao-prd            rg-gestao-prd                                  46bcc553-88d3-4241-9c20-593777bce5a2  brazilsouth
aks-gf-des                rg-gf-des                                      c8a024cd-af78-4549-88f4-2e952302b0f2  brazilsouth
aks-gf-prd                rg-gf-prd                                      b1f5779e-c358-4042-bb8e-f6ddfe041ae2  brazilsouth
aks-gia-nprd              rg-gia-nprd                                    d216b5ee-cc2e-4363-aa61-2164c3fc2f1b  brazilsouth
aks-grm-nprd              rg-grm-nprd                                    d7212420-96e0-4d09-8072-5282fcc6541e  brazilsouth
aks-grm-prd               rg-grm-prd                                     8f908ed2-c5ff-4a9e-a4ee-7f53d4b113a3  brazilsouth
aks-hab-des               rg-hab-des                                     71c34861-6522-4717-9638-fb82b175936e  brazilsouth
aks-hab-prd               rg-hab-prd                                     44f2d10d-859d-402f-b6b9-778473370399  brazilsouth
aks-hackaton-lobo-guara   rg-ais-eastus2-agenticrag-lobo                 bb73b9d7-229d-4d44-aad7-19ed8f1eba2b  eastus
aks-hackaton-sandbox      rg-hackaton-sandbox                            bb73b9d7-229d-4d44-aad7-19ed8f1eba2b  brazilsouth
aks-hms-prd               rg-hms-prd                                     eaef3456-9254-46b1-9a6b-d776eec21f51  brazilsouth
aks-ic-dep                rg-ic-dep                                      830e2ced-82dd-499c-8160-7228f6d6af1e  brazilsouth
aks-logdig-nprd           rg-logdig-nprd                                 5a3dfbcf-e288-47b7-87eb-41d8fab636a8  brazilsouth
aks-logdig-prd            rg-logdig-prd                                  75083c96-7b0d-4983-af28-f0e9bc4eb67d  brazilsouth
aks-mcmv-nprd             rg-mcmv-nprd                                   cb9ceee5-c765-47c8-8f66-58d41d3c6c69  brazilsouth
aks-mcmv-prd              rg-mcmv-prd                                    312392cc-86d7-4544-a091-1b1d1f655613  brazilsouth
aks-mobilidade-dev001     rg-mobilidade-dev                              15864989-4f51-4a5c-94bb-4c41ec4a7df3  brazilsouth
aks-mobilidade-dev002     rg-mobilidade-dev                              15864989-4f51-4a5c-94bb-4c41ec4a7df3  brazilsouth
aks-monit-prd             rg-aks-monit-prd                               760edcff-be98-47f4-85b8-a0403da18c3d  brazilsouth
aks-ob-dev                rg-aks-ob-dev                                  0d382aaf-71be-46e2-b2f0-2b110637bfed  brazilsouth
aks-ob-prd1               rg-aks-ob-prd                                  d3b59231-fb7a-4c67-abba-26d95b6954c5  brazilsouth
aks-ob-sandbox1           rg-ob-aks-sandbox                              41c77383-5739-49bc-8f33-edd613bd1f4f  brazilsouth
aks-observabilidade-des   rg_observabilidade                             323f3ed7-7b41-42f2-b116-0a8b58d3e597  brazilsouth
aks-opf-des               rg-opf-des                                     7e75b440-44bf-4181-b28d-1d480aa181a5  brazilsouth
aks-opf-prd               rg-opf-prd                                     abccd668-28a5-4f71-b18c-a4f8ffc15e34  brazilsouth
aks-opf-sandbox           rg-opf-sandbox                                 89dee97f-ebae-46bd-9466-b9167360744a  brazilsouth
aks-outbound-nprd         rg-outbound-nprd                               1d626c06-f988-4e0a-9ee7-249ddf3db85e  brazilsouth
aks-pde-nprd              rg-pde-nprd                                    9e6759fa-184c-4011-9a24-df1297a3fcad  brazilsouth
aks-pde-prd               rg-pde-prd                                     2544f4d9-754f-432c-87d7-9c416ae60107  brazilsouth
aks-pessoas-des           rg-pessoas-des                                 ac65233b-0d38-4c70-9f77-513d0b402294  brazilsouth
aks-pessoas-prd           rg-pessoas-prd                                 c9b0aeb3-e65d-4cea-ab9c-471ce8a35246  brazilsouth
aks-pgc-nprd              rg-pgc-nprd                                    ff1c33f3-7ae6-42ec-9ffb-860441049ad2  brazilsouth
aks-pla-nprd              rg-pla-nprd                                    c1cc33e3-506b-4e6b-bba9-d51fe3a3d799  brazilsouth
aks-pla-prd               rg-pla-prd                                     8412b25b-e895-4523-884b-ae0f798504dc  brazilsouth
aks-plataut-prd           rg-plataut-prd                                 7dbbb221-d545-4162-9a16-6c4cb75ed4d9  brazilsouth
aks-plx-nprd              rg-plx-nprd                                    1aed8ab6-41aa-40c5-a53b-92227ae1f525  brazilsouth
aks-plx-prd               rg-plx-prd                                     3f7c818b-d2d2-4b5a-85a4-b09f30bbf56b  brazilsouth
aks-primeiro-des          teste-aks                                      91f32e2f-07a5-4826-aaa5-acd625197667  brazilsouth
aks-push-nprd             rg-push-nprd                                   5a3a716e-39e9-4a23-92e4-0165957da136  brazilsouth
aks-pwa-nprd              rg-pwa-nprd                                    2722e6e2-4f1f-4f4e-b45b-ccbb35ccebcf  brazilsouth
aks-rungitdep-prd         rg-rungitdep-prd                               7dbbb221-d545-4162-9a16-6c4cb75ed4d9  brazilsouth
aks-runnergit-des         rg-runnergit-des                               7dbbb221-d545-4162-9a16-6c4cb75ed4d9  brazilsouth
aks-runners-superapp-dev  rg-mobilidade-dev                              15864989-4f51-4a5c-94bb-4c41ec4a7df3  brazilsouth
aks-runners-superapp-prd  rg-superapp-prd                                8aff0aee-0577-42d9-8ffa-646fc42fd472  brazilsouth
aks-sdr-nprd              rg-sdr-nprd                                    88bcf934-8eb9-4fdc-85a2-3fe90acaf5aa  brazilsouth
aks-sdr-prd               rg-sdr-prd                                     2735914a-3e03-4d5f-9b3f-b901c581bc14  brazilsouth
aks-segundo-des           teste-aks                                      91f32e2f-07a5-4826-aaa5-acd625197667  brazilsouth
aks-siacx-des             rg-siacx-des                                   d88b76db-e0e2-4182-b7aa-e32e2f6736be  brazilsouth
aks-siacx-prd             rg-siacx-prd                                   ee49f14a-6e84-4da5-acdc-84b31a3f2505  brazilsouth
aks-siacx-tqs             rg-siacx-tqs                                   d88b76db-e0e2-4182-b7aa-e32e2f6736be  brazilsouth
aks-sibko-prd             rg-sibko-prd                                   87d5a657-1884-44fe-a5fb-cf59596b652b  brazilsouth
aks-sicrm-des             rg-sicrm-des                                   daa74d95-b1e0-4107-a10b-7fc657081034  brazilsouth
aks-sicrm-prd             rg-sicrm-prd                                   ecb73b3e-895f-456f-83bf-dd6f447b63e9  brazilsouth
aks-sictm-des             rg-sictm-des                                   8350225b-a981-435f-a85c-422b3a3c869c  brazilsouth
aks-sictm-prd             rg-sictm-prd                                   1b2181ad-0261-4f70-bd98-c06eb71e0b46  brazilsouth
aks-sicvo-des             rg-sicvo-des                                   d7de0198-3f52-4a28-b63f-a96493bd51ef  brazilsouth
aks-sieds-des             rg-sieds-des                                   dd669b46-a967-4a48-badf-b3a1dc6cbd3a  brazilsouth
aks-sieds-hmp             rg-sieds-hmp                                   71022a18-fdb2-4d22-864f-9def30b70301  brazilsouth
aks-sigam-plt             rg-sigam-plt                                   fbf9ec42-a646-4ec5-8878-d1207e9ed057  brazilsouth
aks-sigam-tqs             rg-gam-tqs                                     15864989-4f51-4a5c-94bb-4c41ec4a7df3  brazilsouth
aks-sigcn-prd             rg-sigcn-prd                                   e6fea54c-2e1a-4639-b6f5-e602b3c4ebe9  brazilsouth
aks-sigit-prd             rg-sigit-prd                                   7dbbb221-d545-4162-9a16-6c4cb75ed4d9  brazilsouth
aks-siiah-des             rg-siiah-des                                   92734ede-beb4-4a97-8a27-36ca6694f1f4  brazilsouth
aks-siiah-prd             rg-siiah-prd                                   40070228-0559-4cb6-a9b5-9d16e43d85c3  brazilsouth
aks-siinp-des             rg-siinp-des                                   d8acd06e-5a83-423b-914d-3b63badc243a  brazilsouth
aks-siipc-des             rg-siipc-des                                   ec499265-5a90-4500-b7c5-02942ffc31c1  brazilsouth
aks-siipc-hmp             rg-siipc-hmp                                   ccb29233-bd63-45ab-9cb5-169da626fe4c  brazilsouth
aks-siipc-prd             rg-siipc-prd                                   0cf19b4c-973a-414f-8415-b89de8059960  brazilsouth
aks-silce-des             rg-silce-des                                   6f4fbd3a-59af-4d73-85dc-a8b37f48d892  brazilsouth
aks-silce-hmp             rg-silce-hmp                                   099a833d-b138-4303-85fe-d5f5b6148cc3  brazilsouth
aks-silce-prd             rg-silce-prd                                   38abd82d-e3d1-4c64-8713-cc520e53cc29  brazilsouth
aks-silce-tqs             rg-silce-tqs                                   4a3d50af-f771-42af-973e-e4824b82af98  brazilsouth
aks-sinbm-dr              rg-sinbm-dr                                    5e5c63e8-a5b8-4c5f-8d1b-2186bb5689e9  brazilsoutheast
aks-sinbm-plt             rg-sinbm-plt                                   fbf9ec42-a646-4ec5-8878-d1207e9ed057  brazilsouth
aks-sinbm-prd             rg-sinbm-prd                                   fbf9ec42-a646-4ec5-8878-d1207e9ed057  brazilsouth
aks-sincr-nprd            rg-sincr-nprd                                  9b13a2f3-1e49-4e3e-b750-a6c8e3bc6998  brazilsouth
aks-sincr-prd             rg-sincr-prd                                   bed7ee96-9a9b-4d35-8f42-fa4c68aa8d79  brazilsouth
aks-sinov-des             rg-sinov-des                                   e2aab6e1-5589-451b-a4e6-e77eb6828a62  brazilsouth
aks-sipdd-des             rg-sipdd-des                                   ac793a00-3e83-4465-b8b0-0fb44a91b916  brazilsouth
aks-sipdd-prd             rg-sipdd-prd                                   fa2ab795-69fa-4b58-93d6-52a9a2813a89  brazilsouth
aks-spp-nprd              rg-spp-nprd                                    c5460997-c20e-4e55-9baf-c3d46df7a41d  brazilsouth
aks-suart05               rg-suart05-environment                         c4cbb4dc-8acb-46e0-b4d8-15044bf8ce13  brazilsouth
aks-superapp-des-001      rg-superapp-des                                15864989-4f51-4a5c-94bb-4c41ec4a7df3  brazilsouth
aks-superapp-prd-001      rg-superapp-prd                                8aff0aee-0577-42d9-8ffa-646fc42fd472  brazilsouth
aks-sustentabilidade      rg-goledger-des                                c4cbb4dc-8acb-46e0-b4d8-15044bf8ce13  brazilsouth
aks-tfeazr-nprd-01        rg-tfeazr-nprd                                 477a3aab-f7d6-428e-98ce-e76fd77f0561  brazilsouth
aks-tstq-nprd             rg-tstq-nprd                                   42b906f3-32eb-4e7f-b6d2-915e36a9236a  brazilsouth
aks-vimar-dep             rg-vimar-dep                                   c02b6020-6a43-435a-abfd-0c277d99f308  brazilsouth
aks-vipes-dep             rg-vipes-dep                                   7ba004b2-d182-4c17-be92-d5a29f6505bd  brazilsouth
aks-visol-dep             rg-visol-dep                                   4f0f6fca-a3f6-4f8b-85c2-f184631b12b0  brazilsouth
aks-vitec-dep             rg-vitec-dep                                   edabc3c8-4b5a-4521-ad67-beecec9d0cdb  brazilsouth
aks-vivar-dep             rg-vivar-dep                                   dd6a9749-bb1d-4ad7-9037-71d928d7183d  brazilsouth
hub                       fl_rg-aks-manager-des_kfm-coe-des_brazilsouth  d636ee99-712e-41a6-ba43-e85b5875e98f  brazilsouth
myAKSCluster              myresourcegroup                                dce01c30-7a15-44d4-a04c-453984e90e87  eastus
jesse [ ~ ]$ ^C
jesse [ ~ ]$ az account list --query "[].{nome:name, id:id, ativa:isDefault}" -o table
A few accounts are skipped as they don't have 'Enabled' state. Use '--all' to display them.
Nome                                                            Ativa
--------------------------------------------------------------  -------
VICOR                                                           True
VILOS                                                           False
VIMAR                                                           False
VPs - Central - Departamental                                   False
VIPES                                                           False
VIVAR                                                           False
VITEC                                                           False
Assinatura do Visual Studio Enterprise                          False
Assinatura do Visual Studio Enterprise                          False
DEADI                                                           False
Login 2 - DES                                                   False
OPEN IA CAIXA                                                   False
Minha Casa Minha Vida - NPRD                                    False
Comunidade Contratações e Logística - NPRD                      False
Assinatura do Visual Studio Professional                        False
CoE - Inteligência Artificial - DES                             False
CoE - Nuvem e DevSecOps - DES                                   False
Serviços Compartilhados - DES                                   False
Open Finance - SandBox                                          False
Iniciadora de Pagamentos Caixa - Sandbox                        False
Plataforma de Credito Governo - NPRD                            False
Azure subscription 1                                            False
Iniciadora de Pagamentos Caixa - DES                            False
Mobilidade - SuperApp - NPRD                                    False
Cesti35 - IaC Development                                       False
PUSH PIX DESENVOLVIMENTO                                        False
Assinatura do Azure 1                                           False
Mobilidade - Sociais e Beneficios - DES                         False
BOX - Gestão Arquivística - DES                                 False
BOX - Soluções Digitais e Remotas - NPRD                        False
Comunidade Estruturante - NPRD                                  False
Operacoes Digitais - NPRD                                       False
Comunidade Canais Fisicos - NPRD                                False
Azure subscription 1                                            False
Plataforma Adimplência - NPRD                                   False
Thiago Balieiro                                                 False
Habitacao – DES                                                 False
Limites Transações - DES                                        False
Big Data e Analytics - DES                                      False
Remessa e Recuperação de Documentos - Desenvolvimento           False
Projeto Portal IDP - DES                                        False
Visual Studio Enterprise                                        False
BOX - Dados CRM e Marketing Digital - DES                       False
Lab Treinamento - Escola de TI                                  False
Assinatura do Azure 1                                           False
Azure subscription 1                                            False
Painel de Gestão - PRESI - NPRD                                 False
Comunidade Risco e Compliance - NPRD                            False
Ambiente Teste e Qualidade - NPRD                               False
Azure subscription 1                                            False
Subscrição do Visual Studio Professional                        False
5142 - Open Banking - DES                                       False
Plataforma de Credito – DES                                     False
CoE - Inovação - DES                                            False
CEDESBR - SIBOT                                                 False
Pago pelo Uso                                                   False
Piloto Azure Virtual Desktop                                    False
DPVAT DESENVOLVIMENTO                                           False
Microsoft Azure Enterprise                                      False
PoC IA GEN – Avaliação de código fonte                          False
XID - SIIPC - DES                                               False
Loterias - Silce - HMP                                          False
Experimentação Esteira MLOps                                    False
Comunidade Cobrança e Operações Bancárias - NPRD                False
Assinatura do Azure 1                                           False
Assinatura Ricardo                                              False
BOX - Esteira Digital Segurança - DES                           False
Assinatura 1                                                    False
Login Caixa - DES                                               False
Desenvolve AI - NPRD                                            False
Internalizacao Gravacoes - DES                                  False
Prevenção a Lavagem de Dinheiro - PLD                           False
Arquitetura de Referencia de TI                                 False
POC - IA - Interpretacao de normativos CAIXA                    False
Azure subscription 1                                            False
Assinatura 1                                                    False
Push Caixa - SIHMS - NPRD                                       False
Assinatura 1                                                    False
Gestão de Risco de Mercado, Liquidez e ALM - NPRD               False
Comunidade Crédito Comercial e Agronegócio - NPRD               False
BOX - Moradia - DES                                             False
Azure subscription 1                                            False
Copilot Studio - NPRD                                           False
SISET - DES                                                     False
ESTATICO DESENVOLVIMENTO                                        False
CoE -  Automação Low code - DES                                 False
Portal do Desenvolvedor Externo - NPRD                          False
Assinatura do Visual Studio Professional                        False
Mobilidade - Arrecadação e Investimentos - DES                  False
BOX - Relacionamento Digital - DES                              False
Projeto de IA do FCVS - Agente Operador - DES                   False
Assinatura do Azure 1                                           False
Azure subscription 1                                            False
FusionX - Sandbox                                               False
Mobilidade - Pessoas - DES                                      False
Azure subscription 1                                            False
Pessoal                                                         False
BOX - Esteira Digital Operações - DES                           False
Teste Disaster Recovery                                         False
Mobilidade SIGAM - NPRD                                         False
Novas Capacidades e Ativos Digitais                             False
Gestão de Documentos e Outsourcing - DES                        False
XID - SIIPC - HMP                                               False
Open Finance - DES                                              False
BOX - Esteira Digital Segurança - HMP                           False
BOX - Crédito Comercial - NPRD                                  False
Azure subscription 1                                            False
BOX - Contas e Investimentos - NPRD                             False
Assinatura do Azure 1                                           False
Chatbot Ia - Consignado Trabalhador - DES                       False
Assinatura do Azure 1                                           False
Azure subscription 1                                            False
Log Digital - DESENVOLVIMENTO                                   False
Chatbot Habitação SIACI - DES                                   False
Loterias - Silce - DES                                          False
Enterprise Dev/Test                                             False
POC - Interpretacao de normativos CAIXA                         False
CAIXA Mais Brasil - Desenvolvimento                             False
SICCR - Formulário Garantia - DES                               False
Mobilidade - CAIXA TEM - DES                                    False
Loterias - SIPLX - NPRD                                         False
Painel WhatsApp - NPRD                                          False
CAIXA CRM - DESENVOLVIMENTO                                     False
Enterprise Dev/Test                                             False
Loterias - Silce - TQS                                          False
Hackathon - 2026                                                False
Assinatura do Azure 1                                           False
Assinatura do Azure 1                                           False
InfraEstrutura Centralizada - NPRD                              False
Azure subscription 1                                            False
Plataforma de Credito Atacado - NPRD                            False
Login Servicos - DES                                            False
Managed Cassandra - Desenvolvimento                             False
Azure subscription 1                                            False
CoE - Inteligência Artificial - POC Plataforma de IA            False
Assinatura Pessoal                                              False
Lab - Outbound                                                  False
Comunidade Gestão de Acesso e Antifraude - NPRD                 False
CFTV - Gravacoes PRD                                            False
Plataforma de Credito - PRD                                     False
Copilot Studio - PRD                                            False
BOX - Contas e Investimentos - PRD                              False
Login 2 - PRD                                                   False
SUDIG  - AppCenter                                              False
DELOP Chatbot                                                   False
CAIXA CRM - PRODUCAO                                            False
Mobilidade SIGAM - PRD                                          False
CoE - Inteligência Artificial - PRD                             False
BOX - Dados, CRM e Marketing Digital - PRD                      False
Azure ARC                                                       False
Portal do Desenvolvedor Externo - PRD                           False
BOX - Soluções Digitais e Remotas - PRD                         False
BOX - Gestão Arquivística - PRD                                 False
Gestão de Risco de Mercado, Liquidez e ALM - PRD                False
DPVAT PRODUCAO                                                  False
HUB - SEC - DR                                                  False
Big Data e Analytics - PRD                                      False
5552 - GEREM Redes Sociais                                      False
SISET - PRD                                                     False
Minha Casa Minha Vida - PRD                                     False
Cesti36 - Projetos - PRD                                        False
Soluções de Produção – PRD                                      False
Chatbot Ia - Consignado Trabalhador - PRD                       False
Mobilidade - SuperApp - PRD                                     False
Log Digital                                                     False
Limites Transações - PRD                                        False
ESTATICO PRODUCAO                                               False
HUB - SEC                                                       False
Desktop Virtual CAIXA                                           False
Open Finance - PRD                                              False
Login Servicos - PRD                                            False
CAIXA Mais Brasil - Producao                                    False
BOX - Esteira Digital Segurança - PRD                           False
Habitacao – Acompanhamento de Obras - PRD                       False
Remessa e Recuperação de Documentos - Produção                  False
Serviços Compartilhados - PRD                                   False
Operacoes Digitais - PRD                                        False
Desenvolve AI - PRD                                             False
SEC - NET                                                       False
Login Caixa - PRD                                               False
Backup Dirigentes                                               False
Departamental - VIHAB                                           False
Mobilidade - DR                                                 False
Painel de Gestão - PRESI - PRD                                  False
Mobilidade - Pessoas - PRD                                      False
CoE - Nuvem e DevSecOps - PRD                                   False
BOX - Relacionamento Digital - PRD                              False
FCVS - Fracionamento Analise e Apuração de Saldo dos Processos  False
Chatbot Habitação SIACI - PRD                                   False
Comunidade Estruturante - PRD                                   False
CoE - Automação Low code - PRD                                  False
TFS_DEVOPS_CAIXA                                                False
Ambiente Departamental                                          False
SCCM - Cloud Management Gateway                                 False
Log Digital Troubleshoot - PRODUCAO                             False
CECMI_CIBERSEGURANCA                                            False
PUSH PIX PRODUCAO                                               False
Informe CAIXA                                                   False
LAB NUVEM CAIXA                                                 False
Loterias - Silce - PRD                                          False
CoE - Nuvem e DevSecOps - Treinamento                           False
Loterias - SIPLX - PRD                                          False
Mobilidade - CAIXA TEM - PRD                                    False
BOX - Moradia - PRD                                             False
Cowork Copilot                                                  False
SICCR - Formulário Garantia - PRD                               False
XID - SIIPC - PRD                                               False
Push Caixa - SIHMS - PRD                                        False
Plataforma Adimplência - PRD                                    False
Internalizacao Gravacoes - PRD                                  False
Gestão de Documentos e Outsourcing - PRD                        False
BOX - Crédito Comercial - PRD                                   False
5142 - Open Banking - DR                                        False
5142 - Open Banking - PRD                                       False
5142 - Open Banking - Sandbox                                   False
BOX - Esteira Digital Operações - PRD                           False
SUB RESERVA 003 - NPRD                                          False
SUB RESERVA 002 - NPRD                                          False
SUB RESERVA PRD                                                 False
