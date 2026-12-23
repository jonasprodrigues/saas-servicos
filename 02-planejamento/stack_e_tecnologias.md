# Stack e Tecnologias

A stack foi escolhida priorizando **velocidade de desenvolvimento**, **baixo custo inicial**, **baixa latência no Brasil** e **facilidade de migração futura**.

---

## 1. Aplicação (Full-stack)
- **Framework:** **Next.js** (React + TypeScript) — unifica frontend e backend/APIs em um único projeto, sendo o padrão mais dominado por ferramentas de IA.
- **Estilização e UI:** **Tailwind CSS** + **Shadcn/ui** — componentes prontos, responsivos e com visual profissional para acelerar a entrega.

## 2. Banco de Dados e Armazenamento
- **Banco Principal:** **Supabase (PostgreSQL)** na região **São Paulo (`sa-east-1`)**.
  - *Vantagem:* PostgreSQL padrão de mercado, permitindo migração futura para servidor/VPS própria se necessário.
- **ORM:** **Prisma** ou **Drizzle ORM** — garante tipagem segura e evita dependência direta do cliente proprietário do Supabase (*anti vendor lock-in*).
- **Armazenamento de Arquivos (Fotos):** **Cloudflare R2** — compatível com S3, plano gratuito generoso e zero taxa de transferência (*egress*), ideal para fotos de vistorias e cortes.

## 3. Infraestrutura e Hospedagem
- **Deploy Frontend/API:** **Vercel** (com funções na região `gru1` - São Paulo para acompanhar a região do banco).
- **Conexões:** Uso de *connection pooling* (PgBouncer/Supavisor) para evitar lentidão e estouro de conexões.

## 4. Integrações Essenciais do Nicho
- **Pagamentos/Assinaturas:** **Asaas** ou **Mercado Pago** (excelentes no Brasil para cobrança recorrente via Pix e Boleto) ou **Stripe** (cartão).
- **WhatsApp Automático (Add-on V2):** **Evolution API** (open-source) ou **API Oficial do WhatsApp (Meta)**.

## 5. Alternativa Considerada (PHP)
- **Laravel + Filament + PostgreSQL:** Excelente alternativa caso o desenvolvedor já domine PHP e prefira gerar painéis administrativos, tabelas e gráficos com poucas linhas de código sem escrever HTML/CSS.