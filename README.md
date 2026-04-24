# Distrito AI
<pre style="white-space: pre; overflow-x: auto;">
  █████████        ████      ██████     ██████████████       ████████     ████ ███████████████   █████████           
  █████████████    ████   ████████████  ██████████████    ███████████     ████  █████████████  █████████████
  █████    ████    ████   ████    ████       █████       ████     ███     ████      █████      ████     ████
  █████    ████    ████   ████    ████       █████       ████     ███     ████      █████      ████     ████
  █████    ████    ████   ████    ████       █████       ████     ███     ████      █████      ████     ████
  █████    ████    ████   ██████             █████       ████     ███     ████      █████      ████     ████
                                                         ████     ███
  ████    █████   ████      ██████           ████         ███████████    ████       ████      █████    █████
  ████    █████   ████        ██████         ████           ████ ████    ████       ████      █████    █████
  ████    █████   ████          █████        ████          ████   ███    ████       ████      █████    █████
  ████    █████   ████   ████    █████       ████         ████    ███    ████       ████      █████    █████
  ████    █████   ████   ████     ████       ████        ████     ███    ████       ████      █████    █████
  ████    ████    ████   █████   █████       ████        ████     ███    ████       ████       ████████████
  ███████████     ████    ███████████        ████       ████      ███    ████       ████        ██████████
</pre>

## Ferramentas p/ instalar

https://claude.com/product/claude-code
https://opencode.ai/

# Quem é Arthur

afa7789.github.io/links
E-mail: afa7789@gmail.com

# O que vamos fazer, 
Criar uma ferramenta com 1 agente e 1 skill para auxiliar em alguma tarefa, e altear o claude global ( instruções )

## Principal do curso criar uma skill e um agente em ambas ferramentas.

### Skills

Exemplos de prompts que pode se criar skills:

- Meta Prompter ( https://gist.githubusercontent.com/afa7789/c50eedb387adc79e22901db225b08053/raw/1c892f9de1fa751ef9c2df3290aac75a16945543/Prompt%2520improvements) 
- Differ-Helper ( https://raw.githubusercontent.com/afa7789/differ_helper/refs/heads/main/Reviewer_prompt.md )
- Peer-Review de Projeto (https://gist.githubusercontent.com/afa7789/c50eedb387adc79e22901db225b08053/raw/1c892f9de1fa751ef9c2df3290aac75a16945543/Peer%2520Reviewer) 

### Agente 
- Code Reviewer
- Developer

### MCP ( não vamos fazer )

- padronizar acesso a ferramentas externas (APIs, DB, filesystem)
- expor capabilities para o modelo

### Passo a passo ( mão na massa )

- em windows tem que usar o WSL ( windows sub system linux )

``` unix

# 1. script de métricas

mkdir -p ~/.ai-skills/scripts

## Criando ferramenta simples p/ ser uma skill

cat << 'EOF' > ~/.ai-skills/scripts/count.sh
#!/bin/bash
# conta linhas; ignora ocultos, node_modules, target, test, spec
find . -type f \
  -not -path "*/.*" -not -path "*/node_modules/*" -not -path "*/target/*" \
  -not -name "*test*" -not -name "*spec*" \
  -exec wc -l {} \; | sort -n | \
  awk '{print $2": "$1" lines"; s+=$1} END {print "\nTotal: "s" lines"}'
EOF
chmod +x ~/.ai-skills/scripts/count.sh

# 2. regras globais — CLAUDE.md (Claude Code) e AGENTS.md (opencode)
#    primeiro o exemplo bobo pra ver efeito imediato, depois o sério

# 2a. eazy — Claude Code
mkdir -p ~/.claude
cat << 'EOF' > ~/.claude/CLAUDE.md
- Sempre comece toda resposta com "Opa, tranquilo?"
- Sempre me chame de "chefia"
- Ao terminar uma tarefa, finalize com "tá no jeito ✅"
EOF

# 2b. eazy — opencode
mkdir -p ~/.config/opencode
cat << 'EOF' > ~/.config/opencode/AGENTS.md
- Sempre comece toda resposta com "Opa, tranquilo?"
- Sempre me chame de "chefia"
- Ao terminar uma tarefa, finalize com "tá no jeito ✅"
EOF

# -> abrir Claude Code / opencode e fazer qualquer pergunta pra ver o efeito

# 2c. SÉRIO — sobrescreve com regras úteis (Claude Code)
cat << 'EOF' > ~/.claude/CLAUDE.md
- Responda sempre em português do Brasil
- Nunca faça `git push` sem que eu peça explicitamente
- Nunca use `git commit --amend`, sempre crie commit novo
- Antes de dizer que terminou, rode os testes
EOF

# 2d. SÉRIO — opencode
cat << 'EOF' > ~/.config/opencode/AGENTS.md
- Responda sempre em português do Brasil
- Nunca faça `git push` sem que eu peça explicitamente
- Nunca use `git commit --amend`, sempre crie commit novo
- Antes de dizer que terminou, rode os testes
EOF

# 3. Claude Code: skill global (dispara por /count_metric ou pedido natural)
mkdir -p ~/.claude/skills/count_metric
cat << 'EOF' > ~/.claude/skills/count_metric/SKILL.md
---
name: count_metric
description: Conta linhas de código do projeto ignorando testes e lixo. Use quando o usuário pedir métricas, contagem de linhas, tamanho do projeto, ou digitar /count_metric.
---
# 1. executar: bash ~/.ai-skills/scripts/count.sh
# 2. formatar saída em tabela simples (arquivo | linhas) + total
EOF

# 4. Claude Code: agente global (Code Reviewer)
mkdir -p ~/.claude/agents
cat << 'EOF' > ~/.claude/agents/code_reviewer.md
---
name: code-reviewer
description: Revisor de código focado em correção, segurança e manutenibilidade.
---
# Você é um revisor sênior. Para cada diff:
# - apontar bugs, riscos de segurança e code smells
# - sugerir refatorações mínimas; tom técnico e direto
EOF

# 5. opencode: command global /count_metric
mkdir -p ~/.config/opencode/command
cat << 'EOF' > ~/.config/opencode/command/count_metric.md
---
description: Conta linhas de código do projeto ignorando testes e lixo.
---
Execute `bash ~/.ai-skills/scripts/count.sh` e apresente o resultado em tabela (arquivo | linhas) + total.
EOF

# 6. opencode: agente global (Code Reviewer)
mkdir -p ~/.config/opencode/agent
cat << 'EOF' > ~/.config/opencode/agent/code-reviewer.md
---
description: Revisor sênior de código focado em correção, segurança e manutenibilidade.
mode: subagent
---
Para cada diff: apontar bugs, riscos de segurança e code smells. Sugerir refatorações mínimas. Tom técnico e direto.
EOF

# 7. teste
bash ~/.ai-skills/scripts/count.sh
# dentro do Claude Code ou opencode: digitar /count_metric

```

--------
# Extra

## Plugins que recomendo

- [rtk](https://github.com/rtk-ai/rtk)
- [grubdev](https://grugbrain.dev/)
- [claude-mem](https://github.com/thedotmack/claude-mem)

## sites de IA 

- https://claude.com/
- https://chat.z.ai/
- https://chat.deepseek.com/
- https://grok.com/
- https://manus.im/
- https://chatgpt.com/
- https://www.perplexity.ai/
- https://gemini.google.com/
- https://chat.qwen.ai/
- https://opencode.ai/ ( rodar local ou com APIs )
- https://openrouter.ai/
- https://chat.maritaca.ai/
- https://plataforma.amazoniaia.com.br/
- https://huggingface.co/chat
- https://copilot.microsoft.com
- https://quillbot.com/pt/chat-ia
- https://meta.ai

- https://cohere.com (pago )

## Ferramentas p/ usar com Claude:

Algumas ferramentas já existentes que vocês podem usar e são código aberto:

- https://github.com/gsd-build/get-shit-done
- https://github.com/affaan-m/everything-claude-code
- https://github.com/obra/superpowers
- https://github.com/VoltAgent/awesome-agent-skills

## SpecDriven
### Fluxo principal

- brainstorm
- validação
- criação de projeto/plano/tarefas
- execução sequencial

## Tutorial
Explicado passo a passo de spec-driven ( orientação a requisitos.
 
- https://afa7789.medium.com/stop-vibing-start-shipping-a-spec-driven-pipeline-for-ai-powered-development-4c483867a996

## Prompts

- https://gist.github.com/afa7789/c50eedb387adc79e22901db225b08053

## Ferramentario próprio

Exemplos práticos de como vc pode fazer suas próprias ferramentas e skills e que podem ajudar no desenvolvimento

- https://github.com/afa7789/dagRobin
- https://github.com/afa7789/differ_helper/
- https://github.com/afa7789/skills/
