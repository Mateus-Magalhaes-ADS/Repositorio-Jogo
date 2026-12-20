# Modelo de dados proposto

Este é um modelo conceitual inicial derivado do documento de referência. Os
nomes e relacionamentos devem ser validados antes da criação das migrações.

## Entidades

| Entidade | Responsabilidade e campos conceituais |
| --- | --- |
| `usuario` | Identidade, nome, e-mail, hash de senha, perfil (`lider`, `oficial` ou `membro`) e usuário que realizou o cadastro, quando aplicável. |
| `personagem` | Nome, classe, alinhamento (`normal`, `vilao`, `heroi`), habilidades, imunidades, debilitações e URL da imagem. |
| `elenco_usuario` | Associação entre usuário e personagem, com raridade (6 ou 7 estrelas), rank/posição, duplicação e ascensão. |
| `missao` | Nome, tipo (`coletiva` ou `individual`) e dificuldade. |
| `mapa_no` | `node_id` estável, missão, caminho, descrição e coordenadas do nó. |
| `no_adversario` | Associação mutável entre nó e personagem adversário, com dicas, respostas sugeridas e vigência da rotação/temporada. |

## Relacionamentos

- Um usuário pode possuir vários registros de elenco; cada registro referencia
  um personagem.
- Uma missão contém vários nós; cada nó pertence a um caminho da missão.
- Um nó pode ter diferentes associações de adversário ao longo de temporadas.
- As recomendações usam os personagens do elenco, as características do nó e
  as características do adversário.
- O perfil do usuário determina as operações administrativas permitidas.

## Integridade e decisões pendentes

- `node_id` deve permanecer estável entre rotações do mapa.
- Raridade deve aceitar apenas 6 ou 7; duplicação, valores de 0 a 200.
- Guardar senha somente como hash, nunca em texto puro.
- Como habilidades, imunidades e debilitações podem ser múltiplas, avaliar
  tabelas relacionadas em vez de colunas de texto único.
- Definir se uma rotação é identificada por temporada, intervalo de vigência ou
  ambos.
- Definir cardinalidades, chaves estrangeiras, índices e estratégia de
  exclusão lógica antes das migrações.
- Em PostgreSQL, `SMALLINT` não usa largura entre parênteses; usar uma
  restrição como `CHECK (duplicacao BETWEEN 0 AND 200)`.
