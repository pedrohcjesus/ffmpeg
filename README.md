# Legendas de filmes e séries

Extrai a legenda de um vídeo com o ffmpeg e traduz para o português brasileiro. Os vídeos ficam em `~/Movies` (fora do espaço de trabalho); a legenda sai ao lado do vídeo.

## Estrutura

```
legendas-de-filmes-e-series/
├── AGENTS.md  CLAUDE.md  CHANGELOG.md   regras para agentes, entrada do Claude, mudanças
├── prompts/
│   ├── extract-subtitle.md              passo a passo da extração
│   └── translate-subtitle.md            regras da tradução para o português brasileiro
├── referencias/
│   ├── extrair-legenda-de-um-arquivo.md       comandos do ffmpeg para um vídeo
│   └── extrair-legendas-de-varios-arquivos.md comando em laço para vários vídeos
├── pedidos/                             pedidos pontuais (ficam só neste computador, fora do Git)
└── .claude/                             agentes e a skill `extract-subtitle`
```

## Como usar

Abra uma conversa do Claude Code nesta pasta e diga o filme ou série. O líder (`legendas-lead`) extrai a legenda pela skill `extract-subtitle` e o tradutor (`legendas-brazilian-portuguese-translator`) entrega o arquivo traduzido.
