# Repositorio Jogo

Aplicativo responsivo planejado em Python e PostgreSQL para consultar mapas,
nós e adversários de um jogo de luta, além de recomendar elencos para ataque e
defesa.

> Este repositório contém apenas a estrutura e a documentação iniciais. Os
> módulos descritos abaixo ainda precisam ser implementados.

## Módulos planejados

- **Missões coletivas:** Guerra de Aliança (ataque e defesa, em duas
  dificuldades), Missão de Aliança (três dificuldades) e RAID (duas
  dificuldades).
- **Missões individuais:** Manopla, Época e Necro, com recomendações separadas
  por Herói, Vilão e Normal.
- **Catálogo e filtros:** seis classes, raridades 6★ e 7★ e busca combinada por
  habilidades, imunidades e debilitações.
- **Perfis e elenco:** Líder, Oficial e Membro, com sugestões para defesa e
  ataque.
- **Mapas e dados:** referências visuais do Figma vinculadas a nós armazenados
  no PostgreSQL.

## Estrutura inicial

- `docs/` — especificações, diagramas e contratos de dados.
- `backend/app/` — API e regras de recomendação.
- `frontend/assets/figma/` — mapas base e sprites.
- `database/migrations/` — migrações SQL para membros, nós, caminhos e
  adversários.
- `scripts/` — utilitários de importação e automação.

## Desenvolvimento

As instruções de instalação, execução e testes serão adicionadas quando a
implementação e as ferramentas do projeto forem definidas.
