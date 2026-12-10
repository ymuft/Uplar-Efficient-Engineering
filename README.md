<div align="center">

# Uplar Efficient Engineering

**Build less. Verify more. Scale with evidence.**

Engineering discipline for AI coding agents and human reviewers.

![Version](https://img.shields.io/badge/version-1.2.0-24292f?style=flat-square)
![Stack](https://img.shields.io/badge/stack-agnostic-24292f?style=flat-square)
![Method](https://img.shields.io/badge/method-evidence--driven-24292f?style=flat-square)

[Instalação](#instalação) · [Método](#método) · [Skill](SKILL.md) · [Changelog](CHANGELOG.md) · [English](README.en.md)

</div>

---

## Engenharia antes de automação

A Uplar Efficient Engineering é uma skill para planejar, implementar e revisar software com eficiência mensurável, arquitetura sustentável e controle de regressões. É uma ferramenta independente, aplicável a diferentes stacks e domínios.

| Pilar | O que exige |
| --- | --- |
| Performance | Eliminar trabalho evitável antes de aplicar cache; medir requests, SQL, payload e latência. |
| Arquitetura | Uma fonte de verdade por regra; abstrações justificadas. |
| Anti-loop | Causa-raiz, hipóteses verificáveis e limite de correções especulativas. |
| Integridade | Segurança, precisão, compatibilidade e regras de negócio preservadas. |
| Revisão | Evidência independente, diff real e testes que verificam o requisito. |

## Método

```mermaid
flowchart TD
  A[Contrato e baseline] --> B[Reprodução e hipótese verificável]
  B --> C[Diagnóstico e correção delimitada]
  C --> D{Reprodução resolvida e gates válidos?}
  D -->|Sim| E[Revisão e entrega verificada]
  D -->|Não| F{Limite ou estagnação?}
  F -->|Não| B
  F -->|Sim| G[Congelar correções e revisar evidências]
  G -->|Nova evidência e renovação se exigida| B
  G -->|Bloqueio permanece| H[Handoff e trabalho independente]
```

**Anti-loop v1.1:** duas correções consecutivas sem nova evidência causal interrompem edições especulativas; três correções malsucedidas no total exigem revisão diagnóstica e renovação explícita de um orçamento finito antes de prosseguir. Repetições determinísticas, alternância de patches e falsos sucessos possuem controles próprios. Trocar de agente não reinicia a contagem. Diagnósticos produtivos e amostragens planejadas não são tentativas de correção.

Veja o [protocolo completo](references/anti-loop.md) e os [cenários de avaliação](evals/anti-loop-cases.md). Os limites são decisões de projeto sujeitas a validação empírica.

## Instalação

Clone uma revisão conhecida e copie a skill para o diretório reconhecido pelo seu agente. Exemplo para projetos que utilizam `.agents/skills` (Bash, a partir da raiz do projeto consumidor):

```bash
git clone https://github.com/ymuft/Uplar-Efficient-Engineering.git /tmp/uplar-efficient-engineering
# Opcional: git -C /tmp/uplar-efficient-engineering checkout <commit-verificado>
mkdir -p .agents/skills/uplar-efficient-engineering
cp /tmp/uplar-efficient-engineering/SKILL.md .agents/skills/uplar-efficient-engineering/
cp -R /tmp/uplar-efficient-engineering/references /tmp/uplar-efficient-engineering/evals .agents/skills/uplar-efficient-engineering/
```

Para instalações existentes, revise o diff antes de substituir arquivos. Mantenha regras específicas do domínio separadas. Registre o commit instalado para reproduzir auditorias.

No `AGENTS.md` do projeto:

> Aplique a skill uplar-efficient-engineering a mudanças executáveis e revisões técnicas. Preserve os contratos do projeto, verifique o diff real e entregue evidências.

Exemplo de uso:

> Revise a implementação contra a baseline. Procure regressões, violações de contrato, complexidade desnecessária e custos que crescem com volume. Aplique o protocolo anti-loop e apresente achados verificáveis.

O reconhecimento automático depende do agente. A skill é orientação textual, não um linter, benchmark ou garantia automática de qualidade.

## Estrutura

| Arquivo | Função |
| --- | --- |
| [SKILL.md](SKILL.md) | Instruções essenciais do agente |
| [Engineering checks](references/engineering-checks.md) | Backend, dados, frontend, segurança e escala |
| [Request efficiency](references/request-efficiency.md) | Eliminação de requests, cache seguro e orçamento por interação |
| [Anti-loop protocol](references/anti-loop.md) | Diagnóstico, severidade e handoff |
| [Anti-loop evaluations](evals/anti-loop-cases.md) | Casos sintéticos e critérios de avaliação |
| [Review example](examples/review-example.md) | Caso sintético de revisão N+1 |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Evolução baseada em evidências |
| [AGENTS.md](AGENTS.md) | Regras para manutenção desta skill |
| [CHANGELOG.md](CHANGELOG.md) | Histórico de versões |

## Evolução contínua

Cada mudança deve partir de uma falha reproduzível ou necessidade concreta: evidência → regra preventiva → critério de verificação. Não acumule instruções redundantes nem transporte dados privados para este repositório.

**Autoria:** [ymuft](https://github.com/ymuft) · Uplar Efficient Engineering.

**Licença:** ainda não definida pelo titular. A visibilidade pública não equivale a uma licença de código aberto; o exemplo de instalação descreve o procedimento técnico, sujeito à autorização aplicável.
