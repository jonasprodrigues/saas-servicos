# DOCUMENTAÇÃO DO PROTÓTIPO
## SaaS de Gestão Empresarial — MVP V1

**Documento:** Diretrizes de desenvolvimento do protótipo  
**Versão:** 1.0  
**Etapa:** Prototipação  
**Objetivo:** Construir e validar a primeira versão visual e navegável do produto antes do desenvolvimento definitivo.

---

## 1. Objetivo do protótipo

Desenvolver um protótipo funcional e navegável de uma plataforma SaaS de gestão empresarial, inicialmente direcionada a pequenos negócios, com foco nos segmentos de oficinas mecânicas e salões de beleza.

O protótipo deverá permitir visualizar e experimentar os principais fluxos de utilização do sistema, simulando as operações essenciais do MVP.

A finalidade desta etapa é:

- Validar a experiência do usuário (UX).
- Avaliar a organização e a facilidade de navegação.
- Apresentar o produto a potenciais clientes.
- Identificar necessidades e dificuldades dos usuários.
- Reduzir retrabalho antes do desenvolvimento definitivo.
- Validar o interesse comercial nos segmentos escolhidos.

## 2. Estratégia tecnológica

A primeira versão será desenvolvida utilizando tecnologias web básicas, concentradas em um único arquivo.

| Tecnologia | Aplicação |
|---|---|
| HTML5 | Estrutura das páginas e componentes |
| CSS3 interno | Identidade visual e responsividade |
| JavaScript interno | Interações e simulação das funcionalidades |
| LocalStorage | Armazenamento local de dados fictícios, quando necessário |

**Arquivo principal:** `index.html`

### 2.1. Restrições técnicas desta etapa

O protótipo não deverá possuir:

- Backend ou API.
- Banco de dados remoto.
- Autenticação real.
- Integração real com gateways de pagamento.
- Envio automático de mensagens pelo WhatsApp.
- Emissão de documentos fiscais.

As funcionalidades deverão ser simuladas de maneira convincente, sem apresentar operações fictícias como integrações reais.

### 2.2. Organização do código

Mesmo utilizando um único arquivo, o código deverá ser organizado em seções:

1. Estrutura HTML.
2. Estilos CSS.
3. Componentes visuais.
4. Dados fictícios.
5. Funções JavaScript.
6. Eventos e interações.
7. Responsividade.

O objetivo é facilitar uma futura migração para React, sem transformar o protótipo em um código desorganizado.

---

## 3. Arquitetura visual

O sistema deverá adotar um padrão de interface administrativa SaaS.

### 3.1. Estrutura principal

- Menu lateral com navegação.
- Cabeçalho superior com identificação da empresa e usuário.
- Área central para exibição das páginas.
- Cards para indicadores e informações importantes.
- Tabelas para listagens.
- Modais para cadastro e edição.
- Notificações para ações realizadas.

### 3.2. Identidade visual

A interface deverá transmitir profissionalismo, simplicidade e confiança.

| Elemento | Cor |
|---|---|
| Fundo geral | `#F5F7FA` |
| Menu lateral | `#172554` |
| Cor principal | `#2563EB` |
| Cards | `#FFFFFF` |
| Texto principal | `#1E293B` |
| Bordas | `#E2E8F0` |

**Tipografia:** Inter ou Arial.

**Diretriz:** Evitar excesso de cores, animações e elementos decorativos. Priorizar legibilidade, hierarquia visual e facilidade de utilização.

---

## 4. Estrutura funcional do protótipo

### 4.1. Núcleo comum

As seguintes telas deverão ser desenvolvidas:

| Tela | Funcionalidades simuladas |
|---|---|
| Login | E-mail e senha |
| Criar conta | Cadastro da empresa e usuário administrador |
| Recuperar senha | Simulação de recuperação de acesso |
| Dashboard | Indicadores, resumo financeiro e atividades recentes |
| Clientes | Listagem, cadastro, edição e histórico |
| Serviços | Cadastro, edição, preços e listagem |
| Financeiro | Lançamento de entradas e saídas |
| Assinatura | Visualização do plano e situação da assinatura |
| Configurações | Dados cadastrais da empresa |

![Dashboard do sistema](./03-modelagem/Mapa-de-processo%20Login.png)

### 4.2. Módulo específico — Oficina mecânica

- Cadastro  de veículos.
- Identificação por placa.
- Cadastro e consulta de clientes vinculados aos veículos.
- Abertura de Ordem de Serviço (OS).
- Inclusão de serviços e peças.
- Cálculo do valor total.
- Alteração do status da OS.
- Visualização e impressão da OS.
- Simulação de compartilhamento em PDF.

### 4.3. Módulo específico — Salão de beleza

- Agenda visual.
- Organização por profissional.
- Cadastro de horários.
- Edição de agendamentos.
- Cancelamento de horários.
- Associação de clientes e serviços.
- Registro de pagamentos.
- Visualização da agenda diária e semanal.

**Diretriz de desenvolvimento:** O núcleo comum deverá ser desenvolvido primeiro. O módulo específico será escolhido como piloto para validar o produto comercialmente.

---

## 5. Estratégia de navegação e experiência do usuário

A navegação deverá ser intuitiva, permitindo que um usuário sem conhecimentos técnicos consiga utilizar o sistema.

Requisitos:

- Menu lateral com identificação clara das funcionalidades.
- Botões com nomes objetivos.
- Formulários simples.
- Confirmação de operações importantes.
- Mensagens de sucesso e erro.
- Navegação sem necessidade de recarregar a página.
- Layout adaptável a computadores, tablets e celulares.

### 5.1. Simulação das operações

As principais operações deverão funcionar no protótipo:

- Cadastrar cliente.
- Editar cliente.
- Cadastrar serviço.
- Registrar entrada financeira.
- Registrar saída financeira.
- Consultar indicadores.
- Criar e editar registros específicos do nicho.
- Navegar entre as telas.

Os dados poderão ser fictícios, mas deverão ser coerentes entre as diferentes telas.

---

## 6. Cronograma diário de desenvolvimento

**Previsão: 10 dias de trabalho.**

O cronograma considera uma atividade principal por dia, com entrega verificável ao final de cada etapa.

| Dia | Status | Atividade | Resultado esperado |
|---|---|---|---|
| 22/12/2026 | ![PRONTO](https://img.shields.io/badge/PRONTO-brightgreen) | Definição da identidade visual, estrutura do projeto e organização do HTML | Arquivo inicial e padrão visual definidos |
| 22/12/2026 | ![PRONTO](https://img.shields.io/badge/PRONTO-brightgreen) | Desenvolvimento do layout principal, menu lateral e cabeçalho | Estrutura de navegação funcional |
| 23/12/2026 | ![PRONTO](https://img.shields.io/badge/PRONTO-brightgreen) | Desenvolvimento do Dashboard | Painel com indicadores e informações fictícias |
| 23/12/2026 | ![PRONTO](https://img.shields.io/badge/PRONTO-brightgreen) | Desenvolvimento da tela de Clientes | Listagem, cadastro e edição simulados |
| 24/12/2026 | ![PRONTO](https://img.shields.io/badge/PRONTO-brightgreen) | Desenvolvimento da tela de Serviços | Cadastro, edição e gerenciamento de preços |
| 24/12/2026 | ![PRONTO](https://img.shields.io/badge/PRONTO-brightgreen) | Desenvolvimento do módulo Financeiro | Controle de entradas, saídas e resumo financeiro |
| 25/12/2026 | ![PENDENTE](https://img.shields.io/badge/PENDENTE-lightcoral) | Desenvolvimento do módulo específico do nicho piloto | Fluxo principal do segmento funcionando |
| 25/12/2026 | ![PENDENTE](https://img.shields.io/badge/PENDENTE-lightcoral) | Implementação das interações, modais, notificações e armazenamento local | Operações simuladas funcionando |
| 26/12/2026 | ![PENDENTE](https://img.shields.io/badge/PENDENTE-lightcoral) | Responsividade, revisão visual e correção de erros | Protótipo HTML/CSS/JavaScript revisado e adaptado a diferentes dispositivos |
| 27/12/2026 | ![PENDENTE](https://img.shields.io/badge/PENDENTE-lightcoral) | Preparação do ambiente React e migração da estrutura HTML/CSS/JavaScript para componentes React | Aplicação convertida para React, com componentes e páginas organizados |
| 28/12/2026 | ![PENDENTE](https://img.shields.io/badge/PENDENTE-lightcoral) | Configuração do projeto Supabase e integração com React | Aplicação conectada ao banco de dados Supabase |
| 28/12/2026 | ![PENDENTE](https://img.shields.io/badge/PENDENTE-lightcoral) | Modelagem do banco de dados e criação das tabelas necessárias | Estrutura do banco de dados criada e relacionamentos definidos |
| 29/12/2026 | ![PENDENTE](https://img.shields.io/badge/PENDENTE-lightcoral) | Implementação das operações de cadastro, consulta, edição e exclusão (CRUD) | Aplicação realizando operações reais no banco de dados |
| 29/12/2026 | ![PENDENTE](https://img.shields.io/badge/PENDENTE-lightcoral) | Testes de cadastros, consultas, alterações e exclusões | Operações verificadas e dados persistidos corretamente no Supabase |
| 30/12/2026 | ![PENDENTE](https://img.shields.io/badge/PENDENTE-lightcoral) | Testes de integração, responsividade e correção de erros | Aplicação integrada e funcionamento validado |
| 30/12/2026 | ![PENDENTE](https://img.shields.io/badge/PENDENTE-lightcoral) | Apresentação e documentação técnica | Versão V1 documentada e pronta para validação |

### 6.1. Controle diário de atividades

| Dia | Status | Observações |
|---|---|---|
| 01 | Pendente | |
| 02 | Pendente | |
| 03 | Pendente | |
| 04 | Pendente | |
| 05 | Pendente | |
| 06 | Pendente | |
| 07 | Pendente | |
| 08 | Pendente | |
| 09 | Pendente | |
| 10 | Pendente | |

Os status deverão ser atualizados conforme o andamento do projeto.

---

## 7. Critérios de conclusão do protótipo

O protótipo será considerado concluído quando atender aos seguintes critérios:

- [ ] Identidade visual aplicada em todas as telas.
- [ ] Menu de navegação funcionando.
- [ ] Dashboard apresentando informações coerentes.
- [ ] Cadastro e edição de clientes funcionando.
- [ ] Cadastro e edição de serviços funcionando.
- [ ] Lançamentos financeiros simulados funcionando.
- [ ] Módulo específico do nicho piloto funcionando.
- [ ] Botões e formulários com interações implementadas.
- [ ] Dados fictícios coerentes entre as telas.
- [ ] Layout responsivo.
- [ ] Impressão ou compartilhamento da documentação operacional aplicável.
- [ ] Ausência de erros que impeçam a navegação.
- [ ] Documentação técnica atualizada.

---

## 8. Validação com potenciais clientes

Após a conclusão, o protótipo deverá ser apresentado a pequenos empresários do segmento escolhido.

A validação deverá observar:

1. O empresário consegue entender a finalidade do sistema?
2. Consegue localizar facilmente as funcionalidades?
3. Os processos correspondem à rotina real do estabelecimento?
4. Existe alguma funcionalidade essencial que está faltando?
5. O sistema economizaria tempo ou facilitaria a gestão?
6. O empresário demonstraria interesse em contratar uma solução como essa?

**Meta inicial:** obter feedback de 5 a 10 potenciais clientes antes de iniciar o desenvolvimento definitivo.

A validação comercial deverá avançar posteriormente para a meta de 30 a 50 primeiros clientes.

---

## 9. Próxima etapa: desenvolvimento definitivo

Depois da validação do protótipo, recomenda-se iniciar a construção da aplicação real utilizando uma arquitetura moderna.

| Tecnologia | Responsabilidade |
|---|---|
| React | Interface e componentes |
| TypeScript | Tipagem e organização do código |
| CSS | Estilização |
| Supabase | Banco de dados, autenticação e backend |
| Gateway de pagamento | Assinaturas recorrentes |
| Vercel | Hospedagem e publicação |

A arquitetura definitiva deverá separar o núcleo comum dos módulos específicos de cada segmento, permitindo adicionar novos nichos futuramente.

---

## 10. Diretriz final do projeto

O objetivo desta primeira versão não é construir um sistema completo, mas sim desenvolver uma demonstração suficientemente funcional para validar a proposta de valor.

**Princípio de desenvolvimento:**

Construir primeiro, testar com usuários reais, coletar feedback e somente depois investir na implementação definitiva.

O protótipo deverá priorizar simplicidade, clareza, usabilidade e velocidade de desenvolvimento, mantendo o escopo controlado para evitar funcionalidades desnecessárias nesta etapa.

**Entrega final esperada:** um arquivo `index.html` responsivo, navegável e interativo, capaz de demonstrar os principais fluxos de gestão do segmento piloto.
