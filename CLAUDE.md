# Treino de explicação de IA

Projeto de estudo para praticar, em voz alta, a explicação de conceitos de IA no formato de entrevista técnica.

## Estrutura

- `.claude/skills/treinar-explicacao-de-ia/SKILL.md`: a skill que conduz o treino. É a fonte da verdade sobre o passo a passo e os critérios de nota.
- `.env.example`: modelo das variáveis de ambiente, sem valores.

## Como trabalhar aqui

- Responda em português simples, com frases curtas.
- Quando eu escrever `treinar: <conceito>`, use a skill `treinar-explicacao-de-ia`.
- Para mudar o treino, edite o `SKILL.md`; não repita as regras dele neste arquivo.
- Mantenha as mudanças pequenas, com um assunto por commit.

## Segredos

- Chaves e senhas ficam só no `.env`, que está no `.gitignore`.
- Nunca escreva um segredo em código, documentação ou mensagem de commit.
- Variável nova entra no `.env.example` só com o nome, sem o valor.
- Antes de cada commit, confira o `git status` e o `git diff --staged`.
