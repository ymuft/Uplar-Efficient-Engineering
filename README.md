<div align="center">

# Uplar Efficient Engineering

**Build less. Verify more. Scale with evidence.**

Engineering discipline for AI coding agents and human reviewers.

![Version](https://img.shields.io/badge/version-1.0.0-24292f?style=flat-square)
![Stack](https://img.shields.io/badge/stack-agnostic-24292f?style=flat-square)
![Method](https://img.shields.io/badge/method-evidence--driven-24292f?style=flat-square)

[Instalação](#instalação) · [Método](#método) · [Skill](SKILL.md) · [Changelog](CHANGELOG.md) · [English](README.en.md)

</div>

---

## Engenharia antes de automação

A Uplar Efficient Engineering é uma skill para planejar, implementar e revisar software com eficiência mensurável, arquitetura sustentável e controle de regressões. Nasceu de problemas reais de engenharia na Uplar e foi generalizada para diferentes stacks.

| Pilar | O que exige |
| --- | --- |
| Performance | Medir consultas, requests, payload e trabalho por item. |
| Arquitetura | Uma fonte de verdade por regra; abstrações justificadas. |
| Anti-loop | Causa-raiz, hipóteses verificáveis e limite de correções especulativas. |
| Integridade | Segurança, precisão, compatibilidade e regras de negócio preservadas. |
| Revisão | Evidência independente, diff real e testes que verificam o requisito. |

## Método

```mermaid
flowchart TD
  A[Baseline e requisito] --> B[Reprodução ou critério de aceite]
  B --> C[Hipótese e mudança delimitada]
  C --> D[Testes e revisão do diff]
  D --> E{Evidência suficiente?}
  E -->|Sim| F[Entrega verificada]
  E -->|Não| G{Duas tentativas sem nova evidência?}
  G -->|Não| B
  G -->|Sim| H[Interromper edições e diagnosticar]
  H -->|Nova evidência material| B
```

Duas tentativas consecutivas sem evidência causal nova interrompem edições especulativas, não o trabalho independente. Trocar de agente não reinicia a contagem.

## Instalação

Clone uma revisão conhecida e copie a skill para o diretório reconhecido pelo seu agente. Exemplo para projetos que utilizam `.agents/skills` (Bash, a partir da raiz do projeto consumidor):

```bash
git clone https://github.com/ymuft/Uplar-Efficient-Engineering.git /tmp/uplar-efficient-engineering
# Opcional: git -C /tmp/uplar-efficient-engineering checkout <commit-verificado>
mkdir -p .agents/skills/uplar-efficient-engineering
cp /tmp/uplar-efficient-engineering/SKILL.md .agents/skills/uplar-efficient-engineering/
cp -R /tmp/uplar-efficient-engineering/references .agents/skills/uplar-efficient-engineering/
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
| [Anti-loop protocol](references/anti-loop.md) | Diagnóstico, severidade e handoff |
| [Review example](examples/review-example.md) | Caso sintético de revisão N+1 |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Evolução baseada em evidências |
| [AGENTS.md](AGENTS.md) | Regras para manutenção desta skill |
| [CHANGELOG.md](CHANGELOG.md) | Histórico de versões |

## Evolução contínua

Cada mudança deve partir de uma falha reproduzível ou necessidade concreta: evidência → regra preventiva → critério de verificação. Não acumule instruções redundantes nem transporte dados privados para este repositório.

**Autoria:** [ymuft](https://github.com/ymuft) · Uplar Efficient Engineering.

**Licença:** ainda não definida pelo titular. A visibilidade pública não equivale a uma licença de código aberto; o exemplo de instalação descreve o procedimento técnico, sujeito à autorização aplicável.
