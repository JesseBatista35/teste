Em src/app/features/parametros-produtos/produto.service.spec.ts, linhas 129 a 131:


expect(detalhes).toContainEqual(expect.objectContaining({ rotulo: 'Status HTTP', valor: '502' }));
expect(detalhes).toContainEqual(expect.objectContaining({ rotulo: 'Programa', valor: 'LCRP001' }));
expect(detalhes).toContainEqual(expect.objectContaining({ rotulo: 'Stack trace', valor: 'trace', preformatado: true }));


