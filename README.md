oc rollout history dc/sineb-backend-des -n sineb-des | tail -5
oc get events -n sineb-des --sort-by=.lastTimestamp | grep -i quota

Sobre "já aumentamos uma vez"
Pelo managedFields, o spec dessa quota só foi gravado em 24/02/2025, quando ela foi criada. Ela continua com os valores originais (cpu 8, memory 9G, pods 8). Talvez você esteja lembrando de outro namespace, como o SIDSC, em que a memória foi para 8Gi.

Sugestão
Subir pods para 16 e manter CPU e memória. Cada deploy de DC Rolling precisa temporariamente de 2 vagas (o deployer e o pod novo), e os shields também fazem surge. Com 16 sobra espaço para mais de um deploy simultâneo.

bash
oc patch quota quota-resources -n sineb-des --type=merge -p '{"spec":{"hard":{"pods":"1
