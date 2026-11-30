⚠️ Indisponibilidade NFS – Isilon CADSVISISD4 (nfsctcnprd.ctc.caixa) – NPRD

Pessoal, desde ~12h30 de hoje (30/11) há indício de falha geral no NFS nfsctcnprd.ctc.caixa (Isilon CADSVISISD4, IPs 192.168.224.x), afetando DES e TQS.

Sintomas:

OKD4 NPRD: pods presos em ContainerCreating com mount.nfs: access denied by server, Connection timed out ou No route to host, variando por worker. Há pelo menos 16 namespaces com o erro: sigcb, sicow, sigfa, sigpf, siapf, siapo, sidro, siipc, siptn, sired, sirft, sirmc, sismn, sivgl, sample.
VMs (esteira-jboss-vm-v2): a release falha na task "Validando conectividade TCP com servidor NFS" (timeout na porta 2049). Exemplo: caddeapllx1790 (SISME).

Encaminhamento: já encaminhado ao armazenamento.

WO0000082492950: SIGCB-backend
WO0000082496981: SISME-rotinas

Orientação:

Se chegar demanda com esse erro, não alterem PV, esteira ou release: o problema não é da aplicação.
Respondam ao solicitante informando a indisponibilidade do storage, citem as W.O. acima e repassem ao armazenamento.
Aplicações que já estavam no ar continuam rodando (ex.: SIGCB na revisão anterior). O que falha são novos deploys e restarts que precisam montar o volume.
