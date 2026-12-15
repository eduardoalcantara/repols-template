# template-changes.md

## 1.1.0 — 2026-12-13

- **Versão:** 1.1.0
- **Data:** 2026-12-13
- **O que mudou:** ao entregar o template, o repols grava no `.managed-repo` a regra de conteúdo fim.
- **Por quê:** a IA já lê esse arquivo. A regra fica no lugar que ela segue.
- **Arquivos afetados:** a seção `rules` do `.managed-repo`.
- **O que a IA do repo alvo deve fazer:** seguir a regra que o repols gravou no `.managed-repo`. No `AGENTS.md`, mescle o arquivo que o repositório já tem com `_AGENTS.md`. Não substitua o arquivo do usuário. Conserve o texto que ele já escreveu e complemente com a regra do repols e com as regras do template. Um repositório usado há tempos conserva o `AGENTS.md` que já tinha. Você é quem melhor sabe se este repositório é novo ou se já tem conteúdo fim criado por você. Se for novo, o produto nasce em `/core` e não há o que mover. Se já existe conteúdo fim, defina, do que já está no repositório, o que deve ir para `core/`. Não mova nem altere repositórios filhos (pastas com `.git` próprio): eles são autônomos e têm seu próprio ciclo de vida; se julgar que um repositório filho deve ir para `core/`, não o mova por conta própria e pergunte explicitamente ao usuário antes. Ao mover o conteúdo fim do próprio repositório, atualize as referências de pastas e arquivos que esses movimentos exigem, nos objetos que você move e nos objetos que você não move. Mostre essa lista e essas referências, e só aplique depois de um sim.

## 1.0.0 — 2026-12-13

- **Versão:** 1.0.0
- **Data:** 2026-12-13
- **O que mudou:** primeira montagem do mini-repo a partir do template.
- **Por quê:** o mini-repo passa a ter git próprio e um `_` no início do nome de cada arquivo.
- **Arquivos afetados:** a árvore do template, exceto `.git`.
- **O que a IA do repo alvo deve fazer:** tirar exatamente um `_` do início do nome ao levar um arquivo para o lugar dele. Em conflito, vale a norma local daquele repo.
