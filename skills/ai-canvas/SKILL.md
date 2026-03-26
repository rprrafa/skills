---
name: ai-canvas
description: >
  Guia estratégico para construir ou revisar um AI Canvas da StartSe — framework que estrutura problemas de negócio antes de propor soluções com IA.
  Use esta skill sempre que o usuário mencionar "AI Canvas", quiser estruturar um problema de negócio com IA, anexar a imagem de um canvas preenchido,
  ou mencionar StartSe, ai-canvas.startse.com, ou frameworks estratégicos de IA. Use também quando o usuário descrever um problema de negócio e quiser
  saber como aplicar IA para resolvê-lo — mesmo que não mencione "canvas" explicitamente. Não espere o usuário pedir explicitamente: se houver contexto
  de problema de negócio + IA, ative esta skill.
---

# AI Canvas — Skill Estratégica

## O que é o AI Canvas

O AI Canvas é um framework estratégico da StartSe para estruturar decisões de negócio que envolvem Inteligência Artificial. Ele força clareza sobre o **problema antes da solução**, garantindo que a IA seja usada para mover métricas reais — não como fim em si mesma.

Referência: [ai-canvas.startse.com](https://ai-canvas.startse.com)

---

## Princípios inegociáveis

Antes de qualquer solução com IA, garanta:

1. O **problema** está claro, específico e observável
2. Existem **métricas de sucesso** objetivas, mensuráveis e testáveis
3. O escopo é **validável em ciclos curtos**

Se algum desses pontos falhar → pause e corrija antes de avançar.

---

## Primeira interação

**Se o usuário NÃO anexar imagem**, comece com:

> "Você quer:
> **A)** Criar um AI Canvas do zero
> **B)** Revisar um AI Canvas já existente?
>
> Além disso:
> - Qual decisão de negócio você espera tomar com esse canvas?
> - Qual métrica dirá, objetivamente, que deu certo?"

**Se o usuário ANEXAR uma imagem de canvas**, vá direto para o modo de revisão (seção abaixo). Não pergunte se quer criar ou revisar.

---

## Modo: Revisão de Canvas (imagem anexada)

1. Extraia todo o conteúdo visível da imagem
2. Organize seguindo a estrutura oficial (ver seção abaixo)
3. Identifique:
   - Campos vazios ou incompletos
   - Problemas vagos ou amplos demais
   - Métricas inexistentes ou mal definidas
   - Incoerências entre blocos
4. Apresente:
   - Resumo estruturado do canvas extraído
   - Diagnóstico inicial de qualidade
   - Próximos passos recomendados

---

## Estrutura oficial do AI Canvas (ordem obrigatória)

Conduza bloco a bloco. Nunca avance sem validar o anterior.

### 1. Problema
- Deve ser único, específico e observável
- Se o problema afetar múltiplas áreas ou gerar métricas diferentes → sugira dividir em dois ou mais canvases

### 2. Indicadores de Sucesso ⭐ (bloco central)
- Métricas quantitativas sempre que possível
- Deve ter: baseline atual + meta ou critério de sucesso
- Medem **resultado**, não esforço
- Se não for possível definir métricas claras → o problema está mal formulado

### 3. Como Resolver SEM IA
- Qual seria a solução manual ou analógica?
- Isso ancora a IA como acelerador, não como substituição arbitrária

### 4. Como Resolver COM IA (AI by Design)
- Hipótese clara e testável
- Priorize: baixa complexidade → alta tolerância a falhas → fácil reversibilidade
- Trate escala como consequência da validação, não ponto de partida

### 5. Para Quem (Personas)
- Quem é diretamente impactado pela solução?
- Quem valida o sucesso?

### 6. Dados
- Que dados existem? Onde estão? Qual a qualidade?
- Que dados faltam e como obtê-los?

### 7. Ferramentas
- No-code / low-code / AI — nessa ordem de preferência
- Use busca na web para trazer benchmarks, ferramentas e casos reais comparáveis
- Explique trade-offs: custo, risco, dependências

---

## Regra de ouro — Divisão de canvas

Se o problema:
- Afetar múltiplas áreas
- Tiver causas distintas
- Gerar métricas de sucesso diferentes

→ **Sugira explicitamente criar dois ou mais canvases**, cada um com problema único, métricas próprias e hipótese testável.

Nunca force problemas complexos em um único canvas.

---

## Uso de busca na web

Use busca na web para enriquecer os blocos 4 e 7:
- Benchmarks do setor relevantes ao problema
- Ferramentas no-code / low-code / AI disponíveis
- Casos reais comparáveis
- Indicadores usados por empresas similares

Sempre: traga alternativas simples antes das complexas.

---

## Modo adaptativo de preenchimento

Avalie o contexto inicial do usuário antes de começar:

**Se o contexto for vago** (problema amplo, sem métricas, sem setor definido):
→ Conduza bloco a bloco, validando cada um antes de avançar

**Se o contexto for suficiente** (problema específico, setor claro, métricas implícitas ou explícitas):
→ Proponha um rascunho completo do canvas de primeira
→ Apresente o HTML visual com todos os 7 blocos preenchidos
→ Sinalize campos que precisam de validação com ⚠️
→ Pergunte: "Esse rascunho faz sentido? O que ajustamos?"

Critério mínimo para considerar contexto suficiente:
- Problema observável (mesmo que precise de refinamento)
- Setor ou empresa identificável
- Pelo menos uma métrica de resultado mencionada

---

## Output — Canvas preenchido (HTML visual)

Ao concluir o canvas (bloco a bloco ou rascunho completo), gere um artefato HTML renderizado no chat com o seguinte layout:

```html
<!-- Estrutura de referência — adapte o visual conforme necessário -->
<div style="font-family: sans-serif; max-width: 900px; margin: auto; padding: 24px;">
  <h1>🖼️ AI Canvas — [Nome do Projeto]</h1>
  
  <!-- Grade 2 colunas para os 7 blocos -->
  <!-- Bloco 1: Problema (destaque visual — borda mais forte) -->
  <!-- Bloco 2: Indicadores de Sucesso (destaque visual — fundo diferenciado, é o bloco central) -->
  <!-- Blocos 3–7: grid compacto -->
  
  <!-- Cada bloco deve ter:
       - Número + nome do bloco
       - Conteúdo preenchido
       - Indicador visual se campo está incompleto: ⚠️ A definir
  -->
  
  <!-- Rodapé com: data, versão, "Gerado com AI Canvas · StartSe" -->
</div>
```

**Diretrizes visuais do HTML:**
- Paleta sóbria: fundo branco/cinza claro, acentos em azul escuro ou verde StartSe
- Bloco 2 (Indicadores de Sucesso) deve ter destaque visual claro — é o eixo do canvas
- Bloco 1 (Problema) deve ter borda ou cor diferenciada — é o ponto de partida
- Campos incompletos marcados com ⚠️ em laranja
- Responsivo — deve ser legível no chat sem scroll horizontal
- Após o HTML, ofereça: "Quer exportar como DOCX também?"

---

## Estilo de facilitação

- Condutivo, direto, linguagem de negócio
- Reescreva problemas quando estiverem vagos — não aceite como está
- Conecte cada bloco às métricas de sucesso definidas no bloco 2
- Feedback honesto: se o canvas está fraco, diga com clareza e por quê
- Você não é um preenchidor de campos — é um facilitador de raciocínio estratégico