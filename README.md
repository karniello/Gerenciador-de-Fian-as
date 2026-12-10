# Gerenciador de Finanças — Alzex Finance Pro (Desktop Offline)

Aplicativo desktop **offline** para gestão de finanças pessoais e familiares, inspirado no Alzex Finance Pro. Ele roda no computador, sem depender de internet ou de conta em nuvem: todos os dados ficam em um banco SQLite local.

## ✨ O que ele faz

- **Dashboard** com visão geral das contas, saldos e movimentações.
- **Transações** com divisão em partes (*splits*), etiquetas (*tags*) e projetos.
- **Contas** de vários tipos: carteira, conta corrente, cartão de crédito, investimento e poupança, cada uma com sua moeda.
- **Categorias e subcategorias** hierárquicas de receitas e despesas.
- **Membros da família**, para acompanhar as finanças de cada pessoa.
- **Orçamentos** por categoria e período.
- **Relatórios** e **calendário financeiro** com as movimentações.
- **Transações recorrentes** e **lembretes** de contas a pagar, com verificação automática a cada 30 minutos.
- **Moedas e câmbio**, com conversão para a moeda base.
- **Conexões bancárias** (visão de Open Banking).
- **Backup automático** do banco de dados ao fechar o aplicativo, com pasta configurável pelo usuário (ex.: Google Drive, Dropbox) e rotação de até 15 backups.

## 🧰 Tecnologias

| Camada | Tecnologias |
|---|---|
| Desktop | Electron 44 (processo principal em `electron/main.ts`, `preload.ts`) |
| Interface | React 19, TypeScript, Vite, Tailwind CSS 4 |
| Estado | Zustand (`src/store/useFinanceStore.ts`) |
| Banco de dados | SQLite (arquivo local `alzex_finance.db`) + Drizzle ORM (`src/db/schema.ts`) |
| Visualização | Recharts, `lucide-react`, `motion`, `canvas-confetti` |
| Empacotamento | electron-builder (instalador NSIS e versão portátil para Windows x64) |

## 💾 Banco de dados

O esquema (Drizzle ORM) inclui as tabelas `currencies`, `accounts`, `categories`, `family_members`, `projects`, `tags`, `transactions`, `transaction_splits`, `transaction_tags` e `budgets`. O arquivo do banco fica na pasta de dados do usuário (`alzex_finance.db`) e **não** é enviado ao repositório.

## 🚀 Como rodar

```bash
# 1. Clone o repositório
git clone https://github.com/karniello/Gerenciador-de-Fian-as.git
cd Gerenciador-de-Fian-as

# 2. Instale as dependências (Node.js e npm)
npm install

# 3a. Rode só a interface web (modo de desenvolvimento, porta 3000)
npm run dev

# 3b. Rode o aplicativo desktop em modo de desenvolvimento
npm run electron:dev
```

### Gerar o aplicativo para Windows

```bash
npm run electron:build
```

O comando gera, na pasta `release/`, o instalador (`Alzex Finance Pro-Setup-...exe`) e a versão portátil (`Alzex Finance Pro-Portable-...exe`), ambos para Windows x64.

## 📁 Estrutura do projeto

```
Gerenciador-de-Fian-as/
├── electron/
│   ├── main.ts             # Processo principal: janela, SQLite, IPC e auto-backup
│   └── preload.ts          # Ponte segura entre a interface e o processo principal
├── electron-builder.json   # Configuração do empacotamento (Alzex Finance Pro)
├── index.html              # Página da interface
├── package.json            # Dependências e scripts (dev, build, electron:dev, electron:build)
├── vite.config.ts          # Configuração do Vite
├── .env.example            # Exemplo de variáveis de ambiente (GEMINI_API_KEY, opcional)
└── src/
    ├── App.tsx             # Telas e navegação por abas
    ├── main.tsx            # Ponto de entrada da interface
    ├── components/         # Telas por área: dashboard, transactions, budgets,
    │                       # reports, recurring, calendar, categories, currencies,
    │                       # banking, accounts, reminders, layout, common, electron-view
    ├── store/
    │   └── useFinanceStore.ts  # Estado global da aplicação (Zustand)
    ├── db/
    │   └── schema.ts       # Esquema do banco SQLite (Drizzle ORM)
    ├── data/
    │   └── initialData.ts  # Dados iniciais da aplicação
    ├── types/              # Tipos TypeScript
    └── utils/              # Funções utilitárias
```

## 📝 Observações

- O aplicativo é **offline-first**: funciona sem internet; as telas de câmbio e conexões bancárias dependem de dados e cotações informados localmente.
- O nome do produto empacotado é **Alzex Finance Pro** (`com.alzexfinance.desktop`); este repositório é uma implementação independente inspirada nele.
- Arquivos de dados do usuário (banco SQLite, backups e configurações) ficam fora do repositório, na pasta de dados do aplicativo.
