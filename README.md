# B.Right Brazil — Plataforma Digital para Consultoria ESG

![React](https://img.shields.io/badge/React_18-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite_5-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_3-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=for-the-badge&logo=framer&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase_Edge_Functions-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

> **Projeto em produção:** [brightbrazil.co](https://brightbrazil.co)  
> **Desenvolvido na:** Mocelin Create  
> **Atuação:** Desenvolvedor Full Stack & Infraestrutura

![Capa B.Right Brazil](./assets/cover.jpg)

---

## Sobre o Projeto

A **B.Right Brazil** é uma consultoria estratégica especializada em sustentabilidade e ESG, com mais de 15 anos de experiência e relatórios aderentes aos principais frameworks globais (IFRS S1/S2, GRI e SASB). O projeto consistiu no desenvolvimento de uma plataforma digital bilíngue (**PT / EN**), reunindo apresentação institucional, soluções sob medida, conteúdo editorial (blog nos dois idiomas) e canais integrados de captação de contatos.

---

## Minha Atuação & Decisões Técnicas

- **Arquitetura Bilíngue (PT / EN):** Estruturação de árvores de rotas e componentes dedicados por idioma com **React Router 6** (`/` e `/blog/:slug` para Português; `/global` e `/global/blog/:slug` para Inglês), com conteúdo editorial estático e tipado em TypeScript, sem dependência de biblioteca externa de i18n.
- **Backend Serverless Leve:** Formulários de contato e newsletter integrados a **Supabase Edge Functions (Deno)** para validação, proteção *honeypot* antispam e registro automatizado direto no **Google Sheets** — dispensando a manutenção de um banco de dados dedicado para leads.
- **UI, Design System & Animações:** Construído em **React 18**, **TypeScript** e **Vite 5 (SWC)**, com **Tailwind CSS 3** (tokens de design semânticos), componentes **shadcn/ui (Radix UI)**, ícones **Lucide** e animações de seção com **Framer Motion**.
- **SEO, Cache & Segurança na Edge:** Publicação na **Vercel** com *rewrites* explícitos por rota, página 404 estática, cache de CDN com `stale-while-revalidate` e assets com hash imutáveis, headers HTTP de segurança, otimização e *lazy loading* de imagens, além de meta tags, `canonical`, Open Graph, Twitter Cards e dados estruturados **JSON-LD** (`Organization`).

---

## Galeria

### Quem Somos & Indicadores
![Quem Somos B.Right Brazil](./assets/quem-somos.jpg)

### Valor Estratégico do ESG
![Valor ESG B.Right Brazil](./assets/valor-esg.jpg)

### Soluções ESG sob Medida
![Soluções B.Right Brazil](./assets/solucoes.jpg)

---

## Propriedade Intelectual

Este repositório tem caráter exclusivamente documental e de portfólio (*Showcase / Case Study*). O código-fonte, identidade visual e ativos da **B.Right Brazil** são privados e de propriedade intelectual da **Mocelin Create / B.Right Brazil**.
