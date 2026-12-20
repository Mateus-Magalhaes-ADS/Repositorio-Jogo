# Arquitetura inicial

## Visão lógica

O sistema será uma aplicação web responsiva composta por:

- **Interface:** telas de mapas, catálogo, filtros, login e gestão de elenco.
- **API Python:** autenticação, autorização, consulta de dados e operações de
  administração.
- **Serviços de domínio:** regras de missão, filtros e cálculo das
  recomendações de ataque e defesa.
- **PostgreSQL:** usuários, personagens, elencos, missões, nós e rotações de
  adversários/dicas.
- **Ativos do Figma:** mapas estruturais e sprites referenciados pelos nós.

## Mapas e atualizações

Os caminhos e a posição dos nós formam a estrutura estável do mapa. Cada nó
recebe um `node_id` persistente. A associação do adversário e as dicas da
rotação ficam em dados mutáveis no PostgreSQL, vinculados a esse identificador.
Assim, a atualização de uma temporada não exige redesenhar o mapa.

## Acesso

O sistema terá autenticação e autorização por perfil:

- **Líder:** acesso total, gestão de Oficiais e Membros, mapas, dicas e próprio
  elenco.
- **Oficial:** gestão de Membros, apoio à gestão de ataque/defesa da aliança e
  próprio elenco.
- **Membro:** consulta de mapas, dicas e filtros; gestão do próprio elenco.

As senhas devem ser armazenadas como hashes. A implementação e o mecanismo de
autenticação ainda serão escolhidos.

## Stack e decisões pendentes

O documento de referência propõe avaliar FastAPI com Jinja2/HTMX ou Django.
Nenhum framework ou ORM foi selecionado; por isso, o repositório mantém apenas
uma estrutura modular de backend e não fixa dependências ainda.

Também estão pendentes os contratos da API, o modelo físico do banco, a fonte
dos dados de personagens e o formato final dos mapas. O [modelo de dados
proposto](modelo-de-dados.md) é conceitual e deve ser validado antes das
migrações.
