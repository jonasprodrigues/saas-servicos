# Cronograma de Desenvolvimento (MVP em 6 Semanas)

Planejamento enxuto considerando desenvolvimento com apoio de IA utilizando a stack **Next.js + Tailwind/Shadcn + Supabase**.

---

## Semana 1 — Fundação e Arquitetura
- Configuração do repositório Next.js (TypeScript) e Tailwind CSS + Shadcn/ui.
- Criação do projeto no **Supabase** na região **São Paulo (`sa-east-1`)**.
- Configuração do ORM (**Prisma** ou **Drizzle**) com schema multi-tenant (`tenant_id`).
- Implementação de autenticação e onboarding (criação da empresa e escolha do nicho).

## Semana 2 — Núcleo Comum (CRM e Catálogo)
- Telas de cadastro e listagem de **Clientes**.
- Telas de cadastro de **Serviços** e **Produtos/Peças**.
- Gestão de **Profissionais/Mecânicos** e permissões básicas de usuário.

## Semana 3 — Módulo Operacional Principal
- **Se foco Oficina:** Cadastro de veículos (placa/modelo) e fluxo completo de **Ordem de Serviço (OS)** com status.
- **Se foco Salão:** Grade de **Agenda por profissional** com validação de conflito de horário.
- Botão de **WhatsApp manual (`wa.me`)** com mensagens prontas de orçamento/confirmação.

## Semana 4 — Financeiro e PDF
- Tela de **Caixa** (entradas automáticas ao finalizar OS/atendimento e despesas manuais).
- Dashboard simples com faturamento do dia, da semana e do mês.
- Geração de resumo/recibo de OS em PDF para envio ao cliente.

## Semana 5 — Billing, Testes e Ajustes de Latência
- Integração com gateway de pagamento (**Asaas**, **Mercado Pago** ou **Stripe**) para planos de R$ 29,90 e R$ 69,90+.
- Travas de limite de usuários conforme o plano contratado.
- Medição de TTFB e criação de índices compostos no PostgreSQL para garantir rapidez.
- Deploy em produção na **Vercel** (região `gru1`).

## Semana 6 — Validação e Primeiros Clientes
- Testes reais em celular (uso de balcão) e desktop.
- Abordagem presencial ou via WhatsApp em estabelecimentos da região para os primeiros **5 a 10 clientes pilotos**.
- Correções rápidas de usabilidade baseadas no feedback real.