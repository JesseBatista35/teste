. Agora, enquanto o pod está de pé (depois dos 600 segundos ele é removido):

bash
oc get pods -n sideo-des | grep des4
oc describe pod sideo-backend-des4-des-7-p7c2p -n sideo-des
oc logs sideo-backend-des4-des-7-p7c2p -n sideo-des --tail=300

Se já tiver sumido, rode de novo o oc rollout latest dc/sideo-backend-des4-des -n sideo-des e pegue o log do pod novo.

No describe, olhe Restart Count, Last State e, nos eventos, Readiness probe failed. Um OOMKilled ali ainda apontaria para memória, mas do container.

2. Comparar o des4 com o des3, que funciona

bash
oc get dc sideo-backend-des3-des -n sideo-des -o yaml > /tmp/des3.yaml
oc get dc sideo-backend-des4-des -n sideo-des -o yaml > /tmp/des4.yaml
diff /tmp/des3.yaml /tmp/des4.yaml

Procure diferenças em:

Probe: path, porta e initialDelaySeconds.
Variáveis de ambiente: URL de banco, SSO ou variável com placeholder não substituído.
Secrets, configmaps e volumes: nome apontando para algo que não existe ou é de outro ambiente.
Imagem: tag diferente.

Antes de me mandar, mascare senhas e tokens que aparecerem no diff ou no log.

3. Deixar o des5 para depois. Ele tem os mesmos recursos e também está com réplica 0. Se a causa do des4 for configuração, é provável que o des5 precise do mesmo ajuste.

Me mande o describe e o log do pod, que devem mostrar onde a subida para.
