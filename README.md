Prezado(a),

Verificamos que o projeto SIDEO-DES não possui cota de recursos (ResourceQuota/LimitRange) que limite memória ou quantidade de pods. Também não identificamos falta de capacidade nos nodes: no teste realizado, o pod do backend DES4 foi alocado imediatamente. Por isso, não foi necessário aumentar os recursos do projeto.

A indisponibilidade dos ambientes DES4 e DES5 era causada por configuração: as variáveis secretas SECRET_DB2 e SIDEO_CLIENT_SECRET estavam sem valor nos grupos SIDEO-BACKEND-DES4 e SIDEO-BACKEND-DES5. Sem a senha, o backend não conectava ao banco de dados e o deploy não era concluído.

Ações realizadas:
- Preenchimento das variáveis nos grupos do DES4 e do DES5;
- Execução da release do SIDEO-backend (20261222.1124-1.0.33.10-SNAPSHOT) nos stages EC DES4 e EC DES5, com sucesso;
- Ativação dos pods de backend e frontend dos dois ambientes.

Com isso, os 5 ambientes (DES, DES2, DES3, DES4 e DES5) estão em execução.

Recomendamos que a equipe do SIDEO confira os valores de B3_AUTH_CLIENT_SECRET, B3_AUTH_PASSWORD e _ENV.SIDEO_API_KEY nos grupos do DES4 e do DES5, pois também podem estar vazios.

Atenciosamente,
Jessé Batista
CTIS / CESTI / Esteiras DevOps
