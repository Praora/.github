<div align="center">

<img src="https://raw.githubusercontent.com/Praora/.github/main/assets/praora-symbol.svg" alt="Praora" width="96" />

# Praora

### Videochamada por minuto, com quem entende do assunto.

Marketplace de consultas e encontros por vídeo: você paga só o tempo conectado, por Pix, com segurança de ponta a ponta.

[Site](https://praora.com.br) · [Visão do produto](https://github.com/Praora/.github/blob/main/docs/VISAO.md) · [Engenharia](https://github.com/Praora/.github/blob/main/docs/ENGINEERING-STANDARDS.md) · [Segurança](https://github.com/Praora/.github/blob/main/SECURITY.md) · [Contato](mailto:contato@praora.com.br)

</div>

---

## O que construímos

| Produto | Para quem | Status |
|---|---|---|
| **Praora** | Especialistas e clientes em videochamada por minuto | Em produção |
| **After Hours by Praora** | Nova linha de videochamadas ao vivo, com acesso verificado | Em breve |

## Nossos princípios

- **Pague só o que usar.** Cobrança por tempo conectado, com teto definido por você.
- **Dinheiro só com o titular.** Pix entra e sai apenas de contas no nome da própria pessoa.
- **Privacidade por padrão.** Dados de identidade isolados, nada de gravação, notificações neutras.
- **Segurança com gente no comando.** Agentes de IA fazem a rotina; decisões de segurança e dinheiro passam por humanos.
- **Produção verificada o tempo todo.** Robôs percorrem os fluxos críticos a cada 5 minutos.

## Documentação

| Documento | O que cobre |
|---|---|
| [Visão do produto](https://github.com/Praora/.github/blob/main/docs/VISAO.md) | O que é a Praora, como funciona e o modelo de negócio |
| [Padrões de engenharia](https://github.com/Praora/.github/blob/main/docs/ENGINEERING-STANDARDS.md) | Idioma, branches, commits, DoR/DoD e review |
| [Segurança](https://github.com/Praora/.github/blob/main/SECURITY.md) | Como reportar vulnerabilidades |
| [Contribuindo](https://github.com/Praora/.github/blob/main/CONTRIBUTING.md) | Fluxo de contribuição |
| [Código de conduta](https://github.com/Praora/.github/blob/main/CODE_OF_CONDUCT.md) | Convivência no time |

## Engenharia

<sub>Technical content is written in English. / Conteúdo técnico em inglês.</sub>

| Area | Stack |
|---|---|
| Backend | Go (modular monolith), PostgreSQL, NATS JetStream, Valkey |
| Clients | React Native (Expo) · React + Vite |
| Video | WebRTC (LiveKit SFU) |
| Edge | Cloudflare (WAF, DDoS, Zero Trust) + Kong Gateway |
| Platform | Vultr · Dokploy · GitHub Actions on dedicated runners |
| Observability | OpenTelemetry · Prometheus · Grafana · Loki · Tempo |
| Quality | Unit · integration (testcontainers) · contract · E2E (Playwright, Maestro) · load (k6) · production synthetics |
| AI | Autonomous agents (Hermes) behind a policy gateway with human approvals |

**How we work:** [Engineering standards](https://github.com/Praora/.github/blob/main/docs/ENGINEERING-STANDARDS.md) ·
[Contributing](https://github.com/Praora/.github/blob/main/CONTRIBUTING.md) ·
[Security policy](https://github.com/Praora/.github/blob/main/SECURITY.md) ·
[Code of conduct](https://github.com/Praora/.github/blob/main/CODE_OF_CONDUCT.md)

---

<div align="center"><sub>Praora · operação de software por SIGA Conceito e Serviços Ltda · Brasil</sub></div>
