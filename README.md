# Repositorio Jogo

Aplicação web responsiva planejada em Python e PostgreSQL para centralizar
mapas, dicas de combate, catálogo de personagens, elencos de jogadores e
recomendações estratégicas.

> **Status:** documentação e estrutura inicial. A stack web, o modelo físico do
> banco e as funcionalidades ainda precisam ser definidos e implementados.

## Escopo

- **Missões coletivas:** Guerra de Aliança (ataque e defesa, duas dificuldades),
  Missão de Aliança (três dificuldades) e RAID (duas dificuldades), com nós,
  adversários, counters e dicas.
- **Missões individuais:** Manopla, Época e Necro, com mapas e recomendações
  segmentadas por Normal, Vilão e Herói.
- **Catálogo e filtros:** seis classes (Habilidade, Mutante, Místico, Cósmico,
  Científico e Tecnológico), personagens 6★ e 7★ e filtros combinados por
  habilidades, imunidades e debilitações.
- **Acesso e elencos:** login e perfis Líder, Oficial e Membro; cada jogador
  registra classe, raridade, rank, duplicação e ascensão dos personagens.
- **Mapas dinâmicos:** mapas estruturais baseados no Figma, com nós estáveis
  identificados por `node_id`; adversários e dicas podem mudar por temporada.
- **Recomendações:** sugestões de defesa e ataque calculadas a partir dos nós,
  adversários e elencos cadastrados.

## Estrutura

- `app/api/` — rotas e endpoints.
- `app/core/` — configuração, conexão ao PostgreSQL e segurança/RBAC.
- `app/models/` — modelos de dados.
- `app/schemas/` — validação de dados.
- `app/services/` — regras de negócio e recomendações.
- `app/static/` — CSS, JavaScript, ícones e referências visuais do Figma.
- `app/templates/` — telas e templates responsivos.
- `database/migrations/` — migrações do PostgreSQL.
- `database/seeds/` — carga inicial de dados.
- `docs/` — requisitos, arquitetura, modelo de dados e roadmap.
- `scripts/` — utilitários de importação e automação.

## Decisões em aberto

- Framework Python: FastAPI com Jinja2/HTMX, Django ou outra opção.
- ORM, formato das migrações e estratégias de autenticação.
- Layout definitivo dos mapas e fonte dos dados de personagens.
- Dependências e manifesto Python, a definir junto com a stack.

Consulte [requisitos](docs/requisitos.md), [arquitetura](docs/arquitetura.md),
[modelo de dados](docs/modelo-de-dados.md) e [roadmap](docs/roadmap.md).
