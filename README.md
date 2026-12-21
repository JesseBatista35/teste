Agent job 1

View raw log
Agent: cadsvitrlx103.agil.caixa.gov.br
Started: Just now
Duration: 16s

Job preparation parameters
1 queue time variable used
Job live console data:
Starting: Agent job 1
Async Command Start: DetectDockerContainer
Async Command End: DetectDockerContainer
Async Command Start: DetectDockerContainer
Async Command End: DetectDockerContainer
Finishing: Agent job 1


Bash Script

View raw log
Starting: Bash Script
==============================================================================
Task         : Bash
Description  : Run a Bash script on macOS, Linux, or Windows
Version      : 3.227.0
Author       : Microsoft Corporation
Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
==============================================================================
Generating script.
========================== Starting Command Output ===========================
/bin/bash /opt/ads-agent/_work/_temp/55c3b78d-3896-48b9-aa70-94256ebde684.sh
Agente: cadsvitrlx103.agil.caixa.gov.br
Cache: /opt/ads-agent/_work/_tool
10.24.1
12.22.12
14.18.2
16.14.0
18.19.0
20.18.2
22.13.1
8.11.1
Node do sistema: /bin/node v10.24.1
Finishing: Bash Script



mudei o agente para node

e mudei a versao para 18.x


Starting: Use Node 18.x
==============================================================================
Task         : Node.js tool installer
Description  : Finds or downloads and caches the specified version spec of Node.js and adds it to the PATH
Version      : 0.225.0
Author       : Microsoft Corporation
Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/tool/node-js
==============================================================================
Found tool in cache: node 18.19.0 x64
Prepending PATH environment variable with directory: /opt/ads-agent/_work/_tool/node/18.19.0/x64/bin
Finishing: Use Node 18.x


      128 |     const detalhes = detalhesDoErro(erro);
    > 129 |     expect(detalhes).toContain(jasmine.objectContaining({ rotulo: 'Status HTTP', valor: '502' }));
          |                                ^
      130 |     expect(detalhes).toContain(jasmine.objectContaining({ rotulo: 'Programa', valor: 'LCRP001' }));
      131 |     expect(detalhes).toContain(jasmine.objectContaining({ rotulo: 'Stack trace', valor: 'trace', preformatado: true }));
      132 |   });

      at src/app/features/parametros-produtos/produto.service.spec.ts:129:32
      at _ZoneDelegate.invoke (node_modules/zone.js/bundles/zone.umd.js:410:32)
      at ProxyZoneSpec.Object.<anonymous>.ProxyZoneSpec.onInvoke (node_modules/zone.js/bundles/zone-testing.umd.js:2219:43)
      at _ZoneDelegate.invoke (node_modules/zone.js/bundles/zone.umd.js:409:38)
      at ZoneImpl.run (node_modules/zone.js/bundles/zone.umd.js:145:47)
      at Object.wrappedFunc (node_modules/zone.js/bundles/zone-testing.umd.js:449:38)

PASS src/app/core/auth/token.interceptor.spec.ts
PASS src/app/core/auth/keycloak.service.spec.ts
PASS src/app/features/parametros-produtos/produto.filtro.spec.ts
PASS src/single-spa/module-context.spec.ts

=============================== Coverage summary ===============================
Statements   : 95.62% ( 131/137 )
Branches     : 92.15% ( 47/51 )
Functions    : 93.18% ( 41/44 )
Lines        : 96.42% ( 108/112 )
================================================================================

Test Suites: 1 failed, 4 passed, 5 total
Tests:       1 failed, 26 passed, 27 total
Snapshots:   0 total
Time:        8.732 s
Ran all test suites.
##[error]Bash exited with code '1'.
Finishing: Build Application
