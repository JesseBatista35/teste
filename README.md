
Prezados,

Informamos que o erro na step "Build Application" da pipeline SIDCX-mf-credito-rotativo foi tratado, e a build foi concluída com sucesso a partir da branch de teste Cesti-Teste.

1 - Ajuste realizado na esteira (já aplicado, sem ação do projeto):
O agente utilizado anteriormente possuía Node.js somente até a versão 16.14.0, e o Angular CLI do projeto exige no mínimo a 18.19. A pipeline foi direcionada para um agente que possui versão compatível, e a versão do Node.js foi atualizada na esteira.

2 - Ajuste necessário no código (ação do projeto):
Após a correção do Node.js, o "ng build" passou, mas a step ainda falhava no "npm test", no arquivo:
src/app/features/parametros-produtos/produto.service.spec.ts (linhas 129 a 131)

O teste utilizava "jasmine.objectContaining", porém o projeto executa os testes com Jest. A correção feita na branch Cesti-Teste foi:
De:   expect(detalhes).toContain(jasmine.objectContaining({ ... }));
Para: expect(detalhes).toContainEqual(expect.objectContaining({ ... }));

Solicitamos que a equipe do projeto:
- Analise as alterações da branch Cesti-Teste;
- Aplique a correção na branch develop, diretamente ou por meio de Pull Request;
- Gere uma nova build a partir da develop.

Ressaltamos que a build da develop continuará falhando até que essa correção seja aplicada.

Atenciosamente,
Jessé Batista
Esteira DevOps NPRD
