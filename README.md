<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1A2B4C,100:E85D44&height=190&section=header&text=Arthur%20Oliveira&fontSize=58&fontColor=FFFFFF&fontAlignY=36&desc=Back-end%20%C2%B7%20IA%20aplicada&descSize=22&descAlignY=58&animation=fadeIn" width="100%" alt="Arthur Oliveira · Back-end · IA aplicada" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=20&duration=3000&pause=900&color=E85D44&center=true&vCenter=true&width=560&lines=Back-end+e+IA+aplicada;Next.js+%C2%B7+TypeScript+%C2%B7+PostgreSQL+%C2%B7+Java;Criando+o+Lup+IA" alt="Back-end e IA aplicada" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Back--end-1A2B4C?style=for-the-badge" alt="Back-end" />
  <img src="https://img.shields.io/badge/IA%20aplicada-E85D44?style=for-the-badge" alt="IA aplicada" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Ci%C3%AAncia%20da%20Computa%C3%A7%C3%A3o-Dom%20Helder-1A2B4C?style=for-the-badge" alt="Ciência da Computação · Dom Helder" />
  <img src="https://img.shields.io/badge/Belo%20Horizonte-MG-E85D44?style=for-the-badge" alt="Belo Horizonte, MG" />
</p>

Construo produtos web de ponta a ponta: banco de dados, integrações com APIs externas, pagamentos e IA generativa. Busco **estágio, vaga júnior/trainee ou freelance** em Back-end ou Dados/IA.

🇺🇸 [English version below](#english)

---

## <img src="assets/lupia-simbolo.svg" height="28" alt="Logo do Lup IA" /> Projeto em destaque: Lup IA (código privado)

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

<div align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" height="50" alt="TypeScript" title="TypeScript" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" height="50" alt="JavaScript" title="JavaScript" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg" height="50" alt="Node.js" title="Node.js" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/java/java-original.svg" height="50" alt="Java" title="Java" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" height="50" alt="PostgreSQL" title="PostgreSQL" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/supabase/supabase-original.svg" height="50" alt="Supabase" title="Supabase" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg" height="50" alt="React" title="React" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nextjs/nextjs-original.svg" height="50" alt="Next.js" title="Next.js" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/tailwindcss/tailwindcss-original.svg" height="50" alt="Tailwind CSS" title="Tailwind CSS" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg" height="50" alt="HTML5" title="HTML5" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-original.svg" height="50" alt="CSS3" title="CSS3" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" height="50" alt="Git" title="Git" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vercel/vercel-original.svg" height="50" alt="Vercel" title="Vercel" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vitest/vitest-original.svg" height="50" alt="Vitest" title="Vitest" />
</div>

**IA:** API do Claude · validação de saída com Zod · desenvolvimento assistido por IA · **Também:** SQL · Stripe

## 📂 Outros projetos

| Projeto | O que é | Stack |
|---|---|---|
| [Trocaí](https://github.com/arthuroliveira-ctrl/trocai) | Marketplace para estudantes da faculdade (trabalho de Front-end da faculdade) | HTML · CSS · JS |
| [Líder Embalagens](https://github.com/arthuroliveira-ctrl/lider-embalagens-) | Site de copos e embalagens personalizadas para uma empresa de BH (projeto real para cliente) | HTML · CSS · JS |
| [Gerador de Currículo](https://github.com/arthuroliveira-ctrl/projeto-curriculo) | Gera currículo e perfil do LinkedIn a partir de um formulário | HTML · CSS · JS |

## 📫 Contato

<div align="center">
  <a href="https://www.linkedin.com/in/arthur-oliveira-b66893266/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://www.instagram.com/arthur_.olive/">
    <img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" />
  </a>
</div>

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
