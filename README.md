# 💅 Agendador Andreia - PWA SaaS Manager

**Status:** Produção | **Role:** Full Stack Developer

## 📌 Visão Geral

Sistema de gestão B2B/SaaS completo para profissionais autônomos. Construído sob a filosofia *Mobile-First*, o sistema opera como um PWA (Progressive Web App) instalável, oferecendo controle absoluto de agenda, fluxo de caixa e gestão de inadimplência em tempo real.

## 🛠️ Stack Tecnológica

* **Frontend:** Next.js 15 (App Router), Tailwind CSS.
* **Banco de Dados/ORM:** PostgreSQL, Prisma ORM e Supabase.
* **Autenticação:** NextAuth v5 (Auth.js) com controle de acesso baseado em Roles (RBAC).
* **Notificações:** Firebase Cloud Messaging (FCM).

## 📊 Features Complexas Implementadas

- **Carteira Digital Integrada:** Registro de pagamentos parciais, créditos futuros e recebimentos manuais avulsos.
- **Gestão de Conflitos (Timezone):** Bloqueio inteligente de horários considerando o offset rigoroso de fuso horário brasileiro (UTC-3), impedindo *double-booking*.
- **Audit Logs Financeiros:** Histórico transacional detalhado e irreversível no banco de dados.

> ⚠️ **Nota de Segurança & Propriedade Intelectual:**

> O código-fonte deste SaaS está alocado em um repositório **privado**. Como o sistema lida com o banco de dados PostgreSQL real de clientes, regras pesadas de negócio e autenticação, esta é a postura padrão de *Security by Design*. A infraestrutura (Prisma/Supabase) pode ser demonstrada ao vivo mediante solicitação.
