# LED Inventory — SaaS de Inventário de Painéis LED

Sistema web multi-tenant para empresas de locação e instalação de painéis LED (P3/P4). Controle de gabinetes individuais, status em tempo real, check-in/check-out via QR Code e calculadora de m².

## Funcionalidades (MVP)

- **Multi-tenant SaaS** — cada empresa tem inventário isolado
- **Cadastro de produtos** — pitch (P3/P4), ambiente (indoor/outdoor), dimensões do gabinete
- **Gabinetes individuais** — QR Code único por placa, lote e frequência
- **Status** — Disponível, Locado/Em evento, Manutenção
- **Scanner QR** — check-out na saída e check-in no retorno
- **Calculadora m²** — informe largura × altura e veja quantos gabinetes são necessários + estoque
- **Histórico de movimentações**

## Stack

- Next.js 16 (App Router) + TypeScript
- Tailwind CSS 4
- Prisma + SQLite (dev) / PostgreSQL (produção)
- html5-qrcode (leitura) + qrcode (geração)

## Como rodar

```bash
cd led-inventory
npm install
npm run db:push
npm run dev
```

Acesse [http://localhost:3000](http://localhost:3000), crie uma conta de empresa e comece a cadastrar produtos.

## Estrutura do banco

| Tabela | Descrição |
|--------|-----------|
| `Organization` | Empresa cliente do SaaS |
| `User` | Usuários (admin/operador) |
| `Product` | Modelos de gabinete (P3/P4, dimensões) |
| `PanelItem` | Gabinete individual com QR Code e status |
| `Movement` | Saídas e retornos |
| `Client` | Clientes vinculados às locações |
| `MaintenanceLog` | Histórico de manutenção |

## Produção (SaaS)

1. Troque `DATABASE_URL` no `.env` para PostgreSQL
2. Defina `SESSION_SECRET` com uma chave segura
3. Deploy em Vercel, Railway ou similar
4. Próximos passos: planos/billing (Stripe), convite de usuários, relatórios PDF

## Fluxo operacional

1. Cadastre **produtos** (ex: P3 Indoor 500×500 mm)
2. Cadastre **gabinetes** — o sistema gera QR Codes automaticamente
3. Imprima os QR Codes e cole nos gabinetes
4. Na **saída para evento**, use o Scanner QR (check-out)
5. No **retorno**, escaneie novamente (check-in)
6. Use a **Calculadora m²** para montar orçamentos e verificar estoque
