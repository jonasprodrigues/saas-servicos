# Requisitos Não Funcionais (RNF)

Este documento estabelece os padrões de qualidade, desempenho, segurança, arquitetura e escalabilidade do SaaS.

---

## 1. Arquitetura e Escalabilidade
- **RNF01 - Multi-tenancy Lógico:** Todas as tabelas de domínio devem possuir a coluna `tenant_id` (ou `organization_id`) com índices compostos adequados para garantir isolamento total dos dados entre empresas.
- **RNF02 - Portabilidade de Banco de Dados (Anti Lock-in):** As consultas devem ser feitas exclusivamente via ORM (Prisma ou Drizzle) sobre PostgreSQL padrão, permitindo migração futura do Supabase para banco próprio alterando apenas a `DATABASE_URL`.
- **RNF03 - Armazenamento Desacoplado:** Fotos de vistorias de veículos e imagens de serviços devem ser armazenadas em object storage compatível com S3 (ex: Cloudflare R2), evitando tráfego de binários pesados no banco de dados.

## 2. Desempenho e Latência
- **RNF04 - Co-localização Regional no Brasil:** O banco de dados (Supabase) e o backend/serverless (Vercel) devem ser provisionados na região de São Paulo (`sa-east-1` / `gru1`) para minimizar a latência para usuários brasileiros.
- **RNF05 - Tempo de Resposta:** Operações comuns de listagem de agenda, busca de clientes e atualização de OS devem responder com TTFB inferior a 300ms (percentil 95) dentro do Brasil.
- **RNF06 - Connection Pooling:** Utilizar pooler de conexões (PgBouncer/Supavisor) para evitar esgotamento de conexões do PostgreSQL em ambiente serverless.

## 3. Segurança e Privacidade (LGPD)
- **RNF07 - Criptografia:** Todo o tráfego deve ocorrer via HTTPS (TLS 1.2+). Senhas devem ser armazenadas com hash seguro (bcrypt/argon2) pelo provedor de autenticação.
- **RNF08 - Autorização no Backend:** Todas as requisições de API e Server Actions devem validar a sessão do usuário e filtrar estritamente pelo `tenant_id` pertencente à sessão.
- **RNF09 - Backups:** Backups automáticos diários do banco de dados com retenção mínima de 7 dias.

## 4. Usabilidade e Compatibilidade
- **RNF10 - Design Responsivo (Mobile-first):** A interface deve funcionar perfeitamente em smartphones (uso no box da oficina ou na cadeira do salão) e em desktops (balcão/recepção).
- **RNF11 - Onboarding Self-Service:** O fluxo de cadastro e primeira configuração não deve exigir intervenção humana ou suporte técnico.