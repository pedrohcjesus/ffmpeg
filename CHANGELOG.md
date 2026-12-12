# Changelog — Legendas de filmes e séries

Mudanças principais, mais recente no topo. Uma linha por mudança relevante.

## 2026-12-11

- Projeto fica com um agente só, o `legendas-lead`; o tradutor virou roteiro (`.claude/playbooks/brazilian-portuguese-translator.md`) para ajudantes genéricos, um por pedaço, em paralelo (decisão do Pedro).

## 2026-12-08

- Registrado na memória que o pen drive da TV precisa estar em FAT32 (o Pedro confirmou que assistiu o filme).

## 2026-12-04

- Legenda em português vira skill (`adding-portuguese-subtitles-to-videos`): confere as faixas, traduz com Sonnet no esforço médio (o Pedro trocou o Haiku no mesmo dia) e coloca dentro do vídeo, sem `.srt` solto (pedido do Pedro, R-0027 e R-0028).
- As `.eng.srt` e `.por.srt` soltas de "You Can See Everything" foram apagadas a pedido dele; as faixas continuam dentro do vídeo.
- Legenda pt-BR de "You Can See Everything" (2026) entregue: arquivo `.por.srt` e nova faixa dentro do MKV, sem recodificar (pedido do Pedro).

## 2026-11-25

- Reorganização: `prompts/extract-subtitle.md`, `prompts/translate-subtitle.md` (nomes em kebab-case), notas em `referencias/` e pedidos em `pedidos/` (ignorada pelo Git).
- Regras de tradução de 2026-07-25 (trabalho do Pedro) commitadas em commit separado, a pedido dele.
- Time criado: `legendas-lead` e `legendas-brazilian-portuguese-translator`; trio `AGENTS.md`, `CLAUDE.md`, `CHANGELOG.md`.
- Pasta do projeto renomeada de `ffmpeg/ffmpeg` para `legendas-de-filmes-e-series`.

## 2026-07-25

- Regras de tradução refinadas (nomes próprios, naturalidade, palavrões).

## 2026-06-28

- Skill `extract-subtitle` criada e prompts de extração atualizados.
