# Escopo do Projeto (MVP)

Este documento define o que **entra** e o que **fica fora** da primeira versão (MVP) para garantir um lançamento rápido e validação real com os primeiros 30 a 50 clientes.

---

## 1. Dentro do Escopo (MVP - V1)

### Núcleo Comum
- Autenticação (cadastro de empresa, login, logout e recuperação de senha).
- Cadastro de clientes e histórico básico.
- Cadastro de serviços e preços.
- Lançamento financeiro manual (entradas e saídas) e resumo do dia/mês.
- Integração de cobrança recorrente para assinaturas do SaaS (Pix/Cartão).
- Botão de envio de mensagem pronta via WhatsApp Web/App (`wa.me`).

### Fluxo Principal do Nicho Piloto
- **Para Oficina Mecânica:** Cadastro de veículos por placa, abertura de Ordem de Serviço (OS), adição de serviços/peças, mudança de status e impressão/compartilhamento em PDF.
- **Para Salão de Beleza:** Agenda visual por profissional, criação/edição/cancelamento de horários e registro de pagamento.

---

## 2. Fora do Escopo (V2 / Futuro)
- Emissão de Nota Fiscal eletrônica (NF-e / NFS-e / NFC-e).
- App nativo na Google Play e App Store (o MVP será Web responsivo/PWA).
- Agendamento online público com pagamento antecipado pelo cliente final.
- Disparo automático de WhatsApp incluso no plano básico (será liberado como Add-on).
- Controle de múltiplos estabelecimentos (franquias) sob o mesmo painel.
- Integração contábil e conciliação bancária automática (OFX/Open Finance).

---

## 3. Estratégia de Lançamento
- **Recomendação:** Embora a arquitetura suporte ambos os nichos, validar primeiro com **um segmento piloto** na sua região (ex: oficinas ou salões de bairro) para fechar os primeiros clientes rapidamente, coletar feedback e só então ativar o segundo módulo.