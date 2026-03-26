# StartSe Skills

Coleção de skills para [Claude Code](https://docs.anthropic.com/en/docs/claude-code) voltadas a estratégia e operações com IA.

## O que são Skills?

Skills são arquivos Markdown que você instala em `~/.claude/skills/`. O Claude Code detecta essas skills automaticamente e as usa como contexto especializado — basta mencionar o assunto em qualquer conversa e a skill é ativada.

## Skills disponíveis

| Skill | Descrição | Triggers principais |
|-------|-----------|---------------------|
| [ai-canvas](skills/ai-canvas/) | Framework estratégico da StartSe para estruturar problemas de negócio antes de propor soluções com IA | Mencionar "AI Canvas", StartSe, estruturar problema de negócio com IA, anexar imagem de canvas, ou descrever um problema de negócio + IA |

## Instalacao

### Via `npx` (recomendado)

```bash
npx skills add https://github.com/rprrafa/skills/skills/ai-canvas
```

### Manual

```bash
git clone https://github.com/rprrafa/skills.git
cp -r skills/skills/ai-canvas ~/.claude/skills/ai-canvas
```

Apos a instalacao, o Claude Code detecta a skill automaticamente. Basta mencionar o assunto em qualquer conversa.

## Como usar

Exemplos de prompts que ativam a skill **ai-canvas**:

- "Quero criar um AI Canvas para o meu projeto"
- "Tenho um problema de negocio e quero estruturar com IA"
- "Revisa esse AI Canvas" (anexando uma imagem do canvas preenchido)
- "Como aplicar IA para resolver [descreva o problema]?"

## Como contribuir

1. Crie um diretorio em `skills/` usando kebab-case:

```
skills/
  minha-nova-skill/
    SKILL.md
```

2. Use este template minimo para o `SKILL.md`:

```markdown
---
name: minha-nova-skill
description: >
  Descricao clara do que a skill faz.
  Inclua os triggers explicitos: quando o Claude Code deve ativar esta skill.
---

# Nome da Skill

## O que faz
Explicacao do proposito e contexto.

## Como funciona
Instrucoes de comportamento para o Claude Code.
```

3. Use a skill `ai-canvas` como referencia de estrutura.

## Licenca

MIT
