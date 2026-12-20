# Requisitos do produto

## Visão geral

Centralizar o conhecimento tático de uma aliança e de jogadores individuais em
uma interface para desktop e dispositivos móveis. O sistema combina mapas
estruturais e estáveis, adversários atualizados por rotação, dados de
personagens e elencos cadastrados para apresentar dicas e recomendações.

## Funcionalidades

### Missões coletivas

- **Guerra de Aliança:** duas dificuldades, com áreas distintas para
  posicionamento defensivo e ataque.
- **Missão de Aliança:** três dificuldades.
- **RAID:** duas dificuldades.
- Para cada missão, apresentar mapa, caminho, nó, adversário, dicas de combate
  e counters sugeridos.
- Considerar os efeitos do nó ao apresentar as respostas e dicas.

### Missões individuais

- Disponibilizar mapas completos para Manopla, Época e Necro.
- Exibir caminhos, adversários, descrição dos nós e dicas de combate.
- Permitir filtrar recomendações por **Normal**, **Vilão** e **Herói**.

### Catálogo e filtros

- Organizar personagens pelas classes Habilidade, Mutante, Místico, Cósmico,
  Científico e Tecnológico.
- Exibir imagem, características, habilidades, imunidades e debilitações.
- Permitir selecionar múltiplas habilidades, imunidades e/ou debilitações.
- Retornar personagens que atendam simultaneamente aos critérios selecionados.

### Mapas e dados dinâmicos

- Basear o layout visual dos mapas em protótipos do Figma.
- Mostrar caminhos, posições de nós e adversários e painel de detalhes do nó
  selecionado.
- Manter identificadores `node_id` estáveis para os nós.
- Permitir atualizar adversários e dicas por rotação/temporada sem redesenhar o
  mapa.

### Acesso e gestão de elenco

- Autenticar usuários e aplicar permissões de Líder, Oficial e Membro.
- Restringir cada perfil às operações descritas em
  [arquitetura](arquitetura.md#acesso).
- Permitir que cada usuário cadastre o próprio elenco com classe, raridade
  (6★ ou 7★), rank/nível, duplicação (0 a 200) e ascensão.

### Recomendações

- **Defesa da Guerra de Aliança:** sugerir personagens e posicionamentos a
  partir dos elencos cadastrados e dos nós defensivos.
- **Ataque:** cruzar as características do elenco com requisitos do nó e do
  adversário, ranqueando counters para missões coletivas e individuais.
- Aplicar os filtros Normal, Vilão e Herói nas recomendações das missões
  individuais.

## Critérios de validação futuros

- Um mapa pode manter os mesmos nós e coordenadas enquanto a associação de
  adversário/dicas muda entre temporadas.
- Um filtro com mais de uma característica retorna somente personagens que
  atendem a todas as características selecionadas.
- Membros não podem executar operações reservadas a Líderes ou Oficiais.
- Recomendações consideram missão, nó, adversário, características do elenco e
  categoria de alinhamento quando aplicável.

Esses requisitos descrevem o escopo inicial; regras detalhadas, critérios de
ranqueamento e contratos de API ainda precisam ser especificados.
