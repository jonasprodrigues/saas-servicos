# Regras de Negócio (RN)

Este documento define as políticas comerciais, precificação, limites de planos e regras operacionais do SaaS.

---

## 1. Modelo de Precificação e Planos (Por Empresa)

### RN01 - Estrutura de Planos
A cobrança é realizada **por empresa (CNPJ/estabelecimento)** com assinatura mensal recorrente:

1. **Plano Essencial (Porta de Entrada / Isca) — R$ 29,90/mês**
   - Limite de **1 profissional/mecânico** (ou até 2 usuários no total: dono + 1).
   - Acesso à Agenda (Salão) ou OS básica (Oficina), cadastro de clientes e caixa simples.
   - **WhatsApp Manual:** Apenas botão de redirecionamento (`wa.me`) com mensagem pronta (custo zero de API).
   - Sem controle avançado de estoque e sem disparo automático de mensagens.

2. **Plano Profissional (Foco em Lucro) — R$ 69,90 a R$ 99,90/mês**
   - Múltiplos profissionais/mecânicos (ex: até 10 usuários).
   - Controle de comissões, estoque de peças (oficina), pacotes de serviços (salão).
   - Relatórios financeiros completos e geração de OS/recibos em PDF.

3. **Add-on de WhatsApp Automático — + R$ 29,90 a R$ 49,90/mês**
   - Pode ser adicionado a qualquer plano para liberar lembretes automáticos de agendamento e notificações de status de OS.
   - Possui franquia mensal de mensagens para proteger a margem contra uso abusivo.

### RN02 - Política de Inadimplência
- **Tolerância:** Até 5 dias após o vencimento com aviso amigável no sistema.
- **Bloqueio parcial:** Do 6º ao 15º dia, o acesso fica restrito ao modo leitura (o cliente vê seus dados, mas não cria novos agendamentos ou OS).
- **Suspensão:** Após 15 dias, o acesso é bloqueado até a confirmação do pagamento (Pix/Cartão). Os dados são mantidos por 90 dias antes de eventual exclusão.

---

## 2. Regras Operacionais e de Produto

### RN03 - Foco e Modularidade
- Embora compartilhem o mesmo banco e núcleo, cada empresa escolhe seu segmento no cadastro (`SALAO` ou `OFICINA`) para exibir apenas os menus e fluxos relevantes ao seu dia a dia.

### RN04 - Isolamento de Dados
- Um usuário pertencente ao `tenant_id` A nunca pode visualizar, editar ou excluir registros (clientes, veículos, agenda, OS, financeiro) do `tenant_id` B.

### RN05 - Fechamento de OS e Agendamento
- Ao finalizar uma Ordem de Serviço ou concluir um atendimento no salão:
  1. O sistema deve gerar automaticamente o lançamento de entrada no módulo Financeiro.
  2. Caso haja produtos/peças vinculados (ex: oficina), deve dar baixa automática no estoque.
  3. Deve calcular e registrar a comissão do profissional/mecânico responsável.

### RN06 - Aquisição e Suporte (Viabilidade do Plano de R$ 29,90)
- O Plano Essencial (R$ 29,90) não inclui suporte humano prioritário por vídeo/telefone; o atendimento é self-service (central de ajuda/vídeos curtos) para preservar a margem líquida unitária (~R$ 18 a R$ 24/mês por cliente).