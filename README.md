2026-12-22T19:19:31.8799202Z ##[section]Starting: Terraform apply
2026-12-22T19:19:31.8804112Z ==============================================================================
2026-12-22T19:19:31.8804236Z Task         : Bash
2026-12-22T19:19:31.8804307Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-22T19:19:31.8804414Z Version      : 3.227.0
2026-12-22T19:19:31.8804483Z Author       : Microsoft Corporation
2026-12-22T19:19:31.8804576Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-22T19:19:31.8804684Z ==============================================================================
2026-12-22T19:19:32.0548566Z Generating script.
2026-12-22T19:19:32.0562516Z ========================== Starting Command Output ===========================
2026-12-22T19:19:32.0576343Z [command]/bin/bash /opt/ads-agent/_work/_temp/caf0fe1e-5752-4434-b230-749a5eae1b7b.sh
2026-12-22T19:19:34.5065233Z data.vsphere_folder.folder: Reading...
2026-12-22T19:19:34.5065570Z data.vsphere_datacenter.dc: Reading...
2026-12-22T19:19:34.5067929Z data.vsphere_tag_category.addr: Reading...
2026-12-22T19:19:34.5108434Z data.vsphere_folder.folder: Read complete after 0s [id=group-v22]
2026-12-22T19:19:34.8859122Z data.vsphere_tag_category.addr: Read complete after 0s [id=urn:vmomi:InventoryServiceCategory:40fbf91f-3227-40d6-9785-a481d122536e:GLOBAL]
2026-12-22T19:19:34.8876681Z data.external.consulta_tag: Reading...
2026-12-22T19:19:34.8923048Z data.vsphere_datacenter.dc: Read complete after 0s [id=datacenter-21]
2026-12-22T19:19:35.1555730Z data.vsphere_network.network: Reading...
2026-12-22T19:19:35.1561056Z data.vsphere_resource_pool.pool: Reading...
2026-12-22T19:19:35.1569077Z data.vsphere_datastore.datastore: Reading...
2026-12-22T19:19:35.1569457Z data.vsphere_network.network_bck: Reading...
2026-12-22T19:19:35.1574170Z data.vsphere_network.network_bck_1: Reading...
2026-12-22T19:19:35.1576871Z data.vsphere_compute_cluster.cluster: Reading...
2026-12-22T19:19:35.1577322Z data.vsphere_virtual_machine.template: Reading...
2026-12-22T19:19:35.1777937Z data.vsphere_network.network: Read complete after 0s [id=dvportgroup-68733]
2026-12-22T19:19:35.1797824Z data.vsphere_network.network_bck_1: Read complete after 0s [id=dvportgroup-1065714]
2026-12-22T19:19:35.1803608Z data.vsphere_network.network_bck: Read complete after 0s [id=dvportgroup-72342]
2026-12-22T19:19:35.1829405Z data.vsphere_resource_pool.pool: Read complete after 0s [id=resgroup-1062077]
2026-12-22T19:19:35.2034254Z data.vsphere_datastore.datastore: Read complete after 0s [id=datastore-829894]
2026-12-22T19:19:35.2036127Z data.vsphere_compute_cluster.cluster: Read complete after 0s [id=domain-c710514]
2026-12-22T19:19:40.7628158Z data.external.consulta_tag: Read complete after 6s [id=-]
2026-12-22T19:19:40.7694979Z 
2026-12-22T19:19:40.7695742Z Error: error fetching virtual machine: vm 'eap71-jdk8-apache24-rhel79-v012_CLONE' not found
2026-12-22T19:19:40.7695909Z 
2026-12-22T19:19:40.7696107Z   with data.vsphere_virtual_machine.template,
2026-12-22T19:19:40.7696362Z   on main.tf line 39, in data "vsphere_virtual_machine" "template":
2026-12-22T19:19:40.7696577Z   39: data "vsphere_virtual_machine" "template" {
2026-12-22T19:19:40.7696673Z 
2026-12-22T19:19:40.9151245Z grep: tfplan.json: Arquivo ou diretório não encontrado
2026-12-22T19:20:42.6326221Z data.vsphere_datacenter.dc: Reading...
2026-12-22T19:20:42.6326618Z data.vsphere_folder.folder: Reading...
2026-12-22T19:20:42.6326885Z data.vsphere_tag_category.addr: Reading...
2026-12-22T19:20:42.6394856Z data.vsphere_folder.folder: Read complete after 0s [id=group-v22]
2026-12-22T19:20:43.0221941Z data.vsphere_datacenter.dc: Read complete after 0s [id=datacenter-21]
2026-12-22T19:20:43.0480263Z data.vsphere_tag_category.addr: Read complete after 0s [id=urn:vmomi:InventoryServiceCategory:40fbf91f-3227-40d6-9785-a481d122536e:GLOBAL]
2026-12-22T19:20:43.0494556Z data.external.consulta_tag: Reading...
2026-12-22T19:20:43.2551378Z data.vsphere_network.network: Reading...
2026-12-22T19:20:43.2562236Z data.vsphere_network.network_bck_1: Reading...
2026-12-22T19:20:43.2565721Z data.vsphere_compute_cluster.cluster: Reading...
2026-12-22T19:20:43.2566319Z data.vsphere_network.network_bck: Reading...
2026-12-22T19:20:43.2566968Z data.vsphere_resource_pool.pool: Reading...
2026-12-22T19:20:43.2578750Z data.vsphere_virtual_machine.template: Reading...
2026-12-22T19:20:43.2585743Z data.vsphere_datastore.datastore: Reading...
2026-12-22T19:20:43.2811300Z data.vsphere_network.network_bck_1: Read complete after 0s [id=dvportgroup-1065714]
2026-12-22T19:20:43.2811852Z data.vsphere_network.network: Read complete after 0s [id=dvportgroup-68733]
2026-12-22T19:20:43.2817397Z data.vsphere_resource_pool.pool: Read complete after 0s [id=resgroup-1062077]
2026-12-22T19:20:43.2829819Z data.vsphere_network.network_bck: Read complete after 0s [id=dvportgroup-72342]
2026-12-22T19:20:43.2996263Z data.vsphere_compute_cluster.cluster: Read complete after 0s [id=domain-c710514]
2026-12-22T19:20:43.3078391Z data.vsphere_datastore.datastore: Read complete after 0s [id=datastore-829894]
2026-12-22T19:20:48.3389095Z data.external.consulta_tag: Read complete after 5s [id=-]
2026-12-22T19:20:48.3443071Z 
2026-12-22T19:20:48.3443572Z Error: error fetching virtual machine: vm 'eap71-jdk8-apache24-rhel79-v012_CLONE' not found
2026-12-22T19:20:48.3443705Z 
2026-12-22T19:20:48.3443884Z   with data.vsphere_virtual_machine.template,
2026-12-22T19:20:48.3444111Z   on main.tf line 39, in data "vsphere_virtual_machine" "template":
2026-12-22T19:20:48.3444319Z   39: data "vsphere_virtual_machine" "template" {
2026-12-22T19:20:48.3446374Z 
2026-12-22T19:20:48.4920352Z ##[error]Bash exited with code '1'.
2026-12-22T19:20:48.4921216Z ##[error]Bash wrote one or more lines to the standard error stream.
2026-12-22T19:20:48.4922039Z ##[error]
Error: error fetching virtual machine: vm 'eap71-jdk8-apache24-rhel79-v012_CLONE' not found

  with data.vsphere_virtual_machine.template,
  on main.tf line 39, in data "vsphere_virtual_machine" "template":
  39: data "vsphere_virtual_machine" "template" {


2026-12-22T19:20:48.4922730Z ##[error]grep: tfplan.json
2026-12-22T19:20:48.4923364Z ##[error]: Arquivo ou diretório não encontrado

2026-12-22T19:20:48.4924194Z ##[error]
Error: error fetching virtual machine: vm 'eap71-jdk8-apache24-rhel79-v012_CLONE' not found

  with data.vsphere_virtual_machine.template,
  on main.tf line 39, in data "vsphere_virtual_machine" "template":
  39: data "vsphere_virtual_machine" "template" {


2026-12-22T19:20:48.4950302Z ##[section]Finishing: Terraform apply
