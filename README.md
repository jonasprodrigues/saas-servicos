# saas-servicos# ⏱️ Na Hora Certa — SaaS de Gestão para Serviços

![Dashboard do sistema](./08-screenshots/index.png)


**Na Hora Certa** é um SaaS vertical multi-nicho desenvolvido para simplificar a rotina de pequenos e médios prestadores de serviços no Brasil, com foco inicial em **Oficinas Mecânicas** e **Salões de Beleza**.

A plataforma combina um núcleo único de gestão (clientes, catálogo, financeiro e assinaturas) com módulos operacionais específicos ativados conforme o segmento escolhido pela empresa no onboarding.

---

## 🔗 Protótipo em Testes

Acesse a versão de demonstração / protótipo em testes:

👉 **[https://nahoracerta.vercel.app/](https://nahoracerta.vercel.app/)**

---

## ✨ Principais Funcionalidades (MVP)

### Núcleo Comum (Core SaaS)
* **Multi-tenancy Lógico:** Isolamento total de dados por empresa (`tenant_id`).
* **Autenticação e Permissões (RBAC):** Perfis para `Dono/Administrador`, `Recepção` e `Profissional/Mecânico`.
* **Gestão de Clientes (CRM Básico):** Cadastro completo e histórico de atendimentos.
* **Catálogo:** Cadastro de serviços (preço, duração, comissão) e produtos/peças (custo, venda e estoque).
* **Financeiro e Caixa:** Registro de entradas/saídas, formas de pagamento (Pix, Dinheiro, Cartão), resumo diário/semanal/mensal e cálculo de comissões.
* **WhatsApp Rápido:** Botão de envio direto (`wa.me`) com mensagens pré-preenchidas para confirmação de horários e orçamentos.

### 🔧 Módulo Oficina Mecânica
* **Gestão de Veículos:** Cadastro vinculado ao cliente com busca rápida por placa.
* **Ordem de Serviço (OS):** Fluxo de status (`Orçamento` → `Aguardando Aprovação` → `Em Execução` → `Aguardando Peças` → `Pronto` → `Entregue`), adição de peças/mão de obra e geração de PDF.

### ✂️ Módulo Salão de Beleza
* **Agenda por Profissional:** Grade visual diária e semanal com prevenção de conflito de horários (*double booking*).
* **Controle de Pacotes:** Venda de pacotes de serviços com saldo de sessões (ex: 4 cortes/escovas).

---

## 🛠️ Stack e Arquitetura

| Camada | Tecnologia |
| :--- | :--- |
| **Full-stack** | [Next.js](https://nextjs.org/) (React + TypeScript) |
| **UI / Estilização** | [Tailwind CSS](https://tailwindcss.com/) + [Shadcn/ui](https://ui.shadcn.com/) |
| **Banco de Dados** | PostgreSQL via [Supabase](https://supabase.com/) (região `sa-east-1` — São Paulo) |
| **ORM** | Prisma ou Drizzle ORM |
| **Storage de Arquivos** | Cloudflare R2 (compatível com S3) |
| **Hospedagem** | [Vercel](https://vercel.com/) (região `gru1` — São Paulo) |
| **Pagamentos** | Asaas / Mercado Pago / Stripe (recorrência Pix, Boleto e Cartão) |

---

## 📂 Estrutura da Documentação

* `01-requisitos/` — Requisitos funcionais, não funcionais e regras de negócio.
* `02-planejamento/` — Escopo do MVP, cronograma de 6 semanas e definição de stack.
* `DOCUMENTACAO_COMPLETA.md` — Visão consolidada do projeto e tabela de prazos/entregas.

---

## 🗺️ Roadmap Rápido

- [x] Definição de escopo, requisitos e regras de negócio
- [x] Protótipo inicial publicado em testes na Vercel
- [ ] Fundação multi-tenant e autenticação (Semana 1)
- [ ] Módulo de CRM e Catálogo (Semana 2)
- [ ] Módulos operacionais: OS e Agenda (Semana 3)
- [ ] Financeiro, comissões e PDF (Semana 4)
- [ ] Checkout recorrente e deploy final (Semana 5)
- [ ] Validação com primeiros clientes pilotos (Semana 6)

---

## 🔒 Segurança e Boas Práticas

* Nunca versione arquivos `.env`, chaves de API, tokens de WhatsApp ou dados reais de clientes.
* Caso o repositório seja público, utilize apenas dados fictícios para testes e demonstrações.