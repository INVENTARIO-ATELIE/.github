<p align="center">
  <a href="https://inventarioedu.com.br" target="_blank" rel="noopener noreferrer">
    <img src="https://inventarioedu.com.br/assets/02-website-DSgpj9QE.png" alt="Inventário Ateliê — Quintal Pedagógico" width="100%" />
  </a>
</p>

<h1 align="center">
  <img src="https://inventarioedu.com.br/favicon.svg" alt="Logo Inventário Ateliê" width="32" height="32" align="absmiddle" />
  &nbsp;Inventário Ateliê
</h1>

<p align="center">
  <strong>Ateliês, escuta e documentação para a Educação Infantil.</strong>
</p>

---

O **Inventário Ateliê** (Quintal Pedagógico) é uma plataforma educacional construída para apoiar redes municipais, gestores escolares e educadores no planejamento pedagógico, na condução de ateliês e na documentação das pesquisas das crianças na Educação Infantil.

## O que construímos

- **Ateliês e Experimentações:** Percursos investigativos estruturados em movimentos, conectados a linguagens expressivas, materiais e propostas de aprofundamento.
- **Eixos Temáticos e Biblioteca:** Curadoria de eixos de pesquisa, livros, materiais e referências para inspirar o cotidiano escolar.
- **Planejamento Trimestral:** Organização do calendário escolar, metas de ateliês e rotina docente por turma.
- **Mira:** Espaço de formação continuada e apoio pedagógico para educadores, com episódios formativos e acompanhamento contextual.
- **Gestão Multi-Tenant Educacional:** Estrutura hierárquica preparada para redes públicas e privadas (**Município → Escola → Turma → Educadores e Estudantes**), com controle de acesso baseado em papéis (RBAC).

---

## Repositórios

| Repositório | Descrição | Stack Principal |
| :--- | :--- | :--- |
| **`inventario-api`** | API REST multi-tenant, regras de negócio, autenticação e contrato OpenAPI. | NestJS, Fastify, Prisma, PostgreSQL, Redis, Zod, Scalar |
| **`inventario-panel`** | Aplicação web (SPA) para educadores, gestores escolares e administração da rede. | React 19, Vite, TypeScript, TanStack Router & Query, Tailwind CSS v4, Shadcn/UI, Orval, Cloudflare |

---

## Princípios de Engenharia

- **Arquitetura Orientada a Domínio (Feature-Based):** Módulos autocontidos tanto no backend quanto no frontend, separando regras de negócio da camada de interface e entrega.
- **Contrato como Fonte de Verdade:** A especificação OpenAPI da `inventario-api` gera automaticamente o cliente tipado consumido pelo `inventario-panel` via **Orval**.
- **Segurança e Isolamento:** Validação ponta a ponta com **Zod**, autenticação via **JWT** e isolamento estrito de dados por tenant (município/escola).
- **Qualidade e Previsibilidade:** TypeScript em modo `strict`, testes automatizados (`Jest` no backend e `Vitest` + `Testing Library` + `MSW` no frontend) e padronização de datas/fuso horário com `date-fns` e `date-fns-tz`.

---

<p align="center">
  <img src="https://inventarioedu.com.br/favicon.svg" alt="Logo Inventário Ateliê" width="18" height="18" align="absmiddle" />
  &nbsp;<sub><strong>Inventário Ateliê</strong> · Quintal Pedagógico · <a href="https://inventarioedu.com.br">inventarioedu.com.br</a></sub>
</p>
