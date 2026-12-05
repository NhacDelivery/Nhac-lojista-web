<p align="center">
  <img src="./readme/banner.png" alt="Banner Principal: Logo do App Nhac" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)" alt="React" />
  <img src="https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/vercel-%23000000.svg?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel" />
</p>

## Painel Web do Lojista

Painel administrativo web desenvolvido em **React 19** e **TypeScript** para a gestão completa de estabelecimentos no ecossistema **Nhac Delivery** (Trabalho de Conclusão de Curso).

A aplicação permite que proprietários e equipes operem pedidos em tempo real, mantenham o catálogo de produtos, atendam clientes via chat, administrem funcionários e acompanhem o desempenho financeiro da loja pelo navegador.

---

## Sumário

- [Visão Geral e Arquitetura](#visão-geral-e-arquitetura)
- [Funcionalidades e Contratos de Interação](#funcionalidades-e-contratos-de-interação)
- [Controle de Acesso e Permissões](#controle-de-acesso-e-permissões)
- [Stack Tecnológica](#stack-tecnológica)
- [Pré-requisitos e Variáveis de Ambiente](#pré-requisitos-e-variáveis-de-ambiente)
- [Como Executar Localmente](#como-executar-localmente)
- [Testes Automatizados (E2E e Unitários)](#testes-automatizados-e2e-e-unitários)
- [Deploy em Produção (Vercel)](#deploy-em-produção-vercel)

---

## Visão Geral e Arquitetura

O **Nhac-lojista-web** atua como a interface web operacional dos estabelecimentos no modelo **O2O (Online-to-Offline)** do Nhac Delivery. Toda regra de negócio crítica, cálculo de valores, controle de estoque e transição de status é centralizada na API (`backend-nhac`), que funciona como fonte única de verdade.

- **Comunicação Híbrida (REST + WebSocket):** Utiliza **STOMP.js + SockJS** para receber eventos em tempo real (novos pedidos e mensagens de chat) e **REST** para persistência e reconciliação de estado.
- **Resiliência na Interface:** Em falhas silenciosas de atualização, o painel preserva a lista de pedidos já carregada na tela em vez de apagar os dados por erros transitórios de rede.

---

## Funcionalidades e Contratos de Interação

- **Gestão de Pedidos:** Acompanhamento em tempo real, visualização de detalhes e atualização de status operacional (`PAGO` → `PREPARANDO` → pronto para retirada/entrega), mantendo a lista preservada em caso de instabilidade.
- **Catálogo de Produtos:** Paginação explícita de itens, cadastro, edição e upload de imagens com normalização automática no painel para **JPEG 800×800**.
- **Chat em Tempo Real:** Atendimento a clientes e entregadores com preservação de rascunho até a confirmação de envio pelo servidor (usando o mesmo `clientMessageId` para garantir idempotência).
- **Financeiro e Indicadores:** Visualização de gráficos (Recharts) e agregações por período, com descarte automático de respostas antigas caso o usuário troque o filtro de período rapidamente.
- **Loja, Conta e Equipe:**
  - Salvamento atômico de endereço e coordenadas geográficas da loja;
  - Validação e envio do CPF do responsável somente com dígitos (sem armazenar em `localStorage`/`sessionStorage`);
  - Gestão de cargos e vínculos de funcionários.
- **Tratamento de Sessão:** Respostas HTTP `403` exibem aviso de falta de permissão sem encerrar a sessão; respostas `401` (sessão inválida/expirada) redirecionam para o login.

---

## Controle de Acesso e Permissões

As permissões são validadas no servidor a cada requisição com base no cargo do usuário carregado diretamente do banco de dados:

| Área do Painel | Dono / ADMIN | Funcionário Administrador | Gerente | Atendente |
| :--- | :---: | :---: | :---: | :---: |
| **Pedidos e Chat** | Sim | Sim | Sim | Sim |
| **Catálogo, Painel e Abertura** | Sim | Sim | Sim | Não |
| **Financeiro** | Sim | Sim | Não | Não |
| **Equipe e Configurações da Loja** | Sim | Não | Não | Não |

---

## Stack Tecnológica

- **Core:** React 19, TypeScript, Create React App (CRA)
- **Roteamento:** React Router
- **Tempo Real:** STOMP.js + SockJS (`xhr-polling` em produção)
- **Visualização de Dados:** Recharts
- **Estilização:** CSS Variables (`src/styles/tema.css`)
- **Testes:** Playwright (E2E) e React Testing Library / Jest
- **Hospedagem e Proxy:** Vercel + Vercel Functions / Rewrites

---

## Pré-requisitos e Variáveis de Ambiente

- **Node.js:** Versão 24 (documentada para build/deploy) e `npm`.
- **Backend:** Instância da API `backend-nhac` acessível localmente ou em nuvem.

### Variáveis de Ambiente

Crie um arquivo `.env.local` na raiz do projeto para desenvolvimento local:

```env
REACT_APP_API_URL=http://127.0.0.1:8080/api/v1
REACT_APP_WS_URL=http://127.0.0.1:8080/ws
```

Em **produção (Vercel)**, as variáveis utilizam caminhos relativos roteados via proxy:

```env
REACT_APP_API_URL=/api/v1
REACT_APP_WS_URL=/ws
REACT_APP_WS_TRANSPORTS=xhr-polling
```

---

## Como Executar Localmente

```bash
# 1. Clone o repositório
git clone https://github.com/NhacDelivery/Nhac-lojista-web.git
cd Nhac-lojista-web

# 2. Instale as dependências
npm ci --legacy-peer-deps

# 3. Inicie o servidor de desenvolvimento
npm start
```

A aplicação estará disponível em `http://localhost:3000`.

### Outros Comandos Úteis

```bash
# Análise estática (Lint)
npm run lint

# Testes unitários
CI=true npm test -- --watchAll=false --runInBand

# Build de produção
CI=true npm run build
```

---

## Testes Automatizados (E2E e Unitários)

A suíte **Playwright** cobre os fluxos de sessão, pedidos, catálogo, equipe, loja/conta, chat, financeiro e recuperação de layout:

```bash
# Instale os navegadores do Playwright
npx playwright install --with-deps chromium

# Terminal 1: Suba a aplicação apontando para o backend local (perfil e2e)
REACT_APP_API_URL=http://127.0.0.1:8080/api/v1 BROWSER=none npm start

# Terminal 2: Execute os testes End-to-End
RUN_E2E=true E2E_WEB_BASE_URL=http://localhost:3000 npm run test:e2e
```

---

## Deploy em Produção (Vercel)

O projeto é implantado na **Vercel** com saída de build na pasta `build/` (`npm run build`):

- **Rewrites (`vercel.json`):** Encaminham `/api/:path*` e `/ws/:path*` diretamente para o backend no Google Cloud Run (`[https://backend-nhac.cloud.run](https://backend-nhac.cloud.run)`) e redirecionam rotas SPA para `/index.html`.
- **Transporte WebSocket:** Utiliza `SockJS` com `xhr-polling` para evitar falhas de upgrade WebSocket no proxy reverso.
- **Middleware:** Remove o cabeçalho `Origin` no salto servidor-a-servidor, preserva `Authorization` e desativa cache nas respostas da API.

---
