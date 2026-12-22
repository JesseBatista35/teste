Skip to main content
Azure DevOps
projetos
/
Caixa
/
Pipelines
/
Releases
/
SIFES-internet
/
SIFES-1627
Search


Caixa

Overview

Boards

Repos

Pipelines
Pipelines
Environments
Releases
Library
Task groups
Deployment groups
Portal Infra

Test Plans

Artifacts
Project settings
SIFES-internet

SIFES-1627


EC DES

Failed


Pipeline

Tasks

Variables

Logs

Tests
Agent job
Started: 18/12/2026, 18:20:56
Pool:
Release-Linux
·
Agent: cadsvaprlx068.intra.caixa.gov.br

26m 20s

Initialize job
·
succeeded
<1s

Pre-job: Download secure file
·
succeeded
<1s

Pre-job: Download secure file
·
succeeded
<1s

Pre-job: Download secure file
·
succeeded
<1s

Pre-job: Download secure file
·
succeeded
<1s

Pre-job: Download secure file
·
succeeded
<1s

Download Artifacts
·
succeeded
1 warning
1s

Exportando as variáveis do arquivo Trust Store
·
succeeded
<1s

Recupera VEC
·
succeeded
1s

VEC - Aferição
·
succeeded
1 warning
<1s

Exportar variáveis NFS
·
succeeded
<1s

Exportar variáveis Infrafácil
·
succeeded
<1s

Alocando o IP (AlocaIP e Infradevops)
·
succeeded
14s

Exporta as variáveis para o Terraform
·
succeeded
<1s

Replace tokens in **/*.tfvars.json **/*.tf
·
succeeded
<1s

Remove caracteres
·
succeeded

<1s

Install Terraform 1.3.5
·
succeeded
<1s

Terraform init
·
succeeded
8s

Terraform validate
·
succeeded
1s

Terraform workspace
·
succeeded
2s

Terraform destroy
·
succeeded
3s

Terraform apply
·
canceled

25m 42s
The operation was canceled.

Definir size como executado
·
skipped


Cadastrar Servidor no Satellite
·
skipped


Valida Variáveis Obrigatórias
·
skipped


Recuperando URL Pacote Nexus
·
skipped


Recupera Pacote
·
skipped


Recuperando nome do repositório
·
skipped


Convertendo Minúsculo e Definindo nome do Projeto/Repositório
·
skipped


Corrigindo Codificação Arquivos dos2unix
·
skipped


Alterando Valores placeholders nos arquivos de config
·
skipped


Valida XML JBOSS
·
skipped


Git clone https://devops.caixa/projetos/Infraestrutura/_git/esteira-logs
·
skipped


Cria Streams Graylog
·
skipped


Configurando o Apache
·
skipped


Deploy Secure Files [JBOSS]
·
skipped


Deploy Config no JBOSS
·
skipped


Deploy Pacote no JBOSS
·
skipped


Check Deployments [JBOSS]
·
skipped


Install CrowdStrike
·
skipped


Atualizando versão no PortalIF
·
skipped


Resumo da release
·
skipped


Finalize Job
·
succeeded
<1s


2026-12-18T21:21:34.4715492Z ##[section]Starting: Terraform apply
2026-12-18T21:21:34.4720055Z ==============================================================================
2026-12-18T21:21:34.4720228Z Task         : Bash
2026-12-18T21:21:34.4720340Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-18T21:21:34.4720469Z Version      : 3.227.0
2026-12-18T21:21:34.4720588Z Author       : Microsoft Corporation
2026-12-18T21:21:34.4720696Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-18T21:21:34.4720861Z ==============================================================================
2026-12-18T21:21:34.6182281Z Generating script.
2026-12-18T21:21:34.6200877Z ========================== Starting Command Output ===========================
2026-12-18T21:21:34.6217926Z [command]/bin/bash /opt/ads-agent/_work/_temp/f1ad8d9c-d206-4420-b769-28f1e4115d77.sh
2026-12-18T21:21:36.3744692Z data.vsphere_folder.folder: Reading...
2026-12-18T21:21:36.3745192Z data.vsphere_tag_category.addr: Reading...
2026-12-18T21:21:36.3745920Z data.vsphere_datacenter.dc: Reading...
2026-12-18T21:21:36.3839134Z data.vsphere_folder.folder: Read complete after 0s [id=group-v22]
2026-12-18T21:21:36.8949065Z data.vsphere_datacenter.dc: Read complete after 1s [id=datacenter-21]
2026-12-18T21:21:36.9302030Z data.vsphere_tag_category.addr: Read complete after 1s [id=urn:vmomi:InventoryServiceCategory:40fbf91f-3227-40d6-9785-a481d122536e:GLOBAL]
2026-12-18T21:21:36.9319436Z data.external.consulta_tag: Reading...
2026-12-18T21:21:37.1604735Z data.vsphere_network.network_bck_1: Reading...
2026-12-18T21:21:37.1621437Z data.vsphere_network.network: Reading...
2026-12-18T21:21:37.1693183Z data.vsphere_resource_pool.pool: Reading...
2026-12-18T21:21:37.1703807Z data.vsphere_compute_cluster.cluster: Reading...
2026-12-18T21:21:37.1713704Z data.vsphere_network.network_bck: Reading...
2026-12-18T21:21:37.1748901Z data.vsphere_virtual_machine.template: Reading...
2026-12-18T21:21:37.1752318Z data.vsphere_datastore.datastore: Reading...
2026-12-18T21:21:37.1867267Z data.vsphere_network.network_bck_1: Read complete after 0s [id=dvportgroup-1065714]
2026-12-18T21:21:37.1923256Z data.vsphere_network.network: Read complete after 0s [id=dvportgroup-68733]
2026-12-18T21:21:37.2040923Z data.vsphere_resource_pool.pool: Read complete after 0s [id=resgroup-1062077]
2026-12-18T21:21:37.2043561Z data.vsphere_network.network_bck: Read complete after 0s [id=dvportgroup-72342]
2026-12-18T21:21:37.2224504Z data.vsphere_compute_cluster.cluster: Read complete after 0s [id=domain-c710514]
2026-12-18T21:21:37.2397362Z data.vsphere_datastore.datastore: Read complete after 0s [id=datastore-829894]
2026-12-18T21:21:39.0310838Z data.vsphere_virtual_machine.template: Read complete after 2s [id=42029995-e0c4-3745-32bc-2bbaea32615f]
2026-12-18T21:21:43.3632657Z data.external.consulta_tag: Read complete after 6s [id=-]
2026-12-18T21:21:43.7385727Z 
2026-12-18T21:21:43.7386398Z Terraform used the selected providers to generate the following execution
2026-12-18T21:21:43.7386637Z plan. Resource actions are indicated with the following symbols:
2026-12-18T21:21:43.7386843Z   + create
2026-12-18T21:21:43.7386912Z 
2026-12-18T21:21:43.7387072Z Terraform will perform the following actions:
2026-12-18T21:21:43.7387153Z 
2026-12-18T21:21:43.7563458Z   # vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] will be created
2026-12-18T21:21:43.7563769Z   + resource "vsphere_virtual_machine" "vm" {
2026-12-18T21:21:43.7564335Z       + annotation                              = "Provisionado via automação : Terraform/Packer - Esteiras Ageis - SIFES-INTERNET-DES - Template: eap71-jdk8-apache24-rhel79-v019 - caddeapllx981.agil.nprd.caixa.gov.br"
2026-12-18T21:21:43.7564609Z       + boot_retry_delay                        = 10000
2026-12-18T21:21:43.7564811Z       + change_version                          = (known after apply)
2026-12-18T21:21:43.7565010Z       + cpu_limit                               = -1
2026-12-18T21:21:43.7565182Z       + cpu_share_count                         = (known after apply)
2026-12-18T21:21:43.7566013Z       + cpu_share_level                         = "normal"
2026-12-18T21:21:43.7566268Z       + datastore_id                            = "datastore-829894"
2026-12-18T21:21:43.7566457Z       + default_ip_address                      = (known after apply)
2026-12-18T21:21:43.7566649Z       + ept_rvi_mode                            = (known after apply)
2026-12-18T21:21:43.7566820Z       + extra_config                            = {
2026-12-18T21:21:43.7567021Z           + "default_ip"                 = "10.116.194.209"
2026-12-18T21:21:43.7567202Z           + "default_password"           = (sensitive value)
2026-12-18T21:21:43.7567405Z           + "default_satellite_password" = (sensitive value)
2026-12-18T21:21:43.7567603Z           + "default_satellite_url"      = (sensitive value)
2026-12-18T21:21:43.7567863Z           + "default_satellite_user"     = "***"
2026-12-18T21:21:43.7568049Z           + "default_user"               = (sensitive value)
2026-12-18T21:21:43.7568198Z         }
2026-12-18T21:21:43.7568364Z       + extra_config_reboot_required            = true
2026-12-18T21:21:43.7568528Z       + firmware                                = "bios"
2026-12-18T21:21:43.7568692Z       + force_power_off                         = true
2026-12-18T21:21:43.7568858Z       + guest_id                                = "rhel7_64Guest"
2026-12-18T21:21:43.7569047Z       + guest_ip_addresses                      = (known after apply)
2026-12-18T21:21:43.7569231Z       + hardware_version                        = (known after apply)
2026-12-18T21:21:43.7569419Z       + host_system_id                          = (known after apply)
2026-12-18T21:21:43.7569595Z       + hv_mode                                 = (known after apply)
2026-12-18T21:21:43.7569883Z       + id                                      = (known after apply)
2026-12-18T21:21:43.7570041Z       + ide_controller_count                    = 2
2026-12-18T21:21:43.7570208Z       + imported                                = (known after apply)
2026-12-18T21:21:43.7570384Z       + latency_sensitivity                     = "normal"
2026-12-18T21:21:43.7570558Z       + memory                                  = 4096
2026-12-18T21:21:43.7570712Z       + memory_limit                            = -1
2026-12-18T21:21:43.7570891Z       + memory_share_count                      = (known after apply)
2026-12-18T21:21:43.7571068Z       + memory_share_level                      = "normal"
2026-12-18T21:21:43.7571243Z       + migrate_wait_timeout                    = 30
2026-12-18T21:21:43.7571416Z       + moid                                    = (known after apply)
2026-12-18T21:21:43.7571577Z       + name                                    = "CADDEAPLLX981"
2026-12-18T21:21:43.7571748Z       + num_cores_per_socket                    = 1
2026-12-18T21:21:43.7572062Z       + num_cpus                                = 2
2026-12-18T21:21:43.7572238Z       + nvme_controller_count                   = 0
2026-12-18T21:21:43.7572407Z       + power_state                             = (known after apply)
2026-12-18T21:21:43.7572583Z       + poweron_timeout                         = 300
2026-12-18T21:21:43.7572747Z       + reboot_required                         = (known after apply)
2026-12-18T21:21:43.7572997Z       + resource_pool_id                        = "resgroup-1062077"
2026-12-18T21:21:43.7573179Z       + run_tools_scripts_after_power_on        = true
2026-12-18T21:21:43.7573372Z       + run_tools_scripts_after_resume          = true
2026-12-18T21:21:43.7573552Z       + run_tools_scripts_before_guest_shutdown = true
2026-12-18T21:21:43.7573748Z       + run_tools_scripts_before_guest_standby  = true
2026-12-18T21:21:43.7573934Z       + sata_controller_count                   = 0
2026-12-18T21:21:43.7574183Z       + scsi_bus_sharing                        = "noSharing"
2026-12-18T21:21:43.7574426Z       + scsi_controller_count                   = 1
2026-12-18T21:21:43.7574687Z       + scsi_type                               = "pvscsi"
2026-12-18T21:21:43.7575050Z       + shutdown_wait_timeout                   = 3
2026-12-18T21:21:43.7575218Z       + storage_policy_id                       = (known after apply)
2026-12-18T21:21:43.7575401Z       + swap_placement_policy                   = "inherit"
2026-12-18T21:21:43.7575574Z       + sync_time_with_host                     = true
2026-12-18T21:21:43.7575749Z       + tools_upgrade_policy                    = "manual"
2026-12-18T21:21:43.7575917Z       + uuid                                    = (known after apply)
2026-12-18T21:21:43.7576096Z       + vapp_transport                          = (known after apply)
2026-12-18T21:21:43.7576278Z       + vmware_tools_status                     = (known after apply)
2026-12-18T21:21:43.7576461Z       + vmx_path                                = (known after apply)
2026-12-18T21:21:43.7576625Z       + wait_for_guest_ip_timeout               = 0
2026-12-18T21:21:43.7576801Z       + wait_for_guest_net_routable             = true
2026-12-18T21:21:43.7576974Z       + wait_for_guest_net_timeout              = 5
2026-12-18T21:21:43.7577048Z 
2026-12-18T21:21:43.7577188Z       + clone {
2026-12-18T21:21:43.7577431Z           + template_uuid = "42029995-e0c4-3745-32bc-2bbaea32615f"
2026-12-18T21:21:43.7577606Z           + timeout       = 30
2026-12-18T21:21:43.7577666Z 
2026-12-18T21:21:43.7577806Z           + customize {
2026-12-18T21:21:43.7577981Z               + dns_***_list = [
2026-12-18T21:21:43.7578143Z                   + "10.116.193.77",
2026-12-18T21:21:43.7578292Z                   + "10.116.193.78",
2026-12-18T21:21:43.7578435Z                 ]
2026-12-18T21:21:43.7578588Z               + ipv4_gateway    = "10.116.192.1"
2026-12-18T21:21:43.7578748Z               + timeout         = 10
2026-12-18T21:21:43.7578887Z 
2026-12-18T21:21:43.7579035Z               + linux_options {
2026-12-18T21:21:43.7579197Z                   + domain       = "agil.nprd.caixa.gov.br"
2026-12-18T21:21:43.7579375Z                   + host_name    = "caddeapllx981"
2026-12-18T21:21:43.7579537Z                   + hw_clock_utc = true
2026-12-18T21:21:43.7579683Z                 }
2026-12-18T21:21:43.7579737Z 
2026-12-18T21:21:43.7579883Z               + network_interface {
2026-12-18T21:21:43.7580040Z                   + ipv4_address = "10.116.194.209"
2026-12-18T21:21:43.7580206Z                   + ipv4_netmask = 19
2026-12-18T21:21:43.7580343Z                 }
2026-12-18T21:21:43.7580491Z               + network_interface {
2026-12-18T21:21:43.7580648Z                   + ipv4_address = "192.168.237.37"
2026-12-18T21:21:43.7580817Z                   + ipv4_netmask = 19
2026-12-18T21:21:43.7580957Z                 }
2026-12-18T21:21:43.7581097Z             }
2026-12-18T21:21:43.7581225Z         }
2026-12-18T21:21:43.7581289Z 
2026-12-18T21:21:43.7581418Z       + disk {
2026-12-18T21:21:43.7581569Z           + attach            = false
2026-12-18T21:21:43.7581721Z           + controller_type   = "scsi"
2026-12-18T21:21:43.7582042Z           + datastore_id      = "datastore-829894"
2026-12-18T21:21:43.7582228Z           + device_address    = (known after apply)
2026-12-18T21:21:43.7582405Z           + disk_mode         = "persistent"
2026-12-18T21:21:43.7582569Z           + disk_sharing      = "sharingNone"
2026-12-18T21:21:43.7582737Z           + eagerly_scrub     = false
2026-12-18T21:21:43.7582886Z           + io_limit          = -1
2026-12-18T21:21:43.7583049Z           + io_reservation    = 0
2026-12-18T21:21:43.7583200Z           + io_share_count    = 0
2026-12-18T21:21:43.7583375Z           + io_share_level    = "normal"
2026-12-18T21:21:43.7583531Z           + keep_on_remove    = false
2026-12-18T21:21:43.7583687Z           + key               = 0
2026-12-18T21:21:43.7583830Z           + label             = "disk0"
2026-12-18T21:21:43.7584000Z           + path              = (known after apply)
2026-12-18T21:21:43.7584163Z           + size              = 32
2026-12-18T21:21:43.7584323Z           + storage_policy_id = (known after apply)
2026-12-18T21:21:43.7584566Z           + thin_provisioned  = true
2026-12-18T21:21:43.7584713Z           + unit_number       = 0
2026-12-18T21:21:43.7584867Z           + uuid              = (known after apply)
2026-12-18T21:21:43.7585015Z           + write_through     = false
2026-12-18T21:21:43.7585157Z         }
2026-12-18T21:21:43.7585290Z       + disk {
2026-12-18T21:21:43.7585443Z           + attach            = false
2026-12-18T21:21:43.7585594Z           + controller_type   = "scsi"
2026-12-18T21:21:43.7585845Z           + datastore_id      = "datastore-829894"
2026-12-18T21:21:43.7586018Z           + device_address    = (known after apply)
2026-12-18T21:21:43.7586197Z           + disk_mode         = "persistent"
2026-12-18T21:21:43.7586367Z           + disk_sharing      = "sharingNone"
2026-12-18T21:21:43.7586540Z           + eagerly_scrub     = false
2026-12-18T21:21:43.7586690Z           + io_limit          = -1
2026-12-18T21:21:43.7586843Z           + io_reservation    = 0
2026-12-18T21:21:43.7586992Z           + io_share_count    = 0
2026-12-18T21:21:43.7587159Z           + io_share_level    = "normal"
2026-12-18T21:21:43.7587311Z           + keep_on_remove    = false
2026-12-18T21:21:43.7587459Z           + key               = 0
2026-12-18T21:21:43.7587603Z           + label             = "disk1"
2026-12-18T21:21:43.7587765Z           + path              = (known after apply)
2026-12-18T21:21:43.7587912Z           + size              = 1
2026-12-18T21:21:43.7588073Z           + storage_policy_id = (known after apply)
2026-12-18T21:21:43.7588233Z           + thin_provisioned  = true
2026-12-18T21:21:43.7588386Z           + unit_number       = 2
2026-12-18T21:21:43.7588542Z           + uuid              = (known after apply)
2026-12-18T21:21:43.7588757Z           + write_through     = false
2026-12-18T21:21:43.7588896Z         }
2026-12-18T21:21:43.7588947Z 
2026-12-18T21:21:43.7589094Z       + network_interface {
2026-12-18T21:21:43.7589247Z           + adapter_type          = "vmxnet3"
2026-12-18T21:21:43.7589410Z           + bandwidth_limit       = -1
2026-12-18T21:21:43.7589568Z           + bandwidth_reservation = 0
2026-12-18T21:21:43.7589744Z           + bandwidth_share_count = (known after apply)
2026-12-18T21:21:43.7589916Z           + bandwidth_share_level = "normal"
2026-12-18T21:21:43.7590094Z           + device_address        = (known after apply)
2026-12-18T21:21:43.7590333Z           + key                   = (known after apply)
2026-12-18T21:21:43.7590515Z           + mac_address           = (known after apply)
2026-12-18T21:21:43.7590741Z           + network_id            = "dvportgroup-68733"
2026-12-18T21:21:43.7590892Z         }
2026-12-18T21:21:43.7591034Z       + network_interface {
2026-12-18T21:21:43.7591198Z           + adapter_type          = "vmxnet3"
2026-12-18T21:21:43.7591359Z           + bandwidth_limit       = -1
2026-12-18T21:21:43.7591584Z           + bandwidth_reservation = 0
2026-12-18T21:21:43.7591811Z           + bandwidth_share_count = (known after apply)
2026-12-18T21:21:43.7592135Z           + bandwidth_share_level = "normal"
2026-12-18T21:21:43.7592480Z           + device_address        = (known after apply)
2026-12-18T21:21:43.7592701Z           + key                   = (known after apply)
2026-12-18T21:21:43.7592958Z           + mac_address           = (known after apply)
2026-12-18T21:21:43.7593232Z           + network_id            = "dvportgroup-72342"
2026-12-18T21:21:43.7593468Z         }
2026-12-18T21:21:43.7593722Z     }
2026-12-18T21:21:43.7593861Z 
2026-12-18T21:21:43.7594064Z Plan: 1 to add, 0 to change, 0 to destroy.
2026-12-18T21:21:43.7594192Z 
2026-12-18T21:21:43.7594381Z Changes to Outputs:
2026-12-18T21:21:43.7594628Z   + log_consulta_tag = <<-EOT
2026-12-18T21:21:43.7594847Z         Response: <Response [201]>
2026-12-18T21:21:43.7595208Z         Autenticação realizada com sucesso v-center
2026-12-18T21:21:43.7595436Z         Response: <Response [200]>
2026-12-18T21:21:43.7595800Z          Headers:  {'vmware-api-session-id': 'b9b0d80c0ff367c3b996ffcd02891f39'}
2026-12-18T21:21:43.7596127Z         Url Vcenter: 10.122.144.195
2026-12-18T21:21:43.7596458Z         Total de Categorias encontradas: 495
2026-12-18T21:21:43.7596683Z         Total de itens verificados: 495
2026-12-18T21:21:43.7597028Z         Sistema não encontrada na categoria ADDR
2026-12-18T21:21:43.7597231Z     EOT
2026-12-18T21:21:43.7597345Z 
2026-12-18T21:21:43.7597930Z ─────────────────────────────────────────────────────────────────────────────
2026-12-18T21:21:43.7598065Z 
2026-12-18T21:21:43.7598305Z Saved the plan to: tfplan.binary
2026-12-18T21:21:43.7598377Z 
2026-12-18T21:21:43.7598661Z To perform exactly these actions, run the following command to apply:
2026-12-18T21:21:43.7598910Z     terraform apply "tfplan.binary"
2026-12-18T21:21:45.1900825Z Recursos serão alterados. Abrindo mudança de HSI!
2026-12-18T21:21:55.8101623Z 
2026-12-18T21:21:55.8102726Z PLAY [Mudança de HSI] **********************************************************
2026-12-18T21:21:55.8367223Z Friday 18 December 2026  18:21:55 -0300 (0:00:00.088)       0:00:00.088 ******* 
2026-12-18T21:22:26.0527796Z 
2026-12-18T21:22:26.0528707Z TASK [Gathering Facts] *********************************************************
2026-12-18T21:22:26.0531046Z ok: [localhost]
2026-12-18T21:22:26.1075804Z Friday 18 December 2026  18:22:26 -0300 (0:00:30.270)       0:00:30.359 ******* 
2026-12-18T21:22:26.9070000Z 
2026-12-18T21:22:26.9070584Z TASK [Lendo arquivo tfplan.txt] ************************************************
2026-12-18T21:22:26.9070790Z ok: [localhost]
2026-12-18T21:22:26.9461207Z Friday 18 December 2026  18:22:26 -0300 (0:00:00.838)       0:00:31.197 ******* 
2026-12-18T21:22:27.0369937Z 
2026-12-18T21:22:27.0370563Z TASK [Decodiciar conteudo do arquivo] ******************************************
2026-12-18T21:22:27.0371280Z ok: [localhost]
2026-12-18T21:22:27.0619253Z Friday 18 December 2026  18:22:27 -0300 (0:00:00.115)       0:00:31.313 ******* 
2026-12-18T21:22:27.1516338Z 
2026-12-18T21:22:27.1517172Z TASK [Definindo variáveis de horários] *****************************************
2026-12-18T21:22:27.1517392Z ok: [localhost]
2026-12-18T21:22:27.1779928Z Friday 18 December 2026  18:22:27 -0300 (0:00:00.115)       0:00:31.429 ******* 
2026-12-18T21:22:31.1268292Z 
2026-12-18T21:22:31.1269374Z TASK [Registrando Mudança de HSI] **********************************************
2026-12-18T21:22:31.1269594Z ok: [localhost]
2026-12-18T21:22:31.1531218Z Friday 18 December 2026  18:22:31 -0300 (0:00:03.975)       0:00:35.404 ******* 
2026-12-18T21:22:31.2731362Z 
2026-12-18T21:22:31.2733001Z TASK [Mudança criada] **********************************************************
2026-12-18T21:22:31.2733368Z ok: [localhost] => {
2026-12-18T21:22:31.2733755Z     "msg": "Criado a Mudança de número: CRQ000001566701"
2026-12-18T21:22:31.2734012Z }
2026-12-18T21:22:31.2750170Z 
2026-12-18T21:22:31.2750794Z PLAY RECAP *********************************************************************
2026-12-18T21:22:31.2751176Z localhost                  : ok=6    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
2026-12-18T21:22:31.2751358Z 
2026-12-18T21:22:31.2751883Z Friday 18 December 2026  18:22:31 -0300 (0:00:00.122)       0:00:35.527 ******* 
2026-12-18T21:22:31.2752390Z =============================================================================== 
2026-12-18T21:22:31.2752830Z Gathering Facts -------------------------------------------------------- 30.27s
2026-12-18T21:22:31.2753266Z Registrando Mudança de HSI ---------------------------------------------- 3.98s
2026-12-18T21:22:31.2753697Z Lendo arquivo tfplan.txt ------------------------------------------------ 0.84s
2026-12-18T21:22:31.2754117Z Mudança criada ---------------------------------------------------------- 0.12s
2026-12-18T21:22:31.2754549Z Definindo variáveis de horários ----------------------------------------- 0.12s
2026-12-18T21:22:31.2754966Z Decodiciar conteudo do arquivo ------------------------------------------ 0.12s
2026-12-18T21:22:31.2755288Z Playbook run took 0 days, 0 hours, 0 minutes, 35 seconds
2026-12-18T21:22:33.0026584Z data.vsphere_datacenter.dc: Reading...
2026-12-18T21:22:33.0026876Z data.vsphere_tag_category.addr: Reading...
2026-12-18T21:22:33.0028459Z data.vsphere_folder.folder: Reading...
2026-12-18T21:22:33.0101264Z data.vsphere_folder.folder: Read complete after 0s [id=group-v22]
2026-12-18T21:22:33.4900527Z data.vsphere_tag_category.addr: Read complete after 0s [id=urn:vmomi:InventoryServiceCategory:40fbf91f-3227-40d6-9785-a481d122536e:GLOBAL]
2026-12-18T21:22:33.4919317Z data.external.consulta_tag: Reading...
2026-12-18T21:22:33.5079833Z data.vsphere_datacenter.dc: Read complete after 1s [id=datacenter-21]
2026-12-18T21:22:33.7850094Z data.vsphere_resource_pool.pool: Reading...
2026-12-18T21:22:33.7850389Z data.vsphere_network.network_bck_1: Reading...
2026-12-18T21:22:33.7909778Z data.vsphere_datastore.datastore: Reading...
2026-12-18T21:22:33.7910037Z data.vsphere_virtual_machine.template: Reading...
2026-12-18T21:22:33.7916588Z data.vsphere_compute_cluster.cluster: Reading...
2026-12-18T21:22:33.7919842Z data.vsphere_network.network_bck: Reading...
2026-12-18T21:22:33.7920237Z data.vsphere_network.network: Reading...
2026-12-18T21:22:33.8127674Z data.vsphere_resource_pool.pool: Read complete after 0s [id=resgroup-1062077]
2026-12-18T21:22:33.8134181Z data.vsphere_network.network_bck_1: Read complete after 0s [id=dvportgroup-1065714]
2026-12-18T21:22:33.8204408Z data.vsphere_network.network_bck: Read complete after 0s [id=dvportgroup-72342]
2026-12-18T21:22:33.8205393Z data.vsphere_network.network: Read complete after 0s [id=dvportgroup-68733]
2026-12-18T21:22:33.8385524Z data.vsphere_compute_cluster.cluster: Read complete after 0s [id=domain-c710514]
2026-12-18T21:22:33.8452987Z data.vsphere_datastore.datastore: Read complete after 0s [id=datastore-829894]
2026-12-18T21:22:35.6432578Z data.vsphere_virtual_machine.template: Read complete after 2s [id=42029995-e0c4-3745-32bc-2bbaea32615f]
2026-12-18T21:22:39.4389589Z data.external.consulta_tag: Read complete after 6s [id=-]
2026-12-18T21:22:39.7299113Z 
2026-12-18T21:22:39.7299879Z Terraform used the selected providers to generate the following execution
2026-12-18T21:22:39.7300127Z plan. Resource actions are indicated with the following symbols:
2026-12-18T21:22:39.7300328Z   + create
2026-12-18T21:22:39.7300407Z 
2026-12-18T21:22:39.7300572Z Terraform will perform the following actions:
2026-12-18T21:22:39.7300659Z 
2026-12-18T21:22:39.7400756Z   # vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] will be created
2026-12-18T21:22:39.7401021Z   + resource "vsphere_virtual_machine" "vm" {
2026-12-18T21:22:39.7401717Z       + annotation                              = "Provisionado via automação : Terraform/Packer - Esteiras Ageis - SIFES-INTERNET-DES - Template: eap71-jdk8-apache24-rhel79-v019 - caddeapllx981.agil.nprd.caixa.gov.br"
2026-12-18T21:22:39.7402170Z       + boot_retry_delay                        = 10000
2026-12-18T21:22:39.7402350Z       + change_version                          = (known after apply)
2026-12-18T21:22:39.7405663Z       + cpu_limit                               = -1
2026-12-18T21:22:39.7406271Z       + cpu_share_count                         = (known after apply)
2026-12-18T21:22:39.7406679Z       + cpu_share_level                         = "normal"
2026-12-18T21:22:39.7407495Z       + datastore_id                            = "datastore-829894"
2026-12-18T21:22:39.7407940Z       + default_ip_address                      = (known after apply)
2026-12-18T21:22:39.7408302Z       + ept_rvi_mode                            = (known after apply)
2026-12-18T21:22:39.7408695Z       + extra_config                            = {
2026-12-18T21:22:39.7409052Z           + "default_ip"                 = "10.116.194.209"
2026-12-18T21:22:39.7409473Z           + "default_password"           = (sensitive value)
2026-12-18T21:22:39.7409856Z           + "default_satellite_password" = (sensitive value)
2026-12-18T21:22:39.7410304Z           + "default_satellite_url"      = (sensitive value)
2026-12-18T21:22:39.7411467Z           + "default_satellite_user"     = "***"
2026-12-18T21:22:39.7411678Z           + "default_user"               = (sensitive value)
2026-12-18T21:22:39.7411855Z         }
2026-12-18T21:22:39.7412176Z       + extra_config_reboot_required            = true
2026-12-18T21:22:39.7412368Z       + firmware                                = "bios"
2026-12-18T21:22:39.7412541Z       + force_power_off                         = true
2026-12-18T21:22:39.7412732Z       + guest_id                                = "rhel7_64Guest"
2026-12-18T21:22:39.7412937Z       + guest_ip_addresses                      = (known after apply)
2026-12-18T21:22:39.7413132Z       + hardware_version                        = (known after apply)
2026-12-18T21:22:39.7413346Z       + host_system_id                          = (known after apply)
2026-12-18T21:22:39.7413523Z       + hv_mode                                 = (known after apply)
2026-12-18T21:22:39.7413704Z       + id                                      = (known after apply)
2026-12-18T21:22:39.7413871Z       + ide_controller_count                    = 2
2026-12-18T21:22:39.7414054Z       + imported                                = (known after apply)
2026-12-18T21:22:39.7414228Z       + latency_sensitivity                     = "normal"
2026-12-18T21:22:39.7414517Z       + memory                                  = 4096
2026-12-18T21:22:39.7414680Z       + memory_limit                            = -1
2026-12-18T21:22:39.7414864Z       + memory_share_count                      = (known after apply)
2026-12-18T21:22:39.7415097Z       + memory_share_level                      = "normal"
2026-12-18T21:22:39.7415281Z       + migrate_wait_timeout                    = 30
2026-12-18T21:22:39.7415670Z       + moid                                    = (known after apply)
2026-12-18T21:22:39.7415860Z       + name                                    = "CADDEAPLLX981"
2026-12-18T21:22:39.7416033Z       + num_cores_per_socket                    = 1
2026-12-18T21:22:39.7416217Z       + num_cpus                                = 2
2026-12-18T21:22:39.7416375Z       + nvme_controller_count                   = 0
2026-12-18T21:22:39.7416568Z       + power_state                             = (known after apply)
2026-12-18T21:22:39.7416741Z       + poweron_timeout                         = 300
2026-12-18T21:22:39.7416923Z       + reboot_required                         = (known after apply)
2026-12-18T21:22:39.7417234Z       + resource_pool_id                        = "resgroup-1062077"
2026-12-18T21:22:39.7417424Z       + run_tools_scripts_after_power_on        = true
2026-12-18T21:22:39.7417629Z       + run_tools_scripts_after_resume          = true
2026-12-18T21:22:39.7417819Z       + run_tools_scripts_before_guest_shutdown = true
2026-12-18T21:22:39.7418026Z       + run_tools_scripts_before_guest_standby  = true
2026-12-18T21:22:39.7418208Z       + sata_controller_count                   = 0
2026-12-18T21:22:39.7418394Z       + scsi_bus_sharing                        = "noSharing"
2026-12-18T21:22:39.7418571Z       + scsi_controller_count                   = 1
2026-12-18T21:22:39.7418756Z       + scsi_type                               = "pvscsi"
2026-12-18T21:22:39.7418926Z       + shutdown_wait_timeout                   = 3
2026-12-18T21:22:39.7419112Z       + storage_policy_id                       = (known after apply)
2026-12-18T21:22:39.7419294Z       + swap_placement_policy                   = "inherit"
2026-12-18T21:22:39.7419478Z       + sync_time_with_host                     = true
2026-12-18T21:22:39.7419654Z       + tools_upgrade_policy                    = "manual"
2026-12-18T21:22:39.7419833Z       + uuid                                    = (known after apply)
2026-12-18T21:22:39.7420054Z       + vapp_transport                          = (known after apply)
2026-12-18T21:22:39.7420247Z       + vmware_tools_status                     = (known after apply)
2026-12-18T21:22:39.7420437Z       + vmx_path                                = (known after apply)
2026-12-18T21:22:39.7420703Z       + wait_for_guest_ip_timeout               = 0
2026-12-18T21:22:39.7420891Z       + wait_for_guest_net_routable             = true
2026-12-18T21:22:39.7421065Z       + wait_for_guest_net_timeout              = 5
2026-12-18T21:22:39.7421146Z 
2026-12-18T21:22:39.7421283Z       + clone {
2026-12-18T21:22:39.7421537Z           + template_uuid = "42029995-e0c4-3745-32bc-2bbaea32615f"
2026-12-18T21:22:39.7421710Z           + timeout       = 30
2026-12-18T21:22:39.7421781Z 
2026-12-18T21:22:39.7422001Z           + customize {
2026-12-18T21:22:39.7422201Z               + dns_***_list = [
2026-12-18T21:22:39.7422375Z                   + "10.116.193.77",
2026-12-18T21:22:39.7422530Z                   + "10.116.193.78",
2026-12-18T21:22:39.7422690Z                 ]
2026-12-18T21:22:39.7422844Z               + ipv4_gateway    = "10.116.192.1"
2026-12-18T21:22:39.7423234Z               + timeout         = 10
2026-12-18T21:22:39.7423520Z 
2026-12-18T21:22:39.7423714Z               + linux_options {
2026-12-18T21:22:39.7423883Z                   + domain       = "agil.nprd.caixa.gov.br"
2026-12-18T21:22:39.7424072Z                   + host_name    = "caddeapllx981"
2026-12-18T21:22:39.7424237Z                   + hw_clock_utc = true
2026-12-18T21:22:39.7424465Z                 }
2026-12-18T21:22:39.7424521Z 
2026-12-18T21:22:39.7424682Z               + network_interface {
2026-12-18T21:22:39.7424847Z                   + ipv4_address = "10.116.194.209"
2026-12-18T21:22:39.7425028Z                   + ipv4_netmask = 19
2026-12-18T21:22:39.7425174Z                 }
2026-12-18T21:22:39.7425331Z               + network_interface {
2026-12-18T21:22:39.7425498Z                   + ipv4_address = "192.168.237.37"
2026-12-18T21:22:39.7425674Z                   + ipv4_netmask = 19
2026-12-18T21:22:39.7425925Z                 }
2026-12-18T21:22:39.7426073Z             }
2026-12-18T21:22:39.7426205Z         }
2026-12-18T21:22:39.7426272Z 
2026-12-18T21:22:39.7426407Z       + disk {
2026-12-18T21:22:39.7426567Z           + attach            = false
2026-12-18T21:22:39.7426726Z           + controller_type   = "scsi"
2026-12-18T21:22:39.7426982Z           + datastore_id      = "datastore-829894"
2026-12-18T21:22:39.7427163Z           + device_address    = (known after apply)
2026-12-18T21:22:39.7427353Z           + disk_mode         = "persistent"
2026-12-18T21:22:39.7427528Z           + disk_sharing      = "sharingNone"
2026-12-18T21:22:39.7427706Z           + eagerly_scrub     = false
2026-12-18T21:22:39.7427862Z           + io_limit          = -1
2026-12-18T21:22:39.7428035Z           + io_reservation    = 0
2026-12-18T21:22:39.7428194Z           + io_share_count    = 0
2026-12-18T21:22:39.7428373Z           + io_share_level    = "normal"
2026-12-18T21:22:39.7428535Z           + keep_on_remove    = false
2026-12-18T21:22:39.7428699Z           + key               = 0
2026-12-18T21:22:39.7428848Z           + label             = "disk0"
2026-12-18T21:22:39.7429068Z           + path              = (known after apply)
2026-12-18T21:22:39.7429246Z           + size              = 32
2026-12-18T21:22:39.7429423Z           + storage_policy_id = (known after apply)
2026-12-18T21:22:39.7429594Z           + thin_provisioned  = true
2026-12-18T21:22:39.7429759Z           + unit_number       = 0
2026-12-18T21:22:39.7429914Z           + uuid              = (known after apply)
2026-12-18T21:22:39.7430084Z           + write_through     = false
2026-12-18T21:22:39.7430224Z         }
2026-12-18T21:22:39.7430375Z       + disk {
2026-12-18T21:22:39.7430523Z           + attach            = false
2026-12-18T21:22:39.7430694Z           + controller_type   = "scsi"
2026-12-18T21:22:39.7430925Z           + datastore_id      = "datastore-829894"
2026-12-18T21:22:39.7431116Z           + device_address    = (known after apply)
2026-12-18T21:22:39.7431290Z           + disk_mode         = "persistent"
2026-12-18T21:22:39.7431472Z           + disk_sharing      = "sharingNone"
2026-12-18T21:22:39.7431636Z           + eagerly_scrub     = false
2026-12-18T21:22:39.7431970Z           + io_limit          = -1
2026-12-18T21:22:39.7432132Z           + io_reservation    = 0
2026-12-18T21:22:39.7432302Z           + io_share_count    = 0
2026-12-18T21:22:39.7432467Z           + io_share_level    = "normal"
2026-12-18T21:22:39.7432636Z           + keep_on_remove    = false
2026-12-18T21:22:39.7432786Z           + key               = 0
2026-12-18T21:22:39.7432946Z           + label             = "disk1"
2026-12-18T21:22:39.7433106Z           + path              = (known after apply)
2026-12-18T21:22:39.7433279Z           + size              = 1
2026-12-18T21:22:39.7433451Z           + storage_policy_id = (known after apply)
2026-12-18T21:22:39.7433621Z           + thin_provisioned  = true
2026-12-18T21:22:39.7433791Z           + unit_number       = 2
2026-12-18T21:22:39.7433949Z           + uuid              = (known after apply)
2026-12-18T21:22:39.7434118Z           + write_through     = false
2026-12-18T21:22:39.7434258Z         }
2026-12-18T21:22:39.7434324Z 
2026-12-18T21:22:39.7434470Z       + network_interface {
2026-12-18T21:22:39.7434641Z           + adapter_type          = "vmxnet3"
2026-12-18T21:22:39.7434802Z           + bandwidth_limit       = -1
2026-12-18T21:22:39.7434978Z           + bandwidth_reservation = 0
2026-12-18T21:22:39.7435152Z           + bandwidth_share_count = (known after apply)
2026-12-18T21:22:39.7435355Z           + bandwidth_share_level = "normal"
2026-12-18T21:22:39.7435532Z           + device_address        = (known after apply)
2026-12-18T21:22:39.7435712Z           + key                   = (known after apply)
2026-12-18T21:22:39.7435885Z           + mac_address           = (known after apply)
2026-12-18T21:22:39.7436197Z           + network_id            = "dvportgroup-68733"
2026-12-18T21:22:39.7436422Z         }
2026-12-18T21:22:39.7436579Z       + network_interface {
2026-12-18T21:22:39.7436735Z           + adapter_type          = "vmxnet3"
2026-12-18T21:22:39.7436906Z           + bandwidth_limit       = -1
2026-12-18T21:22:39.7437067Z           + bandwidth_reservation = 0
2026-12-18T21:22:39.7437251Z           + bandwidth_share_count = (known after apply)
2026-12-18T21:22:39.7437427Z           + bandwidth_share_level = "normal"
2026-12-18T21:22:39.7437610Z           + device_address        = (known after apply)
2026-12-18T21:22:39.7437776Z           + key                   = (known after apply)
2026-12-18T21:22:39.7437960Z           + mac_address           = (known after apply)
2026-12-18T21:22:39.7438183Z           + network_id            = "dvportgroup-72342"
2026-12-18T21:22:39.7438343Z         }
2026-12-18T21:22:39.7438473Z     }
2026-12-18T21:22:39.7438548Z 
2026-12-18T21:22:39.7438712Z Plan: 1 to add, 0 to change, 0 to destroy.
2026-12-18T21:22:39.7438801Z 
2026-12-18T21:22:39.7438949Z Changes to Outputs:
2026-12-18T21:22:39.7439122Z   + log_consulta_tag = <<-EOT
2026-12-18T21:22:39.7439287Z         Response: <Response [201]>
2026-12-18T21:22:39.7439542Z         Autenticação realizada com sucesso v-center
2026-12-18T21:22:39.7439722Z         Response: <Response [200]>
2026-12-18T21:22:39.7440008Z          Headers:  {'vmware-api-session-id': '44aec3444c56218f4b0eff6f721676df'}
2026-12-18T21:22:39.7440211Z         Url Vcenter: 10.122.144.195
2026-12-18T21:22:39.7440400Z         Total de Categorias encontradas: 495
2026-12-18T21:22:39.7440624Z         Total de itens verificados: 495
2026-12-18T21:22:39.7440862Z         Sistema não encontrada na categoria ADDR
2026-12-18T21:22:39.7441034Z     EOT
2026-12-18T21:22:40.3218089Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Creating...
2026-12-18T21:22:50.3229418Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [10s elapsed]
2026-12-18T21:23:00.3238700Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [20s elapsed]
2026-12-18T21:23:10.3248464Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [30s elapsed]
2026-12-18T21:23:20.3261285Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [40s elapsed]
2026-12-18T21:23:30.3262662Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [50s elapsed]
2026-12-18T21:23:40.3274375Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [1m0s elapsed]
2026-12-18T21:23:50.3280873Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [1m10s elapsed]
2026-12-18T21:24:00.3285855Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [1m20s elapsed]
2026-12-18T21:24:10.3297583Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [1m30s elapsed]
2026-12-18T21:24:20.3302486Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [1m40s elapsed]
2026-12-18T21:24:30.3312335Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [1m50s elapsed]
2026-12-18T21:24:40.3331783Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [2m0s elapsed]
2026-12-18T21:24:50.3341444Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [2m10s elapsed]
2026-12-18T21:25:00.3347023Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [2m20s elapsed]
2026-12-18T21:25:04.4703274Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Provisioning with 'remote-exec'...
2026-12-18T21:25:04.4703829Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Connecting to remote host via SSH...
2026-12-18T21:25:04.4704195Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Host: 10.116.194.209
2026-12-18T21:25:04.4705213Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   User: root
2026-12-18T21:25:04.4706266Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Password: true
2026-12-18T21:25:04.4706607Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Private key: false
2026-12-18T21:25:04.4706944Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Certificate: false
2026-12-18T21:25:04.4707297Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   SSH Agent: false
2026-12-18T21:25:04.4707618Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Checking Host Key: false
2026-12-18T21:25:04.4714673Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Target Platform: unix
2026-12-18T21:25:04.5250499Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Connected!
2026-12-18T21:25:04.7170538Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Physical volume "/dev/sdb" successfully created.
2026-12-18T21:25:04.7349236Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Volume group "VG_PRINCIPAL" successfully extended
2026-12-18T21:25:04.7592223Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   --size may not be zero.
2026-12-18T21:25:04.7595588Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Run `lvextend --help' for more information.
2026-12-18T21:25:04.7595948Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   --size may not be zero.
2026-12-18T21:25:04.7596471Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Run `lvextend --help' for more information.
2026-12-18T21:25:04.7596913Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): meta-data=/dev/mapper/VG_PRINCIPAL-LV_OPT isize=512    agcount=4, agsize=655360 blks
2026-12-18T21:25:04.7597368Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):          =                       sectsz=512   attr=2, projid32bit=1
2026-12-18T21:25:04.7598591Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):          =                       crc=1        finobt=0 spinodes=0
2026-12-18T21:25:04.7599137Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): data     =                       bsize=4096   blocks=2621440, imaxpct=25
2026-12-18T21:25:04.7599865Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):          =                       sunit=0      swidth=0 blks
2026-12-18T21:25:04.7600264Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): naming   =version 2              bsize=4096   ascii-ci=0 ftype=1
2026-12-18T21:25:04.7600660Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): log      =internal               bsize=4096   blocks=2560, version=2
2026-12-18T21:25:04.7601077Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):          =                       sectsz=512   sunit=0 blks, lazy-count=1
2026-12-18T21:25:04.7601536Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): realtime =none                   extsz=4096   blocks=0, rtextents=0
2026-12-18T21:25:04.7602075Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): meta-data=/dev/mapper/VG_PRINCIPAL-LV_LOGS isize=512    agcount=4, agsize=131072 blks
2026-12-18T21:25:04.7602612Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):          =                       sectsz=512   attr=2, projid32bit=1
2026-12-18T21:25:04.7603036Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):          =                       crc=1        finobt=0 spinodes=0
2026-12-18T21:25:04.7603745Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): data     =                       bsize=4096   blocks=524288, imaxpct=25
2026-12-18T21:25:04.7604104Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):          =                       sunit=0      swidth=0 blks
2026-12-18T21:25:04.7604478Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): naming   =version 2              bsize=4096   ascii-ci=0 ftype=1
2026-12-18T21:25:04.7604871Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): log      =internal               bsize=4096   blocks=2560, version=2
2026-12-18T21:25:04.7605410Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):          =                       sectsz=512   sunit=0 blks, lazy-count=1
2026-12-18T21:25:04.7605793Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): realtime =none                   extsz=4096   blocks=0, rtextents=0
2026-12-18T21:25:04.7606184Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
2026-12-18T21:25:04.7607184Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):                                  Dload  Upload   Total   Spent    Left  Speed
2026-12-18T21:25:04.8135542Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
2026-12-18T21:25:04.8136342Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): 100 16492  100 16492    0     0   288k      0 --:--:-- --:--:-- --:--:--  292k
2026-12-18T21:25:04.8194054Z 
2026-12-18T21:25:04.8213127Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): ================================================================================
2026-12-18T21:25:04.8238422Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): ==  INÍCIO DA EXECUÇÃO: 2026-12-18 18:25:04 | PID: 1650
2026-12-18T21:25:04.8256018Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): ================================================================================
2026-12-18T21:25:04.8943475Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): [2026-12-18 18:25:04] [INFO] Iniciando registro no Satellite
2026-12-18T21:25:04.8956131Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): [2026-12-18 18:25:04] [INFO] SO versão: 7 | Location: NPRD | Capsule: cadsvitrlx319.intra.caixa.gov.br | IP: 10.116.194.209
2026-12-18T21:25:04.8976597Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): [2026-12-18 18:25:04] [INFO] Executando registro no Satellite...
2026-12-18T21:25:04.9008585Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): [2026-12-18 18:25:04] [INFO] Executando como root
2026-12-18T21:25:05.1023446Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): [2026-12-18 18:25:04] [INFO] Script recebido, executando...
2026-12-18T21:25:05.1024049Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): A saída do script de registro será exibida abaixo. Aguarde...
2026-12-18T21:25:10.3352213Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [2m30s elapsed]
2026-12-18T21:25:20.3355938Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [2m40s elapsed]
2026-12-18T21:25:30.3361749Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [2m50s elapsed]
2026-12-18T21:25:40.3378862Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [3m0s elapsed]
2026-12-18T21:25:50.3390862Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [3m10s elapsed]
2026-12-18T21:25:56.4981194Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): [2026-12-18 18:25:56] [INFO] --- Saída do script de registro ---\n#
2026-12-18T21:25:56.4981687Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): # Running registration
2026-12-18T21:25:56.4985157Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): #
2026-12-18T21:25:56.4986207Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Unregistering from: cbrsvaprlx174.intra.caixa.gov.br:443/rhsm
2026-12-18T21:25:56.4987292Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): System has been unregistered.
2026-12-18T21:25:56.4987755Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): All local data removed
2026-12-18T21:25:56.4988236Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): subscription-manager is already installed!
2026-12-18T21:25:56.4989046Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): The system has been registered with ID: fc8f8ab2-d60a-4d34-bc34-a2038775b3c8
2026-12-18T21:25:56.4989577Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): The registered system name is: caddeapllx981
2026-12-18T21:25:56.4990096Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): # Running [caddeapllx981.agil.nprd.caixa.gov.br] host initial configuration
2026-12-18T21:25:56.4990671Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): /usr/sbin/restorecon
2026-12-18T21:25:56.4994662Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): #
2026-12-18T21:25:56.4995082Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): # Installing Insights client
2026-12-18T21:25:56.4995424Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): #
2026-12-18T21:25:56.4995798Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Loaded plugins: langpacks, product-id, search-disabled-repos, subscription-
2026-12-18T21:25:56.4997307Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):               : manager
2026-12-18T21:25:56.4997723Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Package insights-client-3.1.9-1.el7_9.noarch already installed and latest version
2026-12-18T21:25:56.4998100Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Nothing to do
2026-12-18T21:25:56.4998485Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Successfully registered host caddeapllx981.agil.nprd.caixa.gov.br
2026-12-18T21:25:56.4998886Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Automatic scheduling for Insights has been enabled.
2026-12-18T21:25:56.5000073Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Starting to collect Insights data for caddeapllx981.agil.nprd.caixa.gov.br
2026-12-18T21:25:56.5000631Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Writing RHSM facts to /etc/rhsm/facts/insights-client.facts ...
2026-12-18T21:25:56.5001063Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Uploading Insights data.
2026-12-18T21:25:56.5001472Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Successfully uploaded report from caddeapllx981.agil.nprd.caixa.gov.br to account 1599170.
2026-12-18T21:25:56.5001881Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): View the Red Hat Insights console at https://console.redhat.com/insights/
2026-12-18T21:25:56.5002873Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Refreshing subscription data
2026-12-18T21:25:56.5003420Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): All local data refreshed
2026-12-18T21:25:56.5003839Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Successfully updated the system facts.
2026-12-18T21:25:56.5004231Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Host [caddeapllx981.agil.nprd.caixa.gov.br] successfully configured.
2026-12-18T21:25:56.5004619Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): +----------------------------------------------------------+
2026-12-18T21:25:56.5005281Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):     Available Repositories in /etc/yum.repos.d/redhat.repo
2026-12-18T21:25:56.5005659Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): +----------------------------------------------------------+
2026-12-18T21:25:56.5006014Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Repo ID:   CEF_Zabbix_Zabbix_6_REDHAT_7
2026-12-18T21:25:56.5006407Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Repo Name: Zabbix 6 REDHAT 7
2026-12-18T21:25:56.5006925Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Repo URL:  https://cadsvitrlx319.intra.caixa.gov.br/pulp/content/CEF/DEV/CV-RHEL-7/custom/Zabbix/Zabbix_6_REDHAT_7
2026-12-18T21:25:56.5007306Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Enabled:   1
2026-12-18T21:25:56.5007407Z 
2026-12-18T21:25:56.5007713Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Repo ID:   CEF_Zabbix_Zabbix_6_4_REDHAT_7
2026-12-18T21:25:56.5008084Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Repo Name: Zabbix 6.4 REDHAT 7
2026-12-18T21:25:56.5008640Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Repo URL:  https://cadsvitrlx319.intra.caixa.gov.br/pulp/content/CEF/DEV/CV-RHEL-7/custom/Zabbix/Zabbix_6_4_REDHAT_7
2026-12-18T21:25:56.5010270Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Enabled:   1
2026-12-18T21:25:56.5010837Z 
2026-12-18T21:25:56.5011198Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Repo ID:   CEF_EPEL_EPEL_REDHAT_7_-_Everything
2026-12-18T21:25:56.5011554Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Repo Name: EPEL REDHAT 7 - Everything
2026-12-18T21:25:56.5012275Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Repo URL:  https://cadsvitrlx319.intra.caixa.gov.br/pulp/content/CEF/DEV/CV-RHEL-7/custom/EPEL/EPEL_REDHAT_7_-_Everything
2026-12-18T21:25:56.5012850Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Enabled:   1
2026-12-18T21:25:56.5013056Z 
2026-12-18T21:25:56.5014305Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Repo ID:   CEF_OCS_OCS_-_Instaladores_Redhat_7
2026-12-18T21:25:56.5014935Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Repo Name: OCS - Instaladores Redhat 7
2026-12-18T21:25:56.5015423Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Repo URL:  https://cadsvitrlx319.intra.caixa.gov.br/pulp/content/CEF/DEV/CV-RHEL-7/custom/OCS/OCS_-_Instaladores_Redhat_7
2026-12-18T21:25:56.5015992Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Enabled:   1
2026-12-18T21:25:56.5016111Z 
2026-12-18T21:25:56.5016489Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Repo ID:   rhel-7-***-rpms
2026-12-18T21:25:56.5016850Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Repo Name: Red Hat Enterprise Linux 7 Server (RPMs)
2026-12-18T21:25:56.5017627Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Repo URL:  https://cadsvitrlx319.intra.caixa.gov.br/pulp/content/CEF/DEV/CV-RHEL-7/content/dist/rhel/***/7/7Server/$basearch/os
2026-12-18T21:25:56.5018020Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Enabled:   1
2026-12-18T21:25:56.5018141Z 
2026-12-18T21:25:56.5018436Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Repo ID:   CEF_Puppet_Puppet_REDHAT_7
2026-12-18T21:25:56.5018762Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Repo Name: Puppet REDHAT 7
2026-12-18T21:25:56.5019186Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Repo URL:  https://cadsvitrlx319.intra.caixa.gov.br/pulp/content/CEF/DEV/CV-RHEL-7/custom/Puppet/Puppet_REDHAT_7
2026-12-18T21:25:56.5019591Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Enabled:   1
2026-12-18T21:25:56.5019704Z 
2026-12-18T21:25:56.5020033Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Repo ID:   rhel-7-***-supplementary-rpms
2026-12-18T21:25:56.5020418Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Repo Name: Red Hat Enterprise Linux 7 Server - Supplementary (RPMs)
2026-12-18T21:25:56.5020918Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Repo URL:  https://cadsvitrlx319.intra.caixa.gov.br/pulp/content/CEF/DEV/CV-RHEL-7/content/dist/rhel/***/7/7Server/$basearch/supplementary/os
2026-12-18T21:25:56.5021422Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Enabled:   1\n--- Fim da saída ---
2026-12-18T21:25:56.5021848Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): [2026-12-18 18:25:56] [SUCCESS] Servidor registrado com sucesso no Satellite
2026-12-18T21:25:56.5022085Z 
2026-12-18T21:25:56.5022430Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Para mais detalhes, verifique o log em: /var/log/registra_satellite.log
2026-12-18T21:25:56.6427141Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Plugins carregados: langpacks, product-
2026-12-18T21:25:56.6428239Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):                   : id, search-disabled-
2026-12-18T21:25:56.6428686Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):                   : repos, subscription-
2026-12-18T21:25:56.6429205Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):                   : manager
2026-12-18T21:25:57.2497295Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Limpando repositórios:
2026-12-18T21:25:57.2497776Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):      ...: CEF_EPEL_EPEL_REDHAT_7_-_Everything
2026-12-18T21:25:57.2498219Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):      ...: CEF_OCS_OCS_-_Instaladores_Redhat_7
2026-12-18T21:25:57.2498636Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):      ...: CEF_Puppet_Puppet_REDHAT_7
2026-12-18T21:25:57.2499047Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):      ...: CEF_Zabbix_Zabbix_6_4_REDHAT_7
2026-12-18T21:25:57.2499459Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):      ...: CEF_Zabbix_Zabbix_6_REDHAT_7
2026-12-18T21:25:57.2499940Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):      ...: rhel-7-***-rpms
2026-12-18T21:25:57.2500301Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):      ...: rhel-7-***-supplementary-rpms
2026-12-18T21:25:57.3235887Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Other repos take up 154 M of disk space (use --verbose for details)
2026-12-18T21:25:57.4736629Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Plugins carregados: langpacks, product-
2026-12-18T21:25:57.4737316Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):                   : id, search-disabled-
2026-12-18T21:25:57.4737694Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):                   : repos, subscription-
2026-12-18T21:25:57.4738037Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):                   : manager
2026-12-18T21:25:58.1044862Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPEL_RE | 2.3 kB     00:00
2026-12-18T21:25:58.1253088Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_OCS_OCS_-_In | 1.5 kB     00:00
2026-12-18T21:25:58.1453703Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Puppe | 1.5 kB     00:00
2026-12-18T21:25:58.1659454Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zabbi | 1.5 kB     00:00
2026-12-18T21:25:58.1864668Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zabbi | 1.5 kB     00:00
2026-12-18T21:25:58.2172016Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): rhel-7-***-rp | 3.5 kB     00:00
2026-12-18T21:25:58.2534018Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): rhel-7-***-su | 3.4 kB     00:00
2026-12-18T21:25:58.3593085Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): (1/13): CEF_EPEL_E | 399 kB   00:00
2026-12-18T21:25:58.4121873Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): (2/13): CEF_EPEL_E | 1.4 MB   00:00
2026-12-18T21:25:58.4435013Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): (3/13): CEF_EPEL_E | 3.9 MB   00:00
2026-12-18T21:25:58.4435720Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): (4/13): CEF_Zabbix |  79 kB   00:00
2026-12-18T21:25:58.5215044Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): (5/13): rhel-7-ser | 631 kB   00:00
2026-12-18T21:25:58.5394017Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): (6/13): CEF_OCS_OC | 3.1 kB   00:00
2026-12-18T21:25:58.5394450Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): (7/13): rhel-7-ser | 4.3 MB   00:00
2026-12-18T21:25:58.5563158Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): (8/13): CEF_Puppet |  75 kB   00:00
2026-12-18T21:25:58.5644034Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): (9/13): CEF_Zabbix |  36 kB   00:00
2026-12-18T21:25:58.5983299Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): (10/13): rhel-7-se |  37 kB   00:00
2026-12-18T21:25:58.6332245Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): (11/13): rhel-7-se | 444 kB   00:00
2026-12-18T21:25:58.6469754Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): (12/13): rhel-7-se |  97 kB   00:00
2026-12-18T21:25:58.9702907Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): (13/13): rhel- 52% |  56 MB   --:-- ETA
2026-12-18T21:25:59.2804507Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): (13/13): rhel- 82% |  89 MB   00:00 ETA
2026-12-18T21:25:59.4695405Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): (13/13): rhel-7-se |  96 MB   00:00
2026-12-18T21:26:00.3389528Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [3m20s elapsed]
2026-12-18T21:26:10.3402067Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [3m30s elapsed]
2026-12-18T21:26:11.2335424Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPEL: [              ] 1/13791
2026-12-18T21:26:11.2336046Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPEL: [             ] 68/13791
2026-12-18T21:26:11.2336594Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [             ] 136/13791
2026-12-18T21:26:11.2337068Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [             ] 204/13791
2026-12-18T21:26:11.2337542Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [             ] 272/13791
2026-12-18T21:26:11.2337998Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [             ] 340/13791
2026-12-18T21:26:11.2338465Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [             ] 408/13791
2026-12-18T21:26:11.2338957Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [             ] 476/13791
2026-12-18T21:26:11.2339431Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [             ] 544/13791
2026-12-18T21:26:11.2339916Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [             ] 612/13791
2026-12-18T21:26:11.2340358Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [             ] 680/13791
2026-12-18T21:26:11.2342352Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [             ] 748/13791
2026-12-18T21:26:11.2342861Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [             ] 816/13791
2026-12-18T21:26:11.2343191Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [             ] 884/13791
2026-12-18T21:26:11.2343573Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [             ] 952/13791
2026-12-18T21:26:11.2344363Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [            ] 1020/13791
2026-12-18T21:26:11.2344695Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [            ] 1088/13791
2026-12-18T21:26:11.2345094Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#           ] 1156/13791
2026-12-18T21:26:11.2345416Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#           ] 1224/13791
2026-12-18T21:26:11.2345722Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#           ] 1292/13791
2026-12-18T21:26:11.2346037Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#           ] 1360/13791
2026-12-18T21:26:11.2346342Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#           ] 1428/13791
2026-12-18T21:26:11.2346736Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#           ] 1496/13791
2026-12-18T21:26:11.2347050Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#           ] 1564/13791
2026-12-18T21:26:11.2347429Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#           ] 1632/13791
2026-12-18T21:26:11.2347758Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#           ] 1700/13791
2026-12-18T21:26:11.2348059Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#           ] 1768/13791
2026-12-18T21:26:11.2348529Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#           ] 1836/13791
2026-12-18T21:26:11.2348903Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#           ] 1904/13791
2026-12-18T21:26:11.2349219Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#           ] 1972/13791
2026-12-18T21:26:11.2349525Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#           ] 2040/13791
2026-12-18T21:26:11.2349835Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#           ] 2108/13791
2026-12-18T21:26:11.2350146Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#           ] 2176/13791
2026-12-18T21:26:11.2350497Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#           ] 2244/13791
2026-12-18T21:26:11.2350898Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [##          ] 2312/13791
2026-12-18T21:26:11.2351202Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [##          ] 2380/13791
2026-12-18T21:26:11.2351515Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [##          ] 2448/13791
2026-12-18T21:26:11.2351810Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [##          ] 2516/13791
2026-12-18T21:26:11.2352220Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [##          ] 2584/13791
2026-12-18T21:26:11.2352531Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [##          ] 2652/13791
2026-12-18T21:26:11.2352828Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [##          ] 2720/13791
2026-12-18T21:26:11.2353153Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [##          ] 2788/13791
2026-12-18T21:26:11.2353526Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [##          ] 2856/13791
2026-12-18T21:26:11.2353945Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [##          ] 2924/13791
2026-12-18T21:26:11.2354247Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [##          ] 2992/13791
2026-12-18T21:26:11.2354553Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [##          ] 3060/13791
2026-12-18T21:26:11.2354922Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [##          ] 3128/13791
2026-12-18T21:26:11.2355226Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [##          ] 3196/13791
2026-12-18T21:26:11.2355535Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [##          ] 3264/13791
2026-12-18T21:26:11.2355833Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [##          ] 3332/13791
2026-12-18T21:26:11.2356141Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [##          ] 3400/13791
2026-12-18T21:26:11.2356439Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [###         ] 3468/13791
2026-12-18T21:26:11.2356745Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [###         ] 3536/13791
2026-12-18T21:26:11.2357052Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [###         ] 3604/13791
2026-12-18T21:26:11.2357424Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [###         ] 3672/13791
2026-12-18T21:26:11.2357833Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [###         ] 3740/13791
2026-12-18T21:26:11.2358137Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [###         ] 3808/13791
2026-12-18T21:26:11.2358444Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [###         ] 3876/13791
2026-12-18T21:26:11.2358784Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [###         ] 3944/13791
2026-12-18T21:26:11.2359101Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [###         ] 4012/13791
2026-12-18T21:26:11.2359526Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [###         ] 4080/13791
2026-12-18T21:26:11.2359827Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [###         ] 4148/13791
2026-12-18T21:26:11.2360137Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [###         ] 4216/13791
2026-12-18T21:26:11.2360529Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [###         ] 4284/13791
2026-12-18T21:26:11.2360842Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [###         ] 4352/13791
2026-12-18T21:26:11.2361137Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [###         ] 4420/13791
2026-12-18T21:26:11.2361448Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [###         ] 4488/13791
2026-12-18T21:26:11.2361748Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [###         ] 4556/13791
2026-12-18T21:26:11.2362145Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [####        ] 4624/13791
2026-12-18T21:26:11.2362457Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [####        ] 4692/13791
2026-12-18T21:26:11.2362836Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [####        ] 4760/13791
2026-12-18T21:26:11.2363145Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [####        ] 4828/13791
2026-12-18T21:26:11.2363446Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [####        ] 4896/13791
2026-12-18T21:26:11.2363761Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [####        ] 4964/13791
2026-12-18T21:26:11.2364063Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [####        ] 5032/13791
2026-12-18T21:26:11.2364375Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [####        ] 5100/13791
2026-12-18T21:26:11.2364693Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [####        ] 5168/13791
2026-12-18T21:26:11.2364993Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [####        ] 5236/13791
2026-12-18T21:26:11.2365304Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [####        ] 5304/13791
2026-12-18T21:26:11.2365604Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [####        ] 5372/13791
2026-12-18T21:26:11.2365913Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [####        ] 5440/13791
2026-12-18T21:26:11.2366279Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [####        ] 5508/13791
2026-12-18T21:26:11.2366590Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [####        ] 5576/13791
2026-12-18T21:26:11.2366898Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [####        ] 5644/13791
2026-12-18T21:26:11.2367196Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [####        ] 5712/13791
2026-12-18T21:26:11.2367499Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#####       ] 5780/13791
2026-12-18T21:26:11.2367798Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#####       ] 5848/13791
2026-12-18T21:26:11.2368103Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#####       ] 5916/13791
2026-12-18T21:26:11.2368404Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#####       ] 5984/13791
2026-12-18T21:26:11.2368774Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#####       ] 6052/13791
2026-12-18T21:26:11.2369111Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#####       ] 6120/13791
2026-12-18T21:26:11.2369410Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#####       ] 6188/13791
2026-12-18T21:26:11.2369717Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#####       ] 6256/13791
2026-12-18T21:26:11.2370012Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#####       ] 6324/13791
2026-12-18T21:26:11.2370373Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#####       ] 6392/13791
2026-12-18T21:26:11.2371485Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#####       ] 6460/13791
2026-12-18T21:26:11.2371821Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#####       ] 6528/13791
2026-12-18T21:26:11.2372317Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#####       ] 6596/13791
2026-12-18T21:26:11.2372618Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#####       ] 6664/13791
2026-12-18T21:26:11.2372922Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#####       ] 6732/13791
2026-12-18T21:26:11.2373230Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#####       ] 6800/13791
2026-12-18T21:26:11.2373549Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#####       ] 6868/13791
2026-12-18T21:26:11.2373855Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [######      ] 6936/13791
2026-12-18T21:26:11.2374175Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [######      ] 7004/13791
2026-12-18T21:26:11.2374486Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [######      ] 7072/13791
2026-12-18T21:26:11.2374784Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [######      ] 7140/13791
2026-12-18T21:26:11.2375091Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [######      ] 7208/13791
2026-12-18T21:26:11.2375389Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [######      ] 7276/13791
2026-12-18T21:26:11.2375767Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [######      ] 7344/13791
2026-12-18T21:26:11.2376069Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [######      ] 7412/13791
2026-12-18T21:26:11.2376383Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [######      ] 7480/13791
2026-12-18T21:26:11.2376692Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [######      ] 7548/13791
2026-12-18T21:26:11.2376990Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [######      ] 7616/13791
2026-12-18T21:26:11.2377295Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [######      ] 7684/13791
2026-12-18T21:26:11.2377591Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [######      ] 7752/13791
2026-12-18T21:26:11.2377963Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [######      ] 7820/13791
2026-12-18T21:26:11.2378269Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [######      ] 7888/13791
2026-12-18T21:26:11.2378618Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [######      ] 7956/13791
2026-12-18T21:26:11.2378946Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [######      ] 8024/13791
2026-12-18T21:26:11.2379254Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#######     ] 8092/13791
2026-12-18T21:26:11.2379561Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#######     ] 8160/13791
2026-12-18T21:26:11.2379857Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#######     ] 8228/13791
2026-12-18T21:26:11.2380168Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#######     ] 8296/13791
2026-12-18T21:26:11.2380533Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#######     ] 8364/13791
2026-12-18T21:26:11.2380960Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#######     ] 8432/13791
2026-12-18T21:26:11.2381410Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#######     ] 8500/13791
2026-12-18T21:26:11.2381867Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#######     ] 8568/13791
2026-12-18T21:26:11.2382340Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#######     ] 8636/13791
2026-12-18T21:26:11.2382704Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#######     ] 8704/13791
2026-12-18T21:26:11.2383020Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#######     ] 8772/13791
2026-12-18T21:26:11.2383413Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#######     ] 8840/13791
2026-12-18T21:26:11.2383806Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#######     ] 8908/13791
2026-12-18T21:26:11.2384168Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#######     ] 8976/13791
2026-12-18T21:26:11.2384547Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#######     ] 9044/13791
2026-12-18T21:26:11.2384890Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#######     ] 9112/13791
2026-12-18T21:26:11.2385189Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [#######     ] 9180/13791
2026-12-18T21:26:11.2385644Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [########    ] 9248/13791
2026-12-18T21:26:11.2385957Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [########    ] 9316/13791
2026-12-18T21:26:11.2386271Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [########    ] 9384/13791
2026-12-18T21:26:11.2386579Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [########    ] 9452/13791
2026-12-18T21:26:11.2386888Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [########    ] 9520/13791
2026-12-18T21:26:11.2387196Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [########    ] 9588/13791
2026-12-18T21:26:11.2387496Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [########    ] 9656/13791
2026-12-18T21:26:11.2387810Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [########    ] 9724/13791
2026-12-18T21:26:11.2388114Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [########    ] 9792/13791
2026-12-18T21:26:11.2388554Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [########    ] 9860/13791
2026-12-18T21:26:11.2388877Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [########    ] 9928/13791
2026-12-18T21:26:11.2389293Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPE: [########    ] 9996/13791
2026-12-18T21:26:11.2389606Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [########    ] 10064/13791
2026-12-18T21:26:11.2389913Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [########    ] 10132/13791
2026-12-18T21:26:11.2390236Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [########    ] 10200/13791
2026-12-18T21:26:11.2390669Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [########    ] 10268/13791
2026-12-18T21:26:11.2390978Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [########    ] 10336/13791
2026-12-18T21:26:11.2391279Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [#########   ] 10404/13791
2026-12-18T21:26:11.2391588Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [#########   ] 10472/13791
2026-12-18T21:26:11.2391955Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [#########   ] 10540/13791
2026-12-18T21:26:11.2392274Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [#########   ] 10608/13791
2026-12-18T21:26:11.2392587Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [#########   ] 10676/13791
2026-12-18T21:26:11.2392889Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [#########   ] 10744/13791
2026-12-18T21:26:11.2393197Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [#########   ] 10812/13791
2026-12-18T21:26:11.2393495Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [#########   ] 10880/13791
2026-12-18T21:26:11.2393803Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [#########   ] 10948/13791
2026-12-18T21:26:11.2394106Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [#########   ] 11016/13791
2026-12-18T21:26:11.2394478Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [#########   ] 11084/13791
2026-12-18T21:26:11.2394795Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [#########   ] 11152/13791
2026-12-18T21:26:11.2395098Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [#########   ] 11220/13791
2026-12-18T21:26:11.2395412Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [#########   ] 11288/13791
2026-12-18T21:26:11.2395720Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [#########   ] 11356/13791
2026-12-18T21:26:11.2396033Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [#########   ] 11424/13791
2026-12-18T21:26:11.2396343Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [#########   ] 11492/13791
2026-12-18T21:26:11.2396645Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [##########  ] 11560/13791
2026-12-18T21:26:11.2396956Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [##########  ] 11628/13791
2026-12-18T21:26:11.2397259Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [##########  ] 11696/13791
2026-12-18T21:26:11.2398132Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [##########  ] 11764/13791
2026-12-18T21:26:11.2398512Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [##########  ] 11832/13791
2026-12-18T21:26:11.2398829Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [##########  ] 11900/13791
2026-12-18T21:26:11.2399147Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [##########  ] 11968/13791
2026-12-18T21:26:11.2399449Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [##########  ] 12036/13791
2026-12-18T21:26:11.2399864Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [##########  ] 12104/13791
2026-12-18T21:26:11.2400232Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [##########  ] 12172/13791
2026-12-18T21:26:11.2400656Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [##########  ] 12240/13791
2026-12-18T21:26:11.2400955Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [##########  ] 12308/13791
2026-12-18T21:26:11.2401263Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [##########  ] 12376/13791
2026-12-18T21:26:11.2401572Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [##########  ] 12444/13791
2026-12-18T21:26:11.2401866Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [##########  ] 12512/13791
2026-12-18T21:26:11.2402266Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [##########  ] 12580/13791
2026-12-18T21:26:11.2402564Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [########### ] 12648/13791
2026-12-18T21:26:11.2402930Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [########### ] 12716/13791
2026-12-18T21:26:11.2403282Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [########### ] 12784/13791
2026-12-18T21:26:11.2403591Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [########### ] 12852/13791
2026-12-18T21:26:11.2404080Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [########### ] 12920/13791
2026-12-18T21:26:11.2404388Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [########### ] 12988/13791
2026-12-18T21:26:11.2404698Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [########### ] 13056/13791
2026-12-18T21:26:11.2405031Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [########### ] 13124/13791
2026-12-18T21:26:11.2405339Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [########### ] 13192/13791
2026-12-18T21:26:11.2405634Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [########### ] 13260/13791
2026-12-18T21:26:11.2405943Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [########### ] 13328/13791
2026-12-18T21:26:11.2406240Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [########### ] 13396/13791
2026-12-18T21:26:11.2406547Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [########### ] 13464/13791
2026-12-18T21:26:11.2406850Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [########### ] 13532/13791
2026-12-18T21:26:11.2407148Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [########### ] 13600/13791
2026-12-18T21:26:11.2407457Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [########### ] 13668/13791
2026-12-18T21:26:11.2407754Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EP: [########### ] 13736/13791
2026-12-18T21:26:11.2408072Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPEL_REDHAT_7_-_Ev 13791/13791
2026-12-18T21:26:11.8024509Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_OCS_OCS_-_I: [#####           ] 1/3
2026-12-18T21:26:11.8025473Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_OCS_OCS_-_I: [##########      ] 2/3
2026-12-18T21:26:11.8025863Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_OCS_OCS_-_Instaladores_Redhat_7 3/3
2026-12-18T21:26:11.9377841Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [               ] 1/217
2026-12-18T21:26:11.9378487Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [               ] 2/217
2026-12-18T21:26:11.9380908Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [               ] 3/217
2026-12-18T21:26:11.9381275Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [               ] 4/217
2026-12-18T21:26:11.9381607Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [               ] 5/217
2026-12-18T21:26:11.9382118Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [               ] 6/217
2026-12-18T21:26:11.9382444Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [               ] 7/217
2026-12-18T21:26:11.9382769Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [               ] 8/217
2026-12-18T21:26:11.9383075Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [               ] 9/217
2026-12-18T21:26:11.9383407Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [              ] 10/217
2026-12-18T21:26:11.9384189Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [              ] 11/217
2026-12-18T21:26:11.9384525Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [              ] 12/217
2026-12-18T21:26:11.9384866Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [              ] 13/217
2026-12-18T21:26:11.9385177Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [              ] 14/217
2026-12-18T21:26:11.9385497Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [              ] 15/217
2026-12-18T21:26:11.9385806Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [#             ] 16/217
2026-12-18T21:26:11.9386258Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [#             ] 17/217
2026-12-18T21:26:11.9386563Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [#             ] 18/217
2026-12-18T21:26:11.9386868Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [#             ] 19/217
2026-12-18T21:26:11.9387171Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [#             ] 20/217
2026-12-18T21:26:11.9388448Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [#             ] 21/217
2026-12-18T21:26:11.9388947Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [#             ] 22/217
2026-12-18T21:26:11.9389269Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [#             ] 23/217
2026-12-18T21:26:11.9389585Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [#             ] 24/217
2026-12-18T21:26:11.9389890Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [#             ] 25/217
2026-12-18T21:26:11.9390396Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [#             ] 26/217
2026-12-18T21:26:11.9390837Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [#             ] 27/217
2026-12-18T21:26:11.9391293Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [#             ] 28/217
2026-12-18T21:26:11.9391596Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [#             ] 29/217
2026-12-18T21:26:11.9391986Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [#             ] 30/217
2026-12-18T21:26:11.9392317Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [##            ] 31/217
2026-12-18T21:26:11.9392619Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [##            ] 32/217
2026-12-18T21:26:11.9392937Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [##            ] 33/217
2026-12-18T21:26:11.9393245Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [##            ] 34/217
2026-12-18T21:26:11.9393560Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [##            ] 35/217
2026-12-18T21:26:11.9393863Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [##            ] 36/217
2026-12-18T21:26:11.9394177Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [##            ] 37/217
2026-12-18T21:26:11.9394575Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [##            ] 38/217
2026-12-18T21:26:11.9395609Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [##            ] 39/217
2026-12-18T21:26:11.9395999Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [##            ] 40/217
2026-12-18T21:26:11.9396300Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [##            ] 41/217
2026-12-18T21:26:11.9396614Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [##            ] 42/217
2026-12-18T21:26:11.9396913Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [##            ] 43/217
2026-12-18T21:26:11.9397705Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [##            ] 44/217
2026-12-18T21:26:11.9398054Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [##            ] 45/217
2026-12-18T21:26:11.9398363Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [##            ] 46/217
2026-12-18T21:26:11.9398668Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [###           ] 47/217
2026-12-18T21:26:11.9398963Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [###           ] 48/217
2026-12-18T21:26:11.9399269Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [###           ] 49/217
2026-12-18T21:26:11.9399566Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [###           ] 50/217
2026-12-18T21:26:11.9399878Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [###           ] 51/217
2026-12-18T21:26:11.9400228Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [###           ] 52/217
2026-12-18T21:26:11.9400534Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [###           ] 53/217
2026-12-18T21:26:11.9400998Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [###           ] 54/217
2026-12-18T21:26:11.9401300Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [###           ] 55/217
2026-12-18T21:26:11.9401611Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [###           ] 56/217
2026-12-18T21:26:11.9401982Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [###           ] 57/217
2026-12-18T21:26:11.9402316Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [###           ] 58/217
2026-12-18T21:26:11.9402613Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [###           ] 59/217
2026-12-18T21:26:11.9402922Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [###           ] 60/217
2026-12-18T21:26:11.9403229Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [###           ] 61/217
2026-12-18T21:26:11.9403525Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [####          ] 62/217
2026-12-18T21:26:11.9403831Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [####          ] 63/217
2026-12-18T21:26:11.9404126Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [####          ] 64/217
2026-12-18T21:26:11.9404518Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [####          ] 65/217
2026-12-18T21:26:11.9404824Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [####          ] 66/217
2026-12-18T21:26:11.9405888Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [####          ] 67/217
2026-12-18T21:26:11.9406223Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [####          ] 68/217
2026-12-18T21:26:11.9406519Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [####          ] 69/217
2026-12-18T21:26:11.9406827Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [####          ] 70/217
2026-12-18T21:26:11.9407127Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [####          ] 71/217
2026-12-18T21:26:11.9407442Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [####          ] 72/217
2026-12-18T21:26:11.9407742Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [####          ] 73/217
2026-12-18T21:26:11.9408105Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [####          ] 74/217
2026-12-18T21:26:11.9408416Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [####          ] 75/217
2026-12-18T21:26:11.9408706Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [####          ] 76/217
2026-12-18T21:26:11.9409010Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [####          ] 77/217
2026-12-18T21:26:11.9409307Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [#####         ] 78/217
2026-12-18T21:26:11.9409610Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [#####         ] 79/217
2026-12-18T21:26:11.9409977Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [#####         ] 80/217
2026-12-18T21:26:11.9410391Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [#####         ] 81/217
2026-12-18T21:26:11.9410700Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [#####         ] 82/217
2026-12-18T21:26:11.9410996Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [#####         ] 83/217
2026-12-18T21:26:11.9411359Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [#####         ] 84/217
2026-12-18T21:26:11.9411655Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [#####         ] 85/217
2026-12-18T21:26:11.9412041Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [#####         ] 86/217
2026-12-18T21:26:11.9412350Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [#####         ] 87/217
2026-12-18T21:26:11.9412654Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [#####         ] 88/217
2026-12-18T21:26:11.9412955Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [#####         ] 89/217
2026-12-18T21:26:11.9413249Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [#####         ] 90/217
2026-12-18T21:26:11.9413552Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [#####         ] 91/217
2026-12-18T21:26:11.9413926Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [#####         ] 92/217
2026-12-18T21:26:11.9414231Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [######        ] 93/217
2026-12-18T21:26:11.9414530Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [######        ] 94/217
2026-12-18T21:26:11.9414838Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [######        ] 95/217
2026-12-18T21:26:11.9415149Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [######        ] 96/217
2026-12-18T21:26:11.9415450Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [######        ] 97/217
2026-12-18T21:26:11.9415759Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [######        ] 98/217
2026-12-18T21:26:11.9416058Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pup: [######        ] 99/217
2026-12-18T21:26:11.9416363Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [######        ] 100/217
2026-12-18T21:26:11.9416671Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [######        ] 101/217
2026-12-18T21:26:11.9416986Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [######        ] 102/217
2026-12-18T21:26:11.9417292Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [######        ] 103/217
2026-12-18T21:26:11.9417602Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [######        ] 104/217
2026-12-18T21:26:11.9417912Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [######        ] 105/217
2026-12-18T21:26:11.9418284Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [######        ] 106/217
2026-12-18T21:26:11.9418598Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [######        ] 107/217
2026-12-18T21:26:11.9418975Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [######        ] 108/217
2026-12-18T21:26:11.9419287Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [#######       ] 109/217
2026-12-18T21:26:11.9419585Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [#######       ] 110/217
2026-12-18T21:26:11.9419891Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [#######       ] 111/217
2026-12-18T21:26:11.9420196Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [#######       ] 112/217
2026-12-18T21:26:11.9420496Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [#######       ] 113/217
2026-12-18T21:26:11.9420807Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [#######       ] 114/217
2026-12-18T21:26:11.9421108Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [#######       ] 115/217
2026-12-18T21:26:11.9421474Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [#######       ] 116/217
2026-12-18T21:26:11.9421778Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [#######       ] 117/217
2026-12-18T21:26:11.9422161Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [#######       ] 118/217
2026-12-18T21:26:11.9422543Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [#######       ] 119/217
2026-12-18T21:26:11.9422838Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [#######       ] 120/217
2026-12-18T21:26:11.9423145Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [#######       ] 121/217
2026-12-18T21:26:11.9423437Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [#######       ] 122/217
2026-12-18T21:26:11.9423742Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [#######       ] 123/217
2026-12-18T21:26:11.9424034Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [########      ] 124/217
2026-12-18T21:26:11.9424340Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [########      ] 125/217
2026-12-18T21:26:11.9424645Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [########      ] 126/217
2026-12-18T21:26:11.9424939Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [########      ] 127/217
2026-12-18T21:26:11.9425247Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [########      ] 128/217
2026-12-18T21:26:11.9425544Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [########      ] 129/217
2026-12-18T21:26:11.9425851Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [########      ] 130/217
2026-12-18T21:26:11.9426146Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [########      ] 131/217
2026-12-18T21:26:11.9426449Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [########      ] 132/217
2026-12-18T21:26:11.9426751Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [########      ] 133/217
2026-12-18T21:26:11.9427042Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [########      ] 134/217
2026-12-18T21:26:11.9427424Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [########      ] 135/217
2026-12-18T21:26:11.9427724Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [########      ] 136/217
2026-12-18T21:26:11.9428032Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [########      ] 137/217
2026-12-18T21:26:11.9428328Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [########      ] 138/217
2026-12-18T21:26:11.9428631Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [########      ] 139/217
2026-12-18T21:26:11.9428940Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [#########     ] 140/217
2026-12-18T21:26:11.9429235Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [#########     ] 141/217
2026-12-18T21:26:11.9429542Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [#########     ] 142/217
2026-12-18T21:26:11.9429840Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [#########     ] 143/217
2026-12-18T21:26:11.9430145Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [#########     ] 144/217
2026-12-18T21:26:11.9430440Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [#########     ] 145/217
2026-12-18T21:26:11.9430815Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [#########     ] 146/217
2026-12-18T21:26:11.9431194Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [#########     ] 147/217
2026-12-18T21:26:11.9431544Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [#########     ] 148/217
2026-12-18T21:26:11.9431857Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [#########     ] 149/217
2026-12-18T21:26:11.9432234Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [#########     ] 150/217
2026-12-18T21:26:11.9432541Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [#########     ] 151/217
2026-12-18T21:26:11.9432839Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [#########     ] 152/217
2026-12-18T21:26:11.9433180Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [#########     ] 153/217
2026-12-18T21:26:11.9433506Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [#########     ] 154/217
2026-12-18T21:26:11.9433811Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [##########    ] 155/217
2026-12-18T21:26:11.9434125Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [##########    ] 156/217
2026-12-18T21:26:11.9434421Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [##########    ] 157/217
2026-12-18T21:26:11.9434771Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [##########    ] 158/217
2026-12-18T21:26:11.9435122Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [##########    ] 159/217
2026-12-18T21:26:11.9435471Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [##########    ] 160/217
2026-12-18T21:26:11.9435786Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [##########    ] 161/217
2026-12-18T21:26:11.9436183Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [##########    ] 162/217
2026-12-18T21:26:11.9436489Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [##########    ] 163/217
2026-12-18T21:26:11.9436787Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [##########    ] 164/217
2026-12-18T21:26:11.9437093Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [##########    ] 165/217
2026-12-18T21:26:11.9437390Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [##########    ] 166/217
2026-12-18T21:26:11.9437699Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [##########    ] 167/217
2026-12-18T21:26:11.9437993Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [##########    ] 168/217
2026-12-18T21:26:11.9438305Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [##########    ] 169/217
2026-12-18T21:26:11.9440120Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [##########    ] 170/217
2026-12-18T21:26:11.9440905Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [###########   ] 171/217
2026-12-18T21:26:11.9441268Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [###########   ] 172/217
2026-12-18T21:26:11.9441599Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [###########   ] 173/217
2026-12-18T21:26:11.9442629Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [###########   ] 174/217
2026-12-18T21:26:11.9442952Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [###########   ] 175/217
2026-12-18T21:26:11.9444028Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [###########   ] 176/217
2026-12-18T21:26:11.9444369Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [###########   ] 177/217
2026-12-18T21:26:11.9444683Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [###########   ] 178/217
2026-12-18T21:26:11.9445021Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [###########   ] 179/217
2026-12-18T21:26:11.9445513Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [###########   ] 180/217
2026-12-18T21:26:11.9445899Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [###########   ] 181/217
2026-12-18T21:26:11.9446212Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [###########   ] 182/217
2026-12-18T21:26:11.9446550Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [###########   ] 183/217
2026-12-18T21:26:11.9446933Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [###########   ] 184/217
2026-12-18T21:26:11.9447245Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [###########   ] 185/217
2026-12-18T21:26:11.9447563Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [############  ] 186/217
2026-12-18T21:26:11.9447936Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [############  ] 187/217
2026-12-18T21:26:11.9448253Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [############  ] 188/217
2026-12-18T21:26:11.9448761Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [############  ] 189/217
2026-12-18T21:26:11.9449080Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [############  ] 190/217
2026-12-18T21:26:11.9449412Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [############  ] 191/217
2026-12-18T21:26:11.9449741Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [############  ] 192/217
2026-12-18T21:26:11.9450170Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [############  ] 193/217
2026-12-18T21:26:11.9450478Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [############  ] 194/217
2026-12-18T21:26:11.9450793Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [############  ] 195/217
2026-12-18T21:26:11.9451098Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [############  ] 196/217
2026-12-18T21:26:11.9451540Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [############  ] 197/217
2026-12-18T21:26:11.9452094Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [############  ] 198/217
2026-12-18T21:26:11.9452602Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [############  ] 199/217
2026-12-18T21:26:11.9495086Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [############  ] 200/217
2026-12-18T21:26:11.9496065Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [############  ] 201/217
2026-12-18T21:26:11.9496478Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [############# ] 202/217
2026-12-18T21:26:11.9496888Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [############# ] 203/217
2026-12-18T21:26:11.9497233Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [############# ] 204/217
2026-12-18T21:26:11.9497554Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [############# ] 205/217
2026-12-18T21:26:11.9497870Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [############# ] 206/217
2026-12-18T21:26:11.9498196Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [############# ] 207/217
2026-12-18T21:26:11.9498544Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [############# ] 208/217
2026-12-18T21:26:11.9499024Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [############# ] 209/217
2026-12-18T21:26:11.9499478Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [############# ] 210/217
2026-12-18T21:26:11.9499804Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [############# ] 211/217
2026-12-18T21:26:11.9500108Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [############# ] 212/217
2026-12-18T21:26:11.9500422Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [############# ] 213/217
2026-12-18T21:26:11.9500739Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [############# ] 214/217
2026-12-18T21:26:11.9501041Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [############# ] 215/217
2026-12-18T21:26:11.9501520Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Pu: [############# ] 216/217
2026-12-18T21:26:11.9502057Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Puppet_REDHAT_7      217/217
2026-12-18T21:26:12.1180879Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [               ] 1/296
2026-12-18T21:26:12.1181316Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [               ] 2/296
2026-12-18T21:26:12.1181703Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [               ] 3/296
2026-12-18T21:26:12.1182266Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [               ] 4/296
2026-12-18T21:26:12.1182624Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [               ] 5/296
2026-12-18T21:26:12.1183027Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [               ] 6/296
2026-12-18T21:26:12.1183479Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [               ] 7/296
2026-12-18T21:26:12.1183834Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [               ] 8/296
2026-12-18T21:26:12.1184139Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [               ] 9/296
2026-12-18T21:26:12.1184473Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [              ] 10/296
2026-12-18T21:26:12.1185213Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [              ] 11/296
2026-12-18T21:26:12.1185520Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [              ] 12/296
2026-12-18T21:26:12.1185848Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [              ] 13/296
2026-12-18T21:26:12.1186157Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [              ] 14/296
2026-12-18T21:26:12.1186492Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [              ] 15/296
2026-12-18T21:26:12.1186798Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [              ] 16/296
2026-12-18T21:26:12.1187110Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [              ] 17/296
2026-12-18T21:26:12.1187428Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [              ] 18/296
2026-12-18T21:26:12.1187739Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [              ] 19/296
2026-12-18T21:26:12.1188167Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [              ] 20/296
2026-12-18T21:26:12.1188647Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [              ] 21/296
2026-12-18T21:26:12.1189060Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 22/296
2026-12-18T21:26:12.1189457Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 23/296
2026-12-18T21:26:12.1189779Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 24/296
2026-12-18T21:26:12.1190108Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 25/296
2026-12-18T21:26:12.1190546Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 26/296
2026-12-18T21:26:12.1190867Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 27/296
2026-12-18T21:26:12.1191172Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 28/296
2026-12-18T21:26:12.1191493Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 29/296
2026-12-18T21:26:12.1191798Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 30/296
2026-12-18T21:26:12.1192206Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 31/296
2026-12-18T21:26:12.1192523Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 32/296
2026-12-18T21:26:12.1192828Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 33/296
2026-12-18T21:26:12.1193277Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 34/296
2026-12-18T21:26:12.1193625Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 35/296
2026-12-18T21:26:12.1194922Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 36/296
2026-12-18T21:26:12.1195319Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 37/296
2026-12-18T21:26:12.1195762Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 38/296
2026-12-18T21:26:12.1196078Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 39/296
2026-12-18T21:26:12.1196523Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 40/296
2026-12-18T21:26:12.1196887Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 41/296
2026-12-18T21:26:12.1197190Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 42/296
2026-12-18T21:26:12.1197499Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [##            ] 43/296
2026-12-18T21:26:12.1197931Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [##            ] 44/296
2026-12-18T21:26:12.1198298Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [##            ] 45/296
2026-12-18T21:26:12.1198659Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [##            ] 46/296
2026-12-18T21:26:12.1198965Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [##            ] 47/296
2026-12-18T21:26:12.1199346Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [##            ] 48/296
2026-12-18T21:26:12.1199719Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [##            ] 49/296
2026-12-18T21:26:12.1200036Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [##            ] 50/296
2026-12-18T21:26:12.1200334Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [##            ] 51/296
2026-12-18T21:26:12.1200645Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [##            ] 52/296
2026-12-18T21:26:12.1200951Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [##            ] 53/296
2026-12-18T21:26:12.1201495Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [##            ] 54/296
2026-12-18T21:26:12.1201812Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [##            ] 55/296
2026-12-18T21:26:12.1202205Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [##            ] 56/296
2026-12-18T21:26:12.1202517Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [##            ] 57/296
2026-12-18T21:26:12.1202821Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [##            ] 58/296
2026-12-18T21:26:12.1203129Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [##            ] 59/296
2026-12-18T21:26:12.1203425Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [##            ] 60/296
2026-12-18T21:26:12.1203731Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [##            ] 61/296
2026-12-18T21:26:12.1204034Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [##            ] 62/296
2026-12-18T21:26:12.1204333Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [##            ] 63/296
2026-12-18T21:26:12.1204643Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [###           ] 64/296
2026-12-18T21:26:12.1205033Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [###           ] 65/296
2026-12-18T21:26:12.1205348Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [###           ] 66/296
2026-12-18T21:26:12.1205646Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [###           ] 67/296
2026-12-18T21:26:12.1205953Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [###           ] 68/296
2026-12-18T21:26:12.1206253Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [###           ] 69/296
2026-12-18T21:26:12.1206543Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [###           ] 70/296
2026-12-18T21:26:12.1206963Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [###           ] 71/296
2026-12-18T21:26:12.1207335Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [###           ] 72/296
2026-12-18T21:26:12.1207700Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [###           ] 73/296
2026-12-18T21:26:12.1208059Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [###           ] 74/296
2026-12-18T21:26:12.1208476Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [###           ] 75/296
2026-12-18T21:26:12.1208846Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [###           ] 76/296
2026-12-18T21:26:12.1209221Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [###           ] 77/296
2026-12-18T21:26:12.1209530Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [###           ] 78/296
2026-12-18T21:26:12.1209826Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [###           ] 79/296
2026-12-18T21:26:12.1210130Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [###           ] 80/296
2026-12-18T21:26:12.1210526Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [###           ] 81/296
2026-12-18T21:26:12.1210832Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [###           ] 82/296
2026-12-18T21:26:12.1211137Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [###           ] 83/296
2026-12-18T21:26:12.1211430Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [###           ] 84/296
2026-12-18T21:26:12.1211741Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [####          ] 85/296
2026-12-18T21:26:12.1212120Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [####          ] 86/296
2026-12-18T21:26:12.1212439Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [####          ] 87/296
2026-12-18T21:26:12.1212741Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [####          ] 88/296
2026-12-18T21:26:12.1213049Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [####          ] 89/296
2026-12-18T21:26:12.1214063Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [####          ] 90/296
2026-12-18T21:26:12.1214373Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [####          ] 91/296
2026-12-18T21:26:12.1214907Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [####          ] 92/296
2026-12-18T21:26:12.1215206Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [####          ] 93/296
2026-12-18T21:26:12.1215518Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [####          ] 94/296
2026-12-18T21:26:12.1215812Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [####          ] 95/296
2026-12-18T21:26:12.1216117Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [####          ] 96/296
2026-12-18T21:26:12.1216421Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [####          ] 97/296
2026-12-18T21:26:12.1216717Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [####          ] 98/296
2026-12-18T21:26:12.1217027Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [####          ] 99/296
2026-12-18T21:26:12.1217323Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [####          ] 100/296
2026-12-18T21:26:12.1217636Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [####          ] 101/296
2026-12-18T21:26:12.1217941Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [####          ] 102/296
2026-12-18T21:26:12.1218256Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [####          ] 103/296
2026-12-18T21:26:12.1218650Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [####          ] 104/296
2026-12-18T21:26:12.1219687Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [####          ] 105/296
2026-12-18T21:26:12.1220010Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 106/296
2026-12-18T21:26:12.1220310Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 107/296
2026-12-18T21:26:12.1220743Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 108/296
2026-12-18T21:26:12.1221043Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 109/296
2026-12-18T21:26:12.1221350Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 110/296
2026-12-18T21:26:12.1221767Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 111/296
2026-12-18T21:26:12.1222217Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 112/296
2026-12-18T21:26:12.1222534Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 113/296
2026-12-18T21:26:12.1223434Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 114/296
2026-12-18T21:26:12.1223763Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 115/296
2026-12-18T21:26:12.1224167Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 116/296
2026-12-18T21:26:12.1224553Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 117/296
2026-12-18T21:26:12.1224851Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 118/296
2026-12-18T21:26:12.1225400Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 119/296
2026-12-18T21:26:12.1225720Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 120/296
2026-12-18T21:26:12.1226075Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 121/296
2026-12-18T21:26:12.1226432Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 122/296
2026-12-18T21:26:12.1226846Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 123/296
2026-12-18T21:26:12.1227172Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 124/296
2026-12-18T21:26:12.1227467Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 125/296
2026-12-18T21:26:12.1227852Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 126/296
2026-12-18T21:26:12.1228166Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 127/296
2026-12-18T21:26:12.1228467Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 128/296
2026-12-18T21:26:12.1228779Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 129/296
2026-12-18T21:26:12.1229074Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 130/296
2026-12-18T21:26:12.1229381Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 131/296
2026-12-18T21:26:12.1229675Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 132/296
2026-12-18T21:26:12.1229985Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 133/296
2026-12-18T21:26:12.1230289Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 134/296
2026-12-18T21:26:12.1230683Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 135/296
2026-12-18T21:26:12.1230995Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 136/296
2026-12-18T21:26:12.1231288Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 137/296
2026-12-18T21:26:12.1231592Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 138/296
2026-12-18T21:26:12.1231886Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 139/296
2026-12-18T21:26:12.1232339Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 140/296
2026-12-18T21:26:12.1232779Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 141/296
2026-12-18T21:26:12.1233088Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 142/296
2026-12-18T21:26:12.1233448Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 143/296
2026-12-18T21:26:12.1233815Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 144/296
2026-12-18T21:26:12.1234122Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 145/296
2026-12-18T21:26:12.1234417Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 146/296
2026-12-18T21:26:12.1234813Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 147/296
2026-12-18T21:26:12.1235121Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 148/296
2026-12-18T21:26:12.1235416Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 149/296
2026-12-18T21:26:12.1235719Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 150/296
2026-12-18T21:26:12.1236044Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 151/296
2026-12-18T21:26:12.1236489Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 152/296
2026-12-18T21:26:12.1236789Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 153/296
2026-12-18T21:26:12.1237088Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 154/296
2026-12-18T21:26:12.1237391Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 155/296
2026-12-18T21:26:12.1237686Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 156/296
2026-12-18T21:26:12.1237993Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 157/296
2026-12-18T21:26:12.1238285Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 158/296
2026-12-18T21:26:12.1238587Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 159/296
2026-12-18T21:26:12.1238883Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 160/296
2026-12-18T21:26:12.1239183Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 161/296
2026-12-18T21:26:12.1239592Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 162/296
2026-12-18T21:26:12.1239896Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 163/296
2026-12-18T21:26:12.1240207Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 164/296
2026-12-18T21:26:12.1240507Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 165/296
2026-12-18T21:26:12.1240890Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 166/296
2026-12-18T21:26:12.1241198Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 167/296
2026-12-18T21:26:12.1241504Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 168/296
2026-12-18T21:26:12.1241807Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 169/296
2026-12-18T21:26:12.1242196Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 170/296
2026-12-18T21:26:12.1242504Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 171/296
2026-12-18T21:26:12.1242800Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 172/296
2026-12-18T21:26:12.1243112Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 173/296
2026-12-18T21:26:12.1243492Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 174/296
2026-12-18T21:26:12.1243795Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 175/296
2026-12-18T21:26:12.1244190Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 176/296
2026-12-18T21:26:12.1244567Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 177/296
2026-12-18T21:26:12.1244876Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 178/296
2026-12-18T21:26:12.1245174Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 179/296
2026-12-18T21:26:12.1245482Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 180/296
2026-12-18T21:26:12.1245854Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 181/296
2026-12-18T21:26:12.1246172Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 182/296
2026-12-18T21:26:12.1246463Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 183/296
2026-12-18T21:26:12.1246765Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 184/296
2026-12-18T21:26:12.1247172Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 185/296
2026-12-18T21:26:12.1247527Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 186/296
2026-12-18T21:26:12.1247843Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 187/296
2026-12-18T21:26:12.1248139Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 188/296
2026-12-18T21:26:12.1248573Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 189/296
2026-12-18T21:26:12.1248874Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 190/296
2026-12-18T21:26:12.1249178Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 191/296
2026-12-18T21:26:12.1249490Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 192/296
2026-12-18T21:26:12.1249844Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 193/296
2026-12-18T21:26:12.1251307Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 194/296
2026-12-18T21:26:12.1252475Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 195/296
2026-12-18T21:26:12.1253038Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 196/296
2026-12-18T21:26:12.1253547Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 197/296
2026-12-18T21:26:12.1254081Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 198/296
2026-12-18T21:26:12.1254596Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 199/296
2026-12-18T21:26:12.1255123Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 200/296
2026-12-18T21:26:12.1256092Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 201/296
2026-12-18T21:26:12.1256570Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 202/296
2026-12-18T21:26:12.1257086Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 203/296
2026-12-18T21:26:12.1257555Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 204/296
2026-12-18T21:26:12.1258026Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 205/296
2026-12-18T21:26:12.1258518Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 206/296
2026-12-18T21:26:12.1258980Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 207/296
2026-12-18T21:26:12.1259472Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 208/296
2026-12-18T21:26:12.1260758Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 209/296
2026-12-18T21:26:12.1261277Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 210/296
2026-12-18T21:26:12.1261747Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 211/296
2026-12-18T21:26:12.1262484Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 212/296
2026-12-18T21:26:12.1262965Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 213/296
2026-12-18T21:26:12.1263431Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 214/296
2026-12-18T21:26:12.1263910Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 215/296
2026-12-18T21:26:12.1264685Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 216/296
2026-12-18T21:26:12.1265153Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 217/296
2026-12-18T21:26:12.1265607Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 218/296
2026-12-18T21:26:12.1266834Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 219/296
2026-12-18T21:26:12.1267328Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 220/296
2026-12-18T21:26:12.1267795Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 221/296
2026-12-18T21:26:12.1268266Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 222/296
2026-12-18T21:26:12.1268728Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 223/296
2026-12-18T21:26:12.1269199Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 224/296
2026-12-18T21:26:12.1269650Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 225/296
2026-12-18T21:26:12.1270125Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 226/296
2026-12-18T21:26:12.1270583Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 227/296
2026-12-18T21:26:12.1271232Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 228/296
2026-12-18T21:26:12.1271709Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 229/296
2026-12-18T21:26:12.1272279Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 230/296
2026-12-18T21:26:12.1272763Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 231/296
2026-12-18T21:26:12.1273213Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 232/296
2026-12-18T21:26:12.1273668Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 233/296
2026-12-18T21:26:12.1274139Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 234/296
2026-12-18T21:26:12.1274608Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 235/296
2026-12-18T21:26:12.1275118Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 236/296
2026-12-18T21:26:12.1275574Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 237/296
2026-12-18T21:26:12.1276043Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 238/296
2026-12-18T21:26:12.1276501Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 239/296
2026-12-18T21:26:12.1276980Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 240/296
2026-12-18T21:26:12.1277447Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 241/296
2026-12-18T21:26:12.1277938Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 242/296
2026-12-18T21:26:12.1278626Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 243/296
2026-12-18T21:26:12.1279083Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 244/296
2026-12-18T21:26:12.1279561Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 245/296
2026-12-18T21:26:12.1280013Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 246/296
2026-12-18T21:26:12.1280486Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 247/296
2026-12-18T21:26:12.1280940Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 248/296
2026-12-18T21:26:12.1281407Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 249/296
2026-12-18T21:26:12.1281873Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 250/296
2026-12-18T21:26:12.1282465Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 251/296
2026-12-18T21:26:12.1282919Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 252/296
2026-12-18T21:26:12.1283378Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 253/296
2026-12-18T21:26:12.1283848Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 254/296
2026-12-18T21:26:12.1284496Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 255/296
2026-12-18T21:26:12.1284974Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 256/296
2026-12-18T21:26:12.1285446Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 257/296
2026-12-18T21:26:12.1285896Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 258/296
2026-12-18T21:26:12.1286338Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 259/296
2026-12-18T21:26:12.1286899Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 260/296
2026-12-18T21:26:12.1287412Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 261/296
2026-12-18T21:26:12.1287908Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 262/296
2026-12-18T21:26:12.1288583Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 263/296
2026-12-18T21:26:12.1289144Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 264/296
2026-12-18T21:26:12.1289616Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 265/296
2026-12-18T21:26:12.1290092Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 266/296
2026-12-18T21:26:12.1290546Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 267/296
2026-12-18T21:26:12.1291005Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 268/296
2026-12-18T21:26:12.1291481Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 269/296
2026-12-18T21:26:12.1292247Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 270/296
2026-12-18T21:26:12.1292930Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 271/296
2026-12-18T21:26:12.1293400Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 272/296
2026-12-18T21:26:12.1293880Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 273/296
2026-12-18T21:26:12.1294344Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 274/296
2026-12-18T21:26:12.1294825Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 275/296
2026-12-18T21:26:12.1295289Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 276/296
2026-12-18T21:26:12.1295769Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 277/296
2026-12-18T21:26:12.1296251Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 278/296
2026-12-18T21:26:12.1296712Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 279/296
2026-12-18T21:26:12.1297167Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 280/296
2026-12-18T21:26:12.1297619Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 281/296
2026-12-18T21:26:12.1298252Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 282/296
2026-12-18T21:26:12.1298711Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 283/296
2026-12-18T21:26:12.1299182Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 284/296
2026-12-18T21:26:12.1299652Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 285/296
2026-12-18T21:26:12.1300098Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 286/296
2026-12-18T21:26:12.1300553Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 287/296
2026-12-18T21:26:12.1300994Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 288/296
2026-12-18T21:26:12.1301467Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 289/296
2026-12-18T21:26:12.1302003Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 290/296
2026-12-18T21:26:12.1302481Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 291/296
2026-12-18T21:26:12.1302937Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 292/296
2026-12-18T21:26:12.1303389Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 293/296
2026-12-18T21:26:12.1303842Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 294/296
2026-12-18T21:26:12.1304287Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 295/296
2026-12-18T21:26:12.1304764Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zabbix_6_4_REDHAT_7  296/296
2026-12-18T21:26:12.2709203Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [               ] 1/697
2026-12-18T21:26:12.2710189Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [               ] 3/697
2026-12-18T21:26:12.2710576Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [               ] 6/697
2026-12-18T21:26:12.2710897Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [               ] 9/697
2026-12-18T21:26:12.2711248Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [              ] 12/697
2026-12-18T21:26:12.2711570Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [              ] 15/697
2026-12-18T21:26:12.2712000Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [              ] 18/697
2026-12-18T21:26:12.2712327Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [              ] 21/697
2026-12-18T21:26:12.2712652Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [              ] 24/697
2026-12-18T21:26:12.2712995Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [              ] 27/697
2026-12-18T21:26:12.2713314Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [              ] 30/697
2026-12-18T21:26:12.2713788Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [              ] 33/697
2026-12-18T21:26:12.2714273Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [              ] 36/697
2026-12-18T21:26:12.2714608Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [              ] 39/697
2026-12-18T21:26:12.2714927Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [              ] 42/697
2026-12-18T21:26:12.2715247Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [              ] 45/697
2026-12-18T21:26:12.2715572Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [              ] 48/697
2026-12-18T21:26:12.2715877Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 51/697
2026-12-18T21:26:12.2716192Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 54/697
2026-12-18T21:26:12.2716492Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 57/697
2026-12-18T21:26:12.2716813Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 60/697
2026-12-18T21:26:12.2717808Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 63/697
2026-12-18T21:26:12.2718140Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 66/697
2026-12-18T21:26:12.2718448Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 69/697
2026-12-18T21:26:12.2719313Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 72/697
2026-12-18T21:26:12.2719627Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 75/697
2026-12-18T21:26:12.2719948Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 78/697
2026-12-18T21:26:12.2720248Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 81/697
2026-12-18T21:26:12.2720677Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 84/697
2026-12-18T21:26:12.2720994Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 87/697
2026-12-18T21:26:12.2721300Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 90/697
2026-12-18T21:26:12.2721615Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 93/697
2026-12-18T21:26:12.2722007Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 96/697
2026-12-18T21:26:12.2722340Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zab: [#             ] 99/697
2026-12-18T21:26:12.2722643Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##            ] 102/697
2026-12-18T21:26:12.2722955Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##            ] 105/697
2026-12-18T21:26:12.2723272Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##            ] 108/697
2026-12-18T21:26:12.2723571Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##            ] 111/697
2026-12-18T21:26:12.2723888Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##            ] 114/697
2026-12-18T21:26:12.2724297Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##            ] 117/697
2026-12-18T21:26:12.2724610Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##            ] 120/697
2026-12-18T21:26:12.2724909Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##            ] 123/697
2026-12-18T21:26:12.2725211Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##            ] 126/697
2026-12-18T21:26:12.2725515Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##            ] 129/697
2026-12-18T21:26:12.2725805Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##            ] 132/697
2026-12-18T21:26:12.2726112Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##            ] 135/697
2026-12-18T21:26:12.2726409Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##            ] 138/697
2026-12-18T21:26:12.2726738Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##            ] 141/697
2026-12-18T21:26:12.2727037Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##            ] 144/697
2026-12-18T21:26:12.2727339Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##            ] 147/697
2026-12-18T21:26:12.2727645Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###           ] 150/697
2026-12-18T21:26:12.2727941Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###           ] 153/697
2026-12-18T21:26:12.2728249Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###           ] 156/697
2026-12-18T21:26:12.2728553Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###           ] 159/697
2026-12-18T21:26:12.2728967Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###           ] 162/697
2026-12-18T21:26:12.2729433Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###           ] 165/697
2026-12-18T21:26:12.2729745Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###           ] 168/697
2026-12-18T21:26:12.2730164Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###           ] 171/697
2026-12-18T21:26:12.2730510Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###           ] 174/697
2026-12-18T21:26:12.2730820Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###           ] 177/697
2026-12-18T21:26:12.2731120Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###           ] 180/697
2026-12-18T21:26:12.2731436Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###           ] 183/697
2026-12-18T21:26:12.2731737Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###           ] 186/697
2026-12-18T21:26:12.2732137Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###           ] 189/697
2026-12-18T21:26:12.2732455Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###           ] 192/697
2026-12-18T21:26:12.2732752Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###           ] 195/697
2026-12-18T21:26:12.2733063Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###           ] 198/697
2026-12-18T21:26:12.2733454Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [####          ] 201/697
2026-12-18T21:26:12.2733769Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [####          ] 204/697
2026-12-18T21:26:12.2734074Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [####          ] 207/697
2026-12-18T21:26:12.2734392Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [####          ] 210/697
2026-12-18T21:26:12.2734691Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [####          ] 213/697
2026-12-18T21:26:12.2735000Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [####          ] 216/697
2026-12-18T21:26:12.2735315Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [####          ] 219/697
2026-12-18T21:26:12.2735620Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [####          ] 222/697
2026-12-18T21:26:12.2735934Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [####          ] 225/697
2026-12-18T21:26:12.2736237Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [####          ] 228/697
2026-12-18T21:26:12.2736546Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [####          ] 231/697
2026-12-18T21:26:12.2736846Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [####          ] 234/697
2026-12-18T21:26:12.2737159Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [####          ] 237/697
2026-12-18T21:26:12.2737474Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [####          ] 240/697
2026-12-18T21:26:12.2737773Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [####          ] 243/697
2026-12-18T21:26:12.2738165Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [####          ] 246/697
2026-12-18T21:26:12.2738468Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 249/697
2026-12-18T21:26:12.2738821Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 252/697
2026-12-18T21:26:12.2739124Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 255/697
2026-12-18T21:26:12.2739425Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 258/697
2026-12-18T21:26:12.2739727Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 261/697
2026-12-18T21:26:12.2740019Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 264/697
2026-12-18T21:26:12.2740322Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 267/697
2026-12-18T21:26:12.2740615Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 270/697
2026-12-18T21:26:12.2740922Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 273/697
2026-12-18T21:26:12.2741217Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 276/697
2026-12-18T21:26:12.2741520Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 279/697
2026-12-18T21:26:12.2741975Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 282/697
2026-12-18T21:26:12.2742292Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 285/697
2026-12-18T21:26:12.2742604Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 288/697
2026-12-18T21:26:12.2742907Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 291/697
2026-12-18T21:26:12.2743219Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 294/697
2026-12-18T21:26:12.2743518Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#####         ] 297/697
2026-12-18T21:26:12.2743831Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 300/697
2026-12-18T21:26:12.2744147Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 303/697
2026-12-18T21:26:12.2744446Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 306/697
2026-12-18T21:26:12.2744758Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 309/697
2026-12-18T21:26:12.2745055Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 312/697
2026-12-18T21:26:12.2745357Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 315/697
2026-12-18T21:26:12.2745655Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 318/697
2026-12-18T21:26:12.2745963Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 321/697
2026-12-18T21:26:12.2746275Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 324/697
2026-12-18T21:26:12.2746717Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 327/697
2026-12-18T21:26:12.2747027Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 330/697
2026-12-18T21:26:12.2747327Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 333/697
2026-12-18T21:26:12.2747630Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 336/697
2026-12-18T21:26:12.2747927Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 339/697
2026-12-18T21:26:12.2748233Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 342/697
2026-12-18T21:26:12.2748544Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 345/697
2026-12-18T21:26:12.2748911Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [######        ] 348/697
2026-12-18T21:26:12.2749223Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 351/697
2026-12-18T21:26:12.2749521Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 354/697
2026-12-18T21:26:12.2749832Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 357/697
2026-12-18T21:26:12.2750135Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 360/697
2026-12-18T21:26:12.2750530Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 363/697
2026-12-18T21:26:12.2750845Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 366/697
2026-12-18T21:26:12.2751146Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 369/697
2026-12-18T21:26:12.2751460Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 372/697
2026-12-18T21:26:12.2751763Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 375/697
2026-12-18T21:26:12.2752156Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 378/697
2026-12-18T21:26:12.2752462Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 381/697
2026-12-18T21:26:12.2752780Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 384/697
2026-12-18T21:26:12.2753087Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 387/697
2026-12-18T21:26:12.2753401Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 390/697
2026-12-18T21:26:12.2753708Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 393/697
2026-12-18T21:26:12.2754009Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#######       ] 396/697
2026-12-18T21:26:12.2754320Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 399/697
2026-12-18T21:26:12.2754656Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 402/697
2026-12-18T21:26:12.2755081Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 405/697
2026-12-18T21:26:12.2755527Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 408/697
2026-12-18T21:26:12.2755837Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 411/697
2026-12-18T21:26:12.2756147Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 414/697
2026-12-18T21:26:12.2756445Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 417/697
2026-12-18T21:26:12.2756755Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 420/697
2026-12-18T21:26:12.2757056Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 423/697
2026-12-18T21:26:12.2757366Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 426/697
2026-12-18T21:26:12.2757665Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 429/697
2026-12-18T21:26:12.2757973Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 432/697
2026-12-18T21:26:12.2758279Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 435/697
2026-12-18T21:26:12.2758594Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 438/697
2026-12-18T21:26:12.2758977Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 441/697
2026-12-18T21:26:12.2759445Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 444/697
2026-12-18T21:26:12.2759758Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [########      ] 447/697
2026-12-18T21:26:12.2760060Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 450/697
2026-12-18T21:26:12.2760370Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 453/697
2026-12-18T21:26:12.2760679Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 456/697
2026-12-18T21:26:12.2760976Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 459/697
2026-12-18T21:26:12.2761284Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 462/697
2026-12-18T21:26:12.2761580Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 465/697
2026-12-18T21:26:12.2761952Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 468/697
2026-12-18T21:26:12.2762276Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 471/697
2026-12-18T21:26:12.2762586Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 474/697
2026-12-18T21:26:12.2762893Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 477/697
2026-12-18T21:26:12.2763189Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 480/697
2026-12-18T21:26:12.2763495Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 483/697
2026-12-18T21:26:12.2763956Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 486/697
2026-12-18T21:26:12.2764360Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 489/697
2026-12-18T21:26:12.2764660Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 492/697
2026-12-18T21:26:12.2764982Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [#########     ] 495/697
2026-12-18T21:26:12.2765298Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 498/697
2026-12-18T21:26:12.2765601Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 501/697
2026-12-18T21:26:12.2765920Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 504/697
2026-12-18T21:26:12.2766223Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 507/697
2026-12-18T21:26:12.2766536Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 510/697
2026-12-18T21:26:12.2766838Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 513/697
2026-12-18T21:26:12.2767179Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 516/697
2026-12-18T21:26:12.2767490Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 519/697
2026-12-18T21:26:12.2767794Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 522/697
2026-12-18T21:26:12.2768181Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 525/697
2026-12-18T21:26:12.2768480Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 528/697
2026-12-18T21:26:12.2768839Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 531/697
2026-12-18T21:26:12.2769135Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 534/697
2026-12-18T21:26:12.2769441Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 537/697
2026-12-18T21:26:12.2769744Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 540/697
2026-12-18T21:26:12.2770038Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 543/697
2026-12-18T21:26:12.2770340Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [##########    ] 546/697
2026-12-18T21:26:12.2770634Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 549/697
2026-12-18T21:26:12.2770942Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 552/697
2026-12-18T21:26:12.2771236Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 555/697
2026-12-18T21:26:12.2771539Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 558/697
2026-12-18T21:26:12.2771842Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 561/697
2026-12-18T21:26:12.2772225Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 564/697
2026-12-18T21:26:12.2772543Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 567/697
2026-12-18T21:26:12.2772842Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 570/697
2026-12-18T21:26:12.2773242Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 573/697
2026-12-18T21:26:12.2773547Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 576/697
2026-12-18T21:26:12.2773860Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 579/697
2026-12-18T21:26:12.2774164Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 582/697
2026-12-18T21:26:12.2774476Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 585/697
2026-12-18T21:26:12.2774787Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 588/697
2026-12-18T21:26:12.2775091Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 591/697
2026-12-18T21:26:12.2775401Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 594/697
2026-12-18T21:26:12.2775702Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [###########   ] 597/697
2026-12-18T21:26:12.2776011Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 600/697
2026-12-18T21:26:12.2776313Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 603/697
2026-12-18T21:26:12.2776718Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 606/697
2026-12-18T21:26:12.2777031Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 609/697
2026-12-18T21:26:12.2777336Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 612/697
2026-12-18T21:26:12.2777649Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 615/697
2026-12-18T21:26:12.2777949Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 618/697
2026-12-18T21:26:12.2778262Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 621/697
2026-12-18T21:26:12.2778568Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 624/697
2026-12-18T21:26:12.2778941Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 627/697
2026-12-18T21:26:12.2779247Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 630/697
2026-12-18T21:26:12.2779549Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 633/697
2026-12-18T21:26:12.2779869Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 636/697
2026-12-18T21:26:12.2780170Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 639/697
2026-12-18T21:26:12.2780477Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 642/697
2026-12-18T21:26:12.2780776Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############  ] 645/697
2026-12-18T21:26:12.2781084Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 648/697
2026-12-18T21:26:12.2781392Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 651/697
2026-12-18T21:26:12.2781780Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 654/697
2026-12-18T21:26:12.2782167Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 657/697
2026-12-18T21:26:12.2782471Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 660/697
2026-12-18T21:26:12.2782789Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 663/697
2026-12-18T21:26:12.2783089Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 666/697
2026-12-18T21:26:12.2783403Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 669/697
2026-12-18T21:26:12.2783714Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 672/697
2026-12-18T21:26:12.2784013Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 675/697
2026-12-18T21:26:12.2784315Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 678/697
2026-12-18T21:26:12.2784616Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 681/697
2026-12-18T21:26:12.2784924Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 684/697
2026-12-18T21:26:12.2785303Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 687/697
2026-12-18T21:26:12.2785611Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 690/697
2026-12-18T21:26:12.2785921Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 693/697
2026-12-18T21:26:12.2786220Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Za: [############# ] 696/697
2026-12-18T21:26:12.2786604Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zabbix_6_REDHAT_7    697/697
2026-12-18T21:26:12.4573167Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Nenhum pacote [1mrubygem-hammer_cli_foreman.noarch(B[m disponível.
2026-12-18T21:26:12.6563031Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Error: Nada a ser feito
2026-12-18T21:26:12.8093651Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Plugins carregados: langpacks, product-
2026-12-18T21:26:12.8094102Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):                   : id, search-disabled-
2026-12-18T21:26:12.8094548Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):                   : repos, subscription-
2026-12-18T21:26:12.8094882Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):                   : manager
2026-12-18T21:26:13.4756389Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPEL_RE | 2.3 kB     00:00
2026-12-18T21:26:13.4969957Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_OCS_OCS_-_In | 1.5 kB     00:00
2026-12-18T21:26:13.5175574Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Puppe | 1.5 kB     00:00
2026-12-18T21:26:13.5382936Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zabbi | 1.5 kB     00:00
2026-12-18T21:26:13.5609479Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zabbi | 1.5 kB     00:00
2026-12-18T21:26:13.5917624Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): rhel-7-***-rp | 3.5 kB     00:00
2026-12-18T21:26:13.6266470Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): rhel-7-***-su | 3.4 kB     00:00
2026-12-18T21:26:13.9649242Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): O pacote wget-1.14-18.el7_6.1.x86_64 já está instalado em sua última versão
2026-12-18T21:26:13.9649915Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Nada a ser feito
2026-12-18T21:26:13.9884383Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Failed to execute operation: No such file or directory
2026-12-18T21:26:13.9959749Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Failed to stop sssd.service: Unit sssd.service not loaded.
2026-12-18T21:26:14.1342801Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Plugins carregados: langpacks, product-
2026-12-18T21:26:14.1343554Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):                   : id, search-disabled-
2026-12-18T21:26:14.1343930Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):                   : repos, subscription-
2026-12-18T21:26:14.1344281Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):                   : manager
2026-12-18T21:26:14.7773127Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Nenhuma correspondência para o argumento: sssd-common-pac
2026-12-18T21:26:14.8993488Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Nenhuma correspondência para o argumento: sssd-proxy
2026-12-18T21:26:15.0373666Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Nenhuma correspondência para o argumento: python-sssdconfig
2026-12-18T21:26:15.1583024Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Nenhuma correspondência para o argumento: sssd-krb5-common
2026-12-18T21:26:15.2773918Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Nenhuma correspondência para o argumento: sssd-ipa
2026-12-18T21:26:15.3982666Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Nenhuma correspondência para o argumento: sssd-krb5
2026-12-18T21:26:15.5194069Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Nenhuma correspondência para o argumento: sssd-ad
2026-12-18T21:26:15.6396240Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Nenhuma correspondência para o argumento: sssd-common
2026-12-18T21:26:15.7594034Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Nenhuma correspondência para o argumento: sssd-ldap
2026-12-18T21:26:15.8804085Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Nenhuma correspondência para o argumento: sssd-dbus
2026-12-18T21:26:15.9490616Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Resolvendo dependências
2026-12-18T21:26:15.9491299Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): --> Executando verificação da transação
2026-12-18T21:26:15.9491797Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): ---> O pacote sssd-client.x86_64 0:1.16.5-10.el7 será removido
2026-12-18T21:26:16.5791049Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): --> Resolução de dependências finalizada
2026-12-18T21:26:16.6821546Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPEL_RE | 2.3 kB     00:00
2026-12-18T21:26:16.7093504Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_OCS_OCS_-_In | 1.5 kB     00:00
2026-12-18T21:26:16.7315132Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Puppe | 1.5 kB     00:00
2026-12-18T21:26:16.7535615Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zabbi | 1.5 kB     00:00
2026-12-18T21:26:16.7745640Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zabbi | 1.5 kB     00:00
2026-12-18T21:26:16.8112278Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): rhel-7-***-rp | 3.5 kB     00:00
2026-12-18T21:26:16.8581305Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): rhel-7-***-su | 3.4 kB     00:00
2026-12-18T21:26:16.8638944Z 
2026-12-18T21:26:16.8639952Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Dependências resolvidas
2026-12-18T21:26:16.8640269Z 
2026-12-18T21:26:16.8640595Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): ========================================
2026-12-18T21:26:16.8641518Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):  Package
2026-12-18T21:26:16.8642790Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):        Arq.   Versão
2026-12-18T21:26:16.8643352Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):                     Repo           Tam.
2026-12-18T21:26:16.8643864Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): ========================================
2026-12-18T21:26:16.8644366Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Removendo:
2026-12-18T21:26:16.8645400Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):  sssd-client
2026-12-18T21:26:16.8645868Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):        x86_64 1.16.5-10.el7
2026-12-18T21:26:16.8646357Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):                     @anaconda/7.9 223 k
2026-12-18T21:26:16.8646524Z 
2026-12-18T21:26:16.8646850Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Resumo da transação
2026-12-18T21:26:16.8647264Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): ========================================
2026-12-18T21:26:16.8647592Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Remove  1 Package
2026-12-18T21:26:16.8647701Z 
2026-12-18T21:26:16.8647977Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Tamanho depois de instalado: 223 k
2026-12-18T21:26:16.8648317Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Downloading packages:
2026-12-18T21:26:16.8686707Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Running transaction check
2026-12-18T21:26:16.8687259Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Running transaction test
2026-12-18T21:26:16.9005250Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Transaction test succeeded
2026-12-18T21:26:16.9005885Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Running transaction
2026-12-18T21:26:16.9814871Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Apagando     : sssd-client-1.16   1/1
2026-12-18T21:26:17.1981611Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Plugins carregados: langpacks, product-id, subscription-manager
2026-12-18T21:26:17.9264169Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Verifying    : sssd-client-1.16   1/1
2026-12-18T21:26:17.9872110Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): rhel-7-***-su | 2.1 kB     00:00
2026-12-18T21:26:18.0790849Z 
2026-12-18T21:26:18.0791861Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Removido(s):
2026-12-18T21:26:18.0792392Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   sssd-client.x86_64 0:1.16.5-10.el7
2026-12-18T21:26:18.0792533Z 
2026-12-18T21:26:18.0792820Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Concluído!
2026-12-18T21:26:18.2293750Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Plugins carregados: langpacks, product-
2026-12-18T21:26:18.2294221Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):                   : id, search-disabled-
2026-12-18T21:26:18.2294618Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):                   : repos, subscription-
2026-12-18T21:26:18.2294952Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):                   : manager
2026-12-18T21:26:18.8958298Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_EPEL_EPEL_RE | 2.3 kB     00:00
2026-12-18T21:26:18.9166771Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_OCS_OCS_-_In | 1.5 kB     00:00
2026-12-18T21:26:18.9379110Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Puppet_Puppe | 1.5 kB     00:00
2026-12-18T21:26:18.9580543Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zabbi | 1.5 kB     00:00
2026-12-18T21:26:18.9796852Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): CEF_Zabbix_Zabbi | 1.5 kB     00:00
2026-12-18T21:26:19.0100797Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): rhel-7-***-rp | 3.5 kB     00:00
2026-12-18T21:26:19.0440890Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): rhel-7-***-su | 3.4 kB     00:00
2026-12-18T21:26:19.8054996Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): O pacote nss-pam-ldapd-0.8.13-25.el7.x86_64 já está instalado em sua última versão
2026-12-18T21:26:19.8874093Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): O pacote oddjob-mkhomedir-0.31.5-4.el7.x86_64 já está instalado em sua última versão
2026-12-18T21:26:19.8874820Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Resolvendo dependências
2026-12-18T21:26:19.8902842Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): --> Executando verificação da transação
2026-12-18T21:26:19.8903594Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): ---> O pacote openldap.x86_64 0:2.4.44-22.el7 será atualizado
2026-12-18T21:26:19.8904309Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): --> Processando dependência: openldap(x86-64) = 2.4.44-22.el7 para o pacote: openldap-devel-2.4.44-22.el7.x86_64
2026-12-18T21:26:19.8939573Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): ---> O pacote openldap.x86_64 0:2.4.44-25.el7_9 será uma atualização
2026-12-18T21:26:19.9121333Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): ---> O pacote openldap-clients.x86_64 0:2.4.44-22.el7 será atualizado
2026-12-18T21:26:19.9121868Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): ---> O pacote openldap-clients.x86_64 0:2.4.44-25.el7_9 será uma atualização
2026-12-18T21:26:19.9190097Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): --> Executando verificação da transação
2026-12-18T21:26:19.9190829Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): ---> O pacote openldap-devel.x86_64 0:2.4.44-22.el7 será atualizado
2026-12-18T21:26:19.9191454Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): ---> O pacote openldap-devel.x86_64 0:2.4.44-25.el7_9 será uma atualização
2026-12-18T21:26:20.0601449Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): --> Resolução de dependências finalizada
2026-12-18T21:26:20.1888727Z 
2026-12-18T21:26:20.1889783Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Dependências resolvidas
2026-12-18T21:26:20.1926858Z 
2026-12-18T21:26:20.1927527Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): ========================================
2026-12-18T21:26:20.1928054Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):  Package
2026-12-18T21:26:20.1928495Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):     Arq.   Versão
2026-12-18T21:26:20.1928952Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):                Repo                Tam.
2026-12-18T21:26:20.1929312Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): ========================================
2026-12-18T21:26:20.1929647Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Atualizando:
2026-12-18T21:26:20.1930013Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):  openldap
2026-12-18T21:26:20.1930439Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):     x86_64 2.4.44-25.el7_9
2026-12-18T21:26:20.1931006Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):                rhel-7-***-rpms 356 k
2026-12-18T21:26:20.1931461Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):  openldap-clients
2026-12-18T21:26:20.1932360Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):     x86_64 2.4.44-25.el7_9
2026-12-18T21:26:20.1932723Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):                rhel-7-***-rpms 191 k
2026-12-18T21:26:20.1933120Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Atualizando para as dependências:
2026-12-18T21:26:20.1933446Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):  openldap-devel
2026-12-18T21:26:20.1933771Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):     x86_64 2.4.44-25.el7_9
2026-12-18T21:26:20.1934110Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):                rhel-7-***-rpms 805 k
2026-12-18T21:26:20.1934226Z 
2026-12-18T21:26:20.1934494Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Resumo da transação
2026-12-18T21:26:20.1934848Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): ========================================
2026-12-18T21:26:20.1935196Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Upgrade  2 Packages (+1 Dependent package)
2026-12-18T21:26:20.1935315Z 
2026-12-18T21:26:20.1935604Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Tamanho total do download: 1.3 M
2026-12-18T21:26:20.1935928Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Downloading packages:
2026-12-18T21:26:20.1936316Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Delta RPMs disabled because /usr/bin/applydeltarpm not installed.
2026-12-18T21:26:20.3185059Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): (1/3): openldap-2. | 356 kB   00:00
2026-12-18T21:26:20.3188242Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): (2/3): openldap-cl | 191 kB   00:00
2026-12-18T21:26:20.3403176Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [3m40s elapsed]
2026-12-18T21:26:20.3843206Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): (3/3): openldap-de | 805 kB   00:00
2026-12-18T21:26:20.3843694Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): ----------------------------------------
2026-12-18T21:26:20.3844061Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Total      7.0 MB/s | 1.3 MB  00:00
2026-12-18T21:26:20.3844477Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Running transaction check
2026-12-18T21:26:20.4102354Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Running transaction test
2026-12-18T21:26:20.4450429Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Transaction test succeeded
2026-12-18T21:26:20.4450882Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Running transaction
2026-12-18T21:26:20.5823643Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Atualizando  : openlda [        ] 1/6
2026-12-18T21:26:20.5824128Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Atualizando  : openlda [#       ] 1/6
2026-12-18T21:26:20.5824505Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Atualizando  : openlda [##      ] 1/6
2026-12-18T21:26:20.5824832Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Atualizando  : openlda [###     ] 1/6
2026-12-18T21:26:20.5825183Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Atualizando  : openlda [####    ] 1/6
2026-12-18T21:26:20.5825505Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Atualizando  : openlda [#####   ] 1/6
2026-12-18T21:26:20.5826279Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Atualizando  : openlda [######  ] 1/6
2026-12-18T21:26:20.5826615Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Atualizando  : openlda [####### ] 1/6
2026-12-18T21:26:20.5826934Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Atualizando  : openldap-2.4.44-   1/6
2026-12-18T21:26:20.7900833Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Atualizando  : openlda [        ] 2/6
2026-12-18T21:26:20.7901539Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Atualizando  : openlda [#       ] 2/6
2026-12-18T21:26:20.7902305Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Atualizando  : openlda [##      ] 2/6
2026-12-18T21:26:20.7902888Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Atualizando  : openlda [###     ] 2/6
2026-12-18T21:26:20.7903384Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Atualizando  : openlda [####    ] 2/6
2026-12-18T21:26:20.7903857Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Atualizando  : openlda [#####   ] 2/6
2026-12-18T21:26:20.7904318Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Atualizando  : openlda [######  ] 2/6
2026-12-18T21:26:20.7904811Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Atualizando  : openlda [####### ] 2/6
2026-12-18T21:26:20.7905266Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Atualizando  : openldap-devel-2   2/6
2026-12-18T21:26:20.8525774Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Atualizando  : openlda [        ] 3/6
2026-12-18T21:26:20.8526408Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Atualizando  : openlda [#       ] 3/6
2026-12-18T21:26:20.8526905Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Atualizando  : openlda [##      ] 3/6
2026-12-18T21:26:20.8528020Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Atualizando  : openlda [###     ] 3/6
2026-12-18T21:26:20.8528491Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Atualizando  : openlda [####    ] 3/6
2026-12-18T21:26:20.8528985Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Atualizando  : openlda [#####   ] 3/6
2026-12-18T21:26:20.8529451Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Atualizando  : openlda [######  ] 3/6
2026-12-18T21:26:20.8529930Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Atualizando  : openlda [####### ] 3/6
2026-12-18T21:26:20.8530394Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Atualizando  : openldap-clients   3/6
2026-12-18T21:26:20.8924365Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Limpeza      : openldap-devel-2   4/6
2026-12-18T21:26:20.9447719Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Limpeza      : openldap-clients   5/6
2026-12-18T21:26:20.9791344Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Limpeza      : openldap-2.4.44-   6/6
2026-12-18T21:26:21.1151162Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Plugins carregados: langpacks, product-id, subscription-manager
2026-12-18T21:26:21.8291769Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Verifying    : openldap-2.4.44-   1/6
2026-12-18T21:26:21.8567131Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Verifying    : openldap-devel-2   2/6
2026-12-18T21:26:21.9042408Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Verifying    : openldap-clients   3/6
2026-12-18T21:26:21.9591533Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Verifying    : openldap-clients   4/6
2026-12-18T21:26:21.9592145Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Verifying    : openldap-devel-2   5/6
2026-12-18T21:26:21.9592517Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   Verifying    : openldap-2.4.44-   6/6
2026-12-18T21:26:22.0514834Z 
2026-12-18T21:26:22.0515967Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Atualizados:
2026-12-18T21:26:22.0516527Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   openldap.x86_64 0:2.4.44-25.el7_9
2026-12-18T21:26:22.0517109Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   openldap-clients.x86_64 0:2.4.44-25.el7_9
2026-12-18T21:26:22.0517309Z 
2026-12-18T21:26:22.0517737Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Dependência(s) atualizada(s):
2026-12-18T21:26:22.0518279Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec):   openldap-devel.x86_64 0:2.4.44-25.el7_9
2026-12-18T21:26:22.0518472Z 
2026-12-18T21:26:22.0518863Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Concluído!
2026-12-18T21:26:22.0864263Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): --2026-12-18 18:26:21--  http://10.122.154.12/repos/rhel7/openldap/nslcd.conf
2026-12-18T21:26:22.1877194Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Conectando-se a 10.122.154.12:80...
2026-12-18T21:26:30.3411509Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [3m50s elapsed]
2026-12-18T21:26:40.3423127Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [4m0s elapsed]
2026-12-18T21:26:50.3432310Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [4m10s elapsed]
2026-12-18T21:27:00.3435688Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [4m20s elapsed]
2026-12-18T21:27:10.3447272Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [4m30s elapsed]
2026-12-18T21:27:20.3451814Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [4m40s elapsed]
2026-12-18T21:27:30.3456326Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [4m50s elapsed]
2026-12-18T21:27:40.3461495Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [5m0s elapsed]
2026-12-18T21:27:50.3467771Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [5m10s elapsed]
2026-12-18T21:28:00.3472254Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [5m20s elapsed]
2026-12-18T21:28:10.3480108Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [5m30s elapsed]
2026-12-18T21:28:20.3489747Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [5m40s elapsed]
2026-12-18T21:28:29.3451108Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): falhou: Tempo esgotado para conexão.
2026-12-18T21:28:29.3451712Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Tentando novamente.
2026-12-18T21:28:29.3452176Z 
2026-12-18T21:28:30.3452207Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): --2026-12-18 18:28:29--  (tentativa: 2)  http://10.122.154.12/repos/rhel7/openldap/nslcd.conf
2026-12-18T21:28:30.3491171Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [5m50s elapsed]
2026-12-18T21:28:30.4458616Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Conectando-se a 10.122.154.12:80...
2026-12-18T21:28:40.3498669Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [6m0s elapsed]
2026-12-18T21:28:50.3506493Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [6m10s elapsed]
2026-12-18T21:29:00.3510290Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [6m20s elapsed]
2026-12-18T21:29:10.3512392Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [6m30s elapsed]
2026-12-18T21:29:20.3523226Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [6m40s elapsed]
2026-12-18T21:29:30.3530029Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [6m50s elapsed]
2026-12-18T21:29:40.3538955Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [7m0s elapsed]
2026-12-18T21:29:50.3542307Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [7m10s elapsed]
2026-12-18T21:30:00.3543796Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [7m20s elapsed]
2026-12-18T21:30:10.3543208Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [7m30s elapsed]
2026-12-18T21:30:20.3547342Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [7m40s elapsed]
2026-12-18T21:30:30.3555435Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [7m50s elapsed]
2026-12-18T21:30:37.5994609Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): falhou: Tempo esgotado para conexão.
2026-12-18T21:30:37.5995112Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Tentando novamente.
2026-12-18T21:30:37.5997199Z 
2026-12-18T21:30:39.5995973Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): --2026-12-18 18:30:39--  (tentativa: 3)  http://10.122.154.12/repos/rhel7/openldap/nslcd.conf
2026-12-18T21:30:39.7002145Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Conectando-se a 10.122.154.12:80...
2026-12-18T21:30:40.3555382Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [8m0s elapsed]
2026-12-18T21:30:50.3566687Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [8m10s elapsed]
2026-12-18T21:31:00.3576289Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [8m20s elapsed]
2026-12-18T21:31:10.3585062Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [8m30s elapsed]
2026-12-18T21:31:20.3586413Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [8m40s elapsed]
2026-12-18T21:31:30.3594767Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [8m50s elapsed]
2026-12-18T21:31:40.3607866Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [9m0s elapsed]
2026-12-18T21:31:50.3608642Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [9m10s elapsed]
2026-12-18T21:32:00.3614657Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [9m20s elapsed]
2026-12-18T21:32:10.3622587Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [9m30s elapsed]
2026-12-18T21:32:20.3627206Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [9m40s elapsed]
2026-12-18T21:32:30.3631689Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [9m50s elapsed]
2026-12-18T21:32:40.3644028Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [10m0s elapsed]
2026-12-18T21:32:46.8780572Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): falhou: Tempo esgotado para conexão.
2026-12-18T21:32:46.8781019Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Tentando novamente.
2026-12-18T21:32:46.8781154Z 
2026-12-18T21:32:49.8782135Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): --2026-12-18 18:32:49--  (tentativa: 4)  http://10.122.154.12/repos/rhel7/openldap/nslcd.conf
2026-12-18T21:32:49.9789598Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Conectando-se a 10.122.154.12:80...
2026-12-18T21:32:50.3649565Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [10m10s elapsed]
2026-12-18T21:33:00.3658619Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [10m20s elapsed]
2026-12-18T21:33:10.3662870Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [10m30s elapsed]
2026-12-18T21:33:20.3673467Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [10m40s elapsed]
2026-12-18T21:33:30.3679223Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [10m50s elapsed]
2026-12-18T21:33:40.3688286Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [11m0s elapsed]
2026-12-18T21:33:50.3689046Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [11m10s elapsed]
2026-12-18T21:34:00.3697978Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [11m20s elapsed]
2026-12-18T21:34:10.3707980Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [11m30s elapsed]
2026-12-18T21:34:20.3718704Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [11m40s elapsed]
2026-12-18T21:34:30.3727358Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [11m50s elapsed]
2026-12-18T21:34:40.3738345Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [12m0s elapsed]
2026-12-18T21:34:50.3742125Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [12m10s elapsed]
2026-12-18T21:34:57.1803648Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): falhou: Tempo esgotado para conexão.
2026-12-18T21:34:57.1804577Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Tentando novamente.
2026-12-18T21:34:57.1805053Z 
2026-12-18T21:35:00.3745359Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [12m20s elapsed]
2026-12-18T21:35:01.1807617Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): --2026-12-18 18:35:00--  (tentativa: 5)  http://10.122.154.12/repos/rhel7/openldap/nslcd.conf
2026-12-18T21:35:01.2811073Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Conectando-se a 10.122.154.12:80...
2026-12-18T21:35:10.3748145Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [12m30s elapsed]
2026-12-18T21:35:20.3758454Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [12m40s elapsed]
2026-12-18T21:35:30.3760003Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [12m50s elapsed]
2026-12-18T21:35:40.3768221Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [13m0s elapsed]
2026-12-18T21:35:50.3773649Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [13m10s elapsed]
2026-12-18T21:36:00.3785489Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [13m20s elapsed]
2026-12-18T21:36:10.3794879Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [13m30s elapsed]
2026-12-18T21:36:20.3805093Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [13m40s elapsed]
2026-12-18T21:36:30.3816217Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [13m50s elapsed]
2026-12-18T21:36:40.3818635Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [14m0s elapsed]
2026-12-18T21:36:50.3826394Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [14m10s elapsed]
2026-12-18T21:37:00.3834297Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [14m20s elapsed]
2026-12-18T21:37:08.5067728Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): falhou: Tempo esgotado para conexão.
2026-12-18T21:37:08.5068242Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Tentando novamente.
2026-12-18T21:37:08.5070547Z 
2026-12-18T21:37:10.3841080Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [14m30s elapsed]
2026-12-18T21:37:13.5069743Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): --2026-12-18 18:37:13--  (tentativa: 6)  http://10.122.154.12/repos/rhel7/openldap/nslcd.conf
2026-12-18T21:37:13.6074572Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Conectando-se a 10.122.154.12:80...
2026-12-18T21:37:20.3847438Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [14m40s elapsed]
2026-12-18T21:37:30.3850971Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [14m50s elapsed]
2026-12-18T21:37:40.3852397Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [15m0s elapsed]
2026-12-18T21:37:50.3860220Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [15m10s elapsed]
2026-12-18T21:38:00.3867940Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [15m20s elapsed]
2026-12-18T21:38:10.3870462Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [15m30s elapsed]
2026-12-18T21:38:20.3878967Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [15m40s elapsed]
2026-12-18T21:38:30.3886311Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [15m50s elapsed]
2026-12-18T21:38:40.3893606Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [16m0s elapsed]
2026-12-18T21:38:50.3905193Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [16m10s elapsed]
2026-12-18T21:39:00.3910547Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [16m20s elapsed]
2026-12-18T21:39:10.3918367Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [16m30s elapsed]
2026-12-18T21:39:20.3924635Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [16m40s elapsed]
2026-12-18T21:39:20.7292558Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): falhou: Tempo esgotado para conexão.
2026-12-18T21:39:20.7293519Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Tentando novamente.
2026-12-18T21:39:20.7293966Z 
2026-12-18T21:39:26.7294064Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): --2026-12-18 18:39:26--  (tentativa: 7)  http://10.122.154.12/repos/rhel7/openldap/nslcd.conf
2026-12-18T21:39:26.8302241Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Conectando-se a 10.122.154.12:80...
2026-12-18T21:39:30.3936633Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [16m50s elapsed]
2026-12-18T21:39:40.3937981Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [17m0s elapsed]
2026-12-18T21:39:50.3943111Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [17m10s elapsed]
2026-12-18T21:40:00.3950306Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [17m20s elapsed]
2026-12-18T21:40:10.3959307Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [17m30s elapsed]
2026-12-18T21:40:20.3968596Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [17m40s elapsed]
2026-12-18T21:40:30.3974756Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [17m50s elapsed]
2026-12-18T21:40:40.3977347Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [18m0s elapsed]
2026-12-18T21:40:50.3985017Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [18m10s elapsed]
2026-12-18T21:41:00.3993338Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [18m20s elapsed]
2026-12-18T21:41:10.4001182Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [18m30s elapsed]
2026-12-18T21:41:20.4003339Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [18m40s elapsed]
2026-12-18T21:41:30.4013376Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [18m50s elapsed]
2026-12-18T21:41:33.9753244Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): falhou: Tempo esgotado para conexão.
2026-12-18T21:41:33.9753744Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Tentando novamente.
2026-12-18T21:41:33.9753915Z 
2026-12-18T21:41:40.4021736Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [19m0s elapsed]
2026-12-18T21:41:40.9754993Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): --2026-12-18 18:41:40--  (tentativa: 8)  http://10.122.154.12/repos/rhel7/openldap/nslcd.conf
2026-12-18T21:41:41.0758010Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Conectando-se a 10.122.154.12:80...
2026-12-18T21:41:50.4031521Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [19m10s elapsed]
2026-12-18T21:42:00.4037471Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [19m20s elapsed]
2026-12-18T21:42:10.4043096Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [19m30s elapsed]
2026-12-18T21:42:20.4046115Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [19m40s elapsed]
2026-12-18T21:42:30.4048695Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [19m50s elapsed]
2026-12-18T21:42:40.4049987Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [20m0s elapsed]
2026-12-18T21:42:50.4060021Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [20m10s elapsed]
2026-12-18T21:43:00.4068115Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [20m20s elapsed]
2026-12-18T21:43:10.4077705Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [20m30s elapsed]
2026-12-18T21:43:20.4086569Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [20m40s elapsed]
2026-12-18T21:43:30.4089068Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [20m50s elapsed]
2026-12-18T21:43:40.4098930Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [21m0s elapsed]
2026-12-18T21:43:48.2457505Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): falhou: Tempo esgotado para conexão.
2026-12-18T21:43:48.2457936Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Tentando novamente.
2026-12-18T21:43:48.2458591Z 
2026-12-18T21:43:50.4105723Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [21m10s elapsed]
2026-12-18T21:43:56.2459339Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): --2026-12-18 18:43:55--  (tentativa: 9)  http://10.122.154.12/repos/rhel7/openldap/nslcd.conf
2026-12-18T21:43:56.3465289Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Conectando-se a 10.122.154.12:80...
2026-12-18T21:44:00.4113023Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [21m20s elapsed]
2026-12-18T21:44:10.4121579Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [21m30s elapsed]
2026-12-18T21:44:20.4132549Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [21m40s elapsed]
2026-12-18T21:44:30.4144153Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [21m50s elapsed]
2026-12-18T21:44:40.4153264Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [22m0s elapsed]
2026-12-18T21:44:50.4162980Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [22m10s elapsed]
2026-12-18T21:45:00.4171228Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [22m20s elapsed]
2026-12-18T21:45:10.4181829Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [22m30s elapsed]
2026-12-18T21:45:20.4192419Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [22m40s elapsed]
2026-12-18T21:45:30.4194105Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [22m50s elapsed]
2026-12-18T21:45:40.4194533Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [23m0s elapsed]
2026-12-18T21:45:50.4204481Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [23m10s elapsed]
2026-12-18T21:46:00.4214822Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [23m20s elapsed]
2026-12-18T21:46:03.5400602Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): falhou: Tempo esgotado para conexão.
2026-12-18T21:46:03.5401159Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Tentando novamente.
2026-12-18T21:46:03.5401323Z 
2026-12-18T21:46:10.4226626Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [23m30s elapsed]
2026-12-18T21:46:12.5414585Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): --2026-12-18 18:46:12--  (tentativa:10)  http://10.122.154.12/repos/rhel7/openldap/nslcd.conf
2026-12-18T21:46:12.6415507Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"] (remote-exec): Conectando-se a 10.122.154.12:80...
2026-12-18T21:46:20.4236533Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [23m40s elapsed]
2026-12-18T21:46:30.4245377Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [23m50s elapsed]
2026-12-18T21:46:40.4250601Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [24m0s elapsed]
2026-12-18T21:46:50.4259889Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [24m10s elapsed]
2026-12-18T21:47:00.4269047Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [24m20s elapsed]
2026-12-18T21:47:10.4280982Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Still creating... [24m30s elapsed]
2026-12-18T21:47:16.8204602Z ##[error]The operation was canceled.
2026-12-18T21:47:16.8208897Z ##[section]Finishing: Terraform apply







2026-12-22T14:02:48.9393882Z ##[section]Starting: Terraform-BT
2026-12-22T14:02:48.9398027Z ==============================================================================
2026-12-22T14:02:48.9398144Z Task         : Bash
2026-12-22T14:02:48.9398216Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-22T14:02:48.9398318Z Version      : 3.227.0
2026-12-22T14:02:48.9398394Z Author       : Microsoft Corporation
2026-12-22T14:02:48.9398486Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-22T14:02:48.9398602Z ==============================================================================
2026-12-22T14:02:49.7511149Z Generating script.
2026-12-22T14:02:49.7524228Z ========================== Starting Command Output ===========================
2026-12-22T14:02:49.7532832Z [command]/bin/bash /opt/ads-agent/_work/_temp/922820ad-5bec-4194-af5a-5acb69cddbaa.sh
2026-12-22T14:02:50.3286022Z [WARNING]: Unable to parse /opt/ads-agent/_work/r2440/a/localhost as an
2026-12-22T14:02:50.3286463Z inventory source
2026-12-22T14:02:50.3286923Z [WARNING]: No inventory was parsed, only implicit localhost is available
2026-12-22T14:02:50.3287324Z [WARNING]: provided hosts list is empty, only localhost is available. Note that
2026-12-22T14:02:50.3287812Z the implicit localhost does not match 'all'
2026-12-22T14:02:52.1480653Z [WARNING]: Could not match supplied host pattern, ignoring: local
2026-12-22T14:02:52.1483788Z 
2026-12-22T14:02:52.1484027Z PLAY [local] *******************************************************************
2026-12-22T14:02:52.1484663Z skipping: no hosts matched
2026-12-22T14:02:52.2145597Z [WARNING]: Could not match supplied host pattern, ignoring: dns_nprd
2026-12-22T14:02:52.2145787Z 
2026-12-22T14:02:52.2145997Z PLAY [Configurando o DNS] ******************************************************
2026-12-22T14:02:52.2146216Z skipping: no hosts matched
2026-12-22T14:02:52.2148373Z 
2026-12-22T14:02:52.2148857Z PLAY [local] *******************************************************************
2026-12-22T14:02:52.2149120Z skipping: no hosts matched
2026-12-22T14:02:52.2149445Z [WARNING]: Could not match supplied host pattern, ignoring: jboss
2026-12-22T14:02:52.2154574Z 
2026-12-22T14:02:52.2155164Z PLAY [Verificando serviços] ****************************************************
2026-12-22T14:02:52.2155383Z skipping: no hosts matched
2026-12-22T14:02:52.2158024Z 
2026-12-22T14:02:52.2158449Z PLAY [Configuração LDAP] *******************************************************
2026-12-22T14:02:52.2160317Z skipping: no hosts matched
2026-12-22T14:02:52.2163520Z 
2026-12-22T14:02:52.2163758Z PLAY [jboss] *******************************************************************
2026-12-22T14:02:52.2165375Z skipping: no hosts matched
2026-12-22T14:02:52.2166388Z 
2026-12-22T14:02:52.2166622Z PLAY [Stack Jboss] *************************************************************
2026-12-22T14:02:52.2166872Z skipping: no hosts matched
2026-12-22T14:02:52.2170527Z 
2026-12-22T14:02:52.2170925Z PLAY [jboss] *******************************************************************
2026-12-22T14:02:52.2171306Z skipping: no hosts matched
2026-12-22T14:02:52.2174112Z 
2026-12-22T14:02:52.2174398Z PLAY [jboss] *******************************************************************
2026-12-22T14:02:52.2174630Z skipping: no hosts matched
2026-12-22T14:02:52.2177515Z 
2026-12-22T14:02:52.2177731Z PLAY [jboss] *******************************************************************
2026-12-22T14:02:52.2178473Z skipping: no hosts matched
2026-12-22T14:02:52.2180895Z 
2026-12-22T14:02:52.2181360Z PLAY [Copiando deployments adicionais] *****************************************
2026-12-22T14:02:52.2181569Z skipping: no hosts matched
2026-12-22T14:02:52.2186246Z 
2026-12-22T14:02:52.2186470Z PLAY [Copiando modules adicionais] *********************************************
2026-12-22T14:02:52.2189938Z skipping: no hosts matched
2026-12-22T14:02:52.2190011Z 
2026-12-22T14:02:52.2190264Z PLAY [jboss] *******************************************************************
2026-12-22T14:02:52.2190725Z skipping: no hosts matched
2026-12-22T14:02:52.2191842Z 
2026-12-22T14:02:52.2192117Z PLAY [jboss] *******************************************************************
2026-12-22T14:02:52.2192422Z skipping: no hosts matched
2026-12-22T14:02:52.2195046Z 
2026-12-22T14:02:52.2195801Z PLAY [jboss] *******************************************************************
2026-12-22T14:02:52.2196233Z skipping: no hosts matched
2026-12-22T14:02:52.2197590Z 
2026-12-22T14:02:52.2197792Z PLAY [jboss] *******************************************************************
2026-12-22T14:02:52.2198015Z skipping: no hosts matched
2026-12-22T14:02:52.2200336Z 
2026-12-22T14:02:52.2200553Z PLAY [jboss] *******************************************************************
2026-12-22T14:02:52.2200756Z skipping: no hosts matched
2026-12-22T14:02:52.2203902Z 
2026-12-22T14:02:52.2204296Z PLAY [local] *******************************************************************
2026-12-22T14:02:52.2204631Z skipping: no hosts matched
2026-12-22T14:02:52.2207949Z [WARNING]: Could not match supplied host pattern, ignoring: instance_restart
2026-12-22T14:02:52.2212073Z 
2026-12-22T14:02:52.2212416Z PLAY [instance_restart] ********************************************************
2026-12-22T14:02:52.2212744Z skipping: no hosts matched
2026-12-22T14:02:52.2214777Z [WARNING]: Could not match supplied host pattern, ignoring: machine_reboot
2026-12-22T14:02:52.2217089Z 
2026-12-22T14:02:52.2217656Z PLAY [machine_reboot] **********************************************************
2026-12-22T14:02:52.2217925Z skipping: no hosts matched
2026-12-22T14:02:52.2220078Z 
2026-12-22T14:02:52.2220307Z PLAY [local] *******************************************************************
2026-12-22T14:02:52.2220516Z skipping: no hosts matched
2026-12-22T14:02:52.2222884Z [WARNING]: Could not match supplied host pattern, ignoring: instance_stop
2026-12-22T14:02:52.2225543Z 
2026-12-22T14:02:52.2226132Z PLAY [instance_stop] ***********************************************************
2026-12-22T14:02:52.2226429Z skipping: no hosts matched
2026-12-22T14:02:52.2228384Z 
2026-12-22T14:02:52.2228637Z PLAY [machine_reboot] **********************************************************
2026-12-22T14:02:52.2228894Z skipping: no hosts matched
2026-12-22T14:02:52.2231239Z 
2026-12-22T14:02:52.2231484Z PLAY [local] *******************************************************************
2026-12-22T14:02:52.2232006Z skipping: no hosts matched
2026-12-22T14:02:52.2234299Z [WARNING]: Could not match supplied host pattern, ignoring: escopo_execucao
2026-12-22T14:02:52.2236392Z 
2026-12-22T14:02:52.2236790Z PLAY [Executar o Start do Sirot Connector no escopo definido] ******************
2026-12-22T14:02:52.2237127Z skipping: no hosts matched
2026-12-22T14:02:52.2241734Z 
2026-12-22T14:02:52.2242338Z PLAY [local] *******************************************************************
2026-12-22T14:02:52.2242622Z skipping: no hosts matched
2026-12-22T14:02:52.2244966Z 
2026-12-22T14:02:52.2245221Z PLAY [Executar o Stop do Sirot Connector] **************************************
2026-12-22T14:02:52.2245483Z skipping: no hosts matched
2026-12-22T14:02:52.2248393Z 
2026-12-22T14:02:52.2248810Z PLAY [Configura TSM] ***********************************************************
2026-12-22T14:02:52.2249018Z skipping: no hosts matched
2026-12-22T14:02:52.2250948Z 
2026-12-22T14:02:52.2251647Z PLAY [jboss] *******************************************************************
2026-12-22T14:02:52.2253835Z skipping: no hosts matched
2026-12-22T14:02:52.2254088Z 
2026-12-22T14:02:52.2255124Z PLAY [Configura Control-M] *****************************************************
2026-12-22T14:02:52.2255483Z skipping: no hosts matched
2026-12-22T14:02:52.2257821Z 
2026-12-22T14:02:52.2258181Z PLAY [jboss] *******************************************************************
2026-12-22T14:02:52.2258425Z skipping: no hosts matched
2026-12-22T14:02:52.2261067Z 
2026-12-22T14:02:52.2261422Z PLAY [jboss] *******************************************************************
2026-12-22T14:02:52.2262066Z skipping: no hosts matched
2026-12-22T14:02:52.2264727Z 
2026-12-22T14:02:52.2265137Z PLAY [jboss] *******************************************************************
2026-12-22T14:02:52.2265482Z skipping: no hosts matched
2026-12-22T14:02:52.2275844Z 
2026-12-22T14:02:52.2276136Z PLAY [localhost] ***************************************************************
2026-12-22T14:02:52.2537913Z Tuesday 22 December 2026  11:02:52 -0300 (0:00:00.171)       0:00:00.171 ****** 
2026-12-22T14:02:52.3089224Z included: /opt/ads-agent/_work/r2440/a/esteira-jboss-vm-v2/roles/beyondtrust/tasks/main.yml for localhost
2026-12-22T14:02:52.3111548Z Tuesday 22 December 2026  11:02:52 -0300 (0:00:00.057)       0:00:00.229 ****** 
2026-12-22T14:03:03.9333668Z 
2026-12-22T14:03:03.9337471Z TASK [Consultar credencial no BeyondTrust] *************************************
2026-12-22T14:03:03.9338135Z fatal: [localhost]: FAILED! => {"changed": false, "cleanup_errors": [], "msg": "Erro ao criar Request: 409 Client Error: Conflict for url: ***/requests", "request_id": null}
2026-12-22T14:03:03.9343978Z 
2026-12-22T14:03:03.9344655Z PLAY RECAP *********************************************************************
2026-12-22T14:03:03.9344967Z localhost                  : ok=1    changed=0    unreachable=0    failed=1    skipped=0    rescued=0    ignored=0   
2026-12-22T14:03:03.9345102Z 
2026-12-22T14:03:03.9345879Z Tuesday 22 December 2026  11:03:03 -0300 (0:00:11.623)       0:00:11.853 ****** 
2026-12-22T14:03:03.9346128Z =============================================================================== 
2026-12-22T14:03:03.9346442Z Consultar credencial no BeyondTrust ------------------------------------ 11.62s
2026-12-22T14:03:03.9346739Z include_tasks ----------------------------------------------------------- 0.06s
2026-12-22T14:03:03.9347956Z Playbook run took 0 days, 0 hours, 0 minutes, 11 seconds
2026-12-22T14:03:04.0537493Z ERRO: Arquivo de credencial inexistente ou sem permissao de leitura
2026-12-22T14:03:04.0590520Z ##[error]Bash exited with code '1'.
2026-12-22T14:03:04.0629471Z ##[section]Finishing: Terraform-BT

