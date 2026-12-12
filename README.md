# Legendas de filmes e séries

Pega a legenda que o vídeo já tem (em inglês ou outra língua), traduz para o português brasileiro e coloca como nova faixa dentro do próprio vídeo. Os vídeos ficam em `~/Movies` (fora do espaço de trabalho).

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

Em qualquer conversa do Claude Code do espaço, peça a legenda em português dizendo o filme ou série. Quem pedir só a extração recebe o `.srt` ao lado do vídeo.
