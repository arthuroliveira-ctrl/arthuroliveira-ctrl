# Arthur Oliveira

**Back-end e IA aplicada** · Estudante de Ciência da Computação no Centro Universitário Dom Helder Câmara · Belo Horizonte, MG

Construo produtos web de ponta a ponta: banco de dados, integrações com APIs externas, pagamentos e IA generativa. Busco **estágio, vaga júnior/trainee ou freelance** em Back-end ou Dados/IA.

🇺🇸 [English version below](#english)

---

## 🔎 Projeto em destaque: Lup IA (código privado)

**SaaS que escreve, publica e acompanha anúncios do Mercado Livre com IA**, feito para o microempreendedor que está começando a vender online.

**O problema:** as ferramentas do mercado só analisam anúncios que já existem. Quem está começando não sabe escrever o primeiro.

**O que o sistema faz**
- Gera o anúncio completo com IA (API do Claude) a partir do que o vendedor conta sobre o produto, com saída validada por schema (Zod).
- Passa o texto por filtros antes de publicar: uso indevido de marca, produto proibido e avisos de registro (Anvisa, Anatel, Inmetro).
- Dá uma nota de saúde de 0 a 100 para cada anúncio e mostra as 3 ações que mais sobem a nota.
- Publica no Mercado Livre só com aprovação explícita do vendedor.
- Cobra por assinatura (Stripe), com limite mensal de uso de IA.

**Decisões técnicas que eu destacaria numa entrevista**
- **Integração OAuth com o Mercado Livre**, com token cifrado antes de gravar e renovação automática coberta por testes.
- **Reserva atômica de uso em SQL**: uma função no Postgres trava o vendedor, conta o uso do ciclo e grava a reserva numa transação só, então dois cliques simultâneos não passam do limite.
- **Webhook da Stripe idempotente**: assinatura verificada no corpo cru, evento repetido descartado e estado relido da Stripe, nunca do corpo do evento.
- **Segurança por padrão**: Row Level Security em toda tabela com dado de cliente, grants explícitos por migração e travas que impedem publicar em conta real antes do lançamento.
- **Dinheiro sempre em centavos inteiros**, nunca float.

**Stack:** Next.js (App Router) · TypeScript · PostgreSQL (Supabase) · API do Claude · Stripe · Vercel · Vitest

**Em números:** mais de 350 testes automatizados · 17 migrações de banco versionadas

> O código é privado porque o produto está em fase de lançamento. Posso mostrar o código e a arquitetura em uma conversa.

---

## 🧰 Tecnologias

**Back-end e dados:** TypeScript · Node.js · Java · SQL · PostgreSQL · Supabase
**IA:** API do Claude · validação de saída com Zod · desenvolvimento assistido por IA
**Front-end:** React · Next.js · Tailwind CSS · HTML/CSS/JavaScript
**Ferramentas:** Git · Vercel · Stripe · Vitest

## 📂 Outros projetos

| Projeto | O que é | Stack |
|---|---|---|
| [Trocaí](https://github.com/arthuroliveira-ctrl/trocai) | Marketplace para estudantes da faculdade (trabalho de Front-end da faculdade) | HTML · CSS · JS |
| [Gerador de Currículo](https://github.com/arthuroliveira-ctrl/projeto-curriculo) | Gera currículo e perfil do LinkedIn a partir de um formulário | HTML · CSS · JS |

## 📫 Contato

[LinkedIn](https://www.linkedin.com/in/arthur-oliveira-b66893266/)

---

<a id="english"></a>
## 🇺🇸 English

**Back-end and applied AI** · Computer Science student at Centro Universitário Dom Helder Câmara · Belo Horizonte, Brazil

I build web products end to end: databases, third-party API integrations, payments and generative AI. Open to **internships, junior/trainee roles and freelance work** in Back-end or Data/AI.

### Featured project: Lup IA (private code)

**A SaaS that writes, publishes and tracks Mercado Livre listings with AI**, built for small sellers who are just starting to sell online.

- AI-generated listings (Claude API) with schema-validated output (Zod), plus compliance filters before publishing.
- 0–100 listing health score with the top 3 actions to improve it.
- OAuth integration with Mercado Livre, encrypted tokens, automatic refresh.
- Atomic usage reservation in a Postgres function, so concurrent requests can't exceed plan limits.
- Idempotent Stripe webhooks; Row Level Security on every customer table.

**Stack:** Next.js · TypeScript · PostgreSQL (Supabase) · Claude API · Stripe · Vercel · Vitest
**By the numbers:** 350+ automated tests · 17 versioned database migrations

> The code is private while the product launches. Happy to walk through the code and architecture in an interview.
