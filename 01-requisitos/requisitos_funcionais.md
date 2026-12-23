# Requisitos Funcionais (RF)

Este documento define as funcionalidades do SaaS multi-nicho para **Oficinas Mecânicas** e **Salões de Beleza**, estruturado em um núcleo (core) único com módulos específicos por segmento.

---

## 1. Núcleo Comum (Core SaaS)

### RF01 - Autenticação e Gestão de Acesso
- **RF01.1:** O sistema deve permitir o cadastro de uma nova empresa (tenant) com seleção do segmento (Oficina Mecânica ou Salão de Beleza).
- **RF01.2:** O sistema deve permitir login por e-mail e senha, além de recuperação de senha.
- **RF01.3:** O sistema deve suportar níveis de permissão (RBAC): `Administrador/Dono`, `Atendente/Recepção` e `Profissional/Mecânico`.

### RF02 - Gestão de Clientes (CRM Básico)
- **RF02.1:** Permitir cadastrar, editar, pesquisar e inativar clientes (nome, telefone/WhatsApp, e-mail, CPF/CNPJ opcional e observações).
- **RF02.2:** Exibir histórico completo de atendimentos, serviços realizados e valores gastos por cliente.

### RF03 - Catálogo de Serviços e Produtos
- **RF03.1:** Permitir cadastrar serviços com nome, descrição, preço padrão, duração estimada e percentual de comissão.
- **RF03.2:** Permitir cadastrar produtos/peças (nome, código/SKU, preço de custo, preço de venda e quantidade em estoque).

### RF04 - Financeiro e Caixa
- **RF04.1:** Registrar entradas (pagamentos de serviços/OS) e saídas (despesas fixas e variáveis).
- **RF04.2:** Permitir informar a forma de pagamento (Pix, Dinheiro, Cartão de Crédito, Cartão de Débito).
- **RF04.3:** Gerar relatório simples de faturamento diário, semanal e mensal.
- **RF04.4:** Calcular automaticamente a comissão devida a cada profissional/mecânico no período.

### RF05 - Comunicação via WhatsApp
- **RF05.1 (Plano Essencial - Custo Zero):** Gerar link direto (`wa.me`) com mensagem pré-preenchida para envio manual de confirmação de agendamento, orçamento ou aviso de serviço concluído.
- **RF05.2 (Add-on Automático):** Permitir conexão com API de WhatsApp (Evolution API ou API Oficial da Meta) para envio automático de lembretes e status de Ordem de Serviço.

### RF06 - Gestão de Assinatura (Billing do SaaS)
- **RF06.1:** Permitir que o cliente visualize seu plano atual, limite de usuários e faturas.
- **RF06.2:** Integrar checkout recorrente (Pix, Boleto e Cartão) via gateway de pagamento (Asaas, Mercado Pago ou Stripe).

---

## 2. Módulo Salão de Beleza

### RF07 - Agenda por Profissional
- **RF07.1:** Exibir grade de horários diária e semanal segmentada por profissional.
- **RF07.2:** Permitir criar, reagendar, confirmar, cancelar e marcar falta (*no-show*) em agendamentos.
- **RF07.3:** Impedir conflito de horário (double booking) para o mesmo profissional.

### RF08 - Pacotes e Recorrência
- **RF08.1:** Permitir venda de pacotes de serviços (ex: 4 escovas ou 4 cortes no mês) com controle de saldo de sessões restantes.

---

## 3. Módulo Oficina Mecânica

### RF09 - Gestão de Veículos
- **RF09.1:** Permitir vincular um ou mais veículos ao cadastro de um cliente (placa, marca, modelo, ano, cor e quilometragem).
- **RF09.2:** Permitir busca rápida de histórico pela placa do veículo.

### RF10 - Ordem de Serviço (OS)
- **RF10.1:** Permitir abrir uma OS vinculada a um cliente, veículo e mecânico responsável.
- **RF10.2:** Controlar o fluxo de status da OS: `Orçamento` → `Aguardando Aprovação` → `Em Execução` → `Aguardando Peças` → `Pronto` → `Entregue/Finalizado`.
- **RF10.3:** Permitir adicionar serviços (mão de obra) e peças/produtos na OS, calculando o valor total automaticamente.
- **RF10.4:** Gerar versão em PDF ou link público da OS/Orçamento para aprovação pelo cliente.
- **RF10.5:** Permitir anexar fotos de vistoria de entrada/saída do veículo.