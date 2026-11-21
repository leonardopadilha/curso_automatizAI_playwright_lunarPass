# Arquitetura e Estrutura de Testes — LunarPass

**Projeto:** LunarPass Test Automation  
**Stack Tecnológica:** Playwright, TypeScript, Kysely, PostgreSQL (Supabase)  
**Objetivo:** Estabelecer o padrão arquitetural, organização de pastas e boas práticas da automação de testes ponta a ponta (E2E) quando o mesmo repositório também reserva espaço para o código da aplicação.

---

## 1. Visão Geral e Princípios Arquiteturais

A arquitetura de testes do **LunarPass** isola a suíte E2E do código da aplicação. A aplicação fica reservada em `src/`. Toda a automação vive em `playwright/`. Os módulos de negócio (`mission-control`, `storefront`) permanecem separados entre si, com manutenibilidade, confiabilidade, velocidade e baixo acoplamento entre a camada de negócio e os seletores visuais da interface.

Hoje `src/` é apenas ilustrativo: o repositório ainda não contém o código do produto. A pasta existe para que, quando a aplicação passar a viver neste repositório, ela ocupe `src/` e a suíte continue inteira em `playwright/`.

### Pilares Arquiteturais

1. **Suíte confinada em `playwright/`:**  
   Especificações, Page Objects, serviços de apoio, fixtures, tipos e acesso a banco ficam sob `playwright/`. O `playwright.config.ts` permanece na raiz porque o Playwright o resolve a partir da raiz do repositório, e cada `project` aponta o `testDir` para dentro de `playwright/e2e/`.

2. **Fixtures First & Dependency Injection (DI):**  
   Eliminação de instanciações manuais de classes (`new LoginPage(page)`) diretamente nos testes. O runner do Playwright é estendido para injetar um fixture centralizado (`app`), agrupado por módulo (`app.mission`, `app.store`) e por integração (`app.services`), fornecendo acesso tipado e sob demanda a páginas, componentes e serviços.

3. **Page Component Object Model (PCOM) Modular:**  
   As páginas e componentes pertencem aos seus respectivos módulos (`playwright/support/pages/mission-control/`, `playwright/support/pages/storefront/`). Apenas componentes efetivamente compartilhados entre dois ou mais módulos residem em `playwright/support/pages/shared/` (como `Toast`). Integrações que não são tela, como o mock do Stripe, ficam em `playwright/support/services/`.

4. **Data Management Híbrido (Database Direct Seeding):**  
   Controle de pré-condições e massa de dados diretamente no banco de dados via **Kysely**, aplicando operações atômicas de limpeza e inserção (`cleanMission`, `cleanAndInsertMission`). Isso reduz o tempo de preparação de cenários e evita testes lentos baseados em navegação desnecessária de UI.

5. **Locators Semânticos e Resilientes (A11y-driven):**  
   Adoção de localizadores orientados à acessibilidade (`getByRole`, `getByLabel`, `getByPlaceholder`). Evita-se o uso de classes CSS transitórias e caminhos relacionais de XPath (como `/..`), reduzindo a fragilidade dos testes perante alterações de design.

6. **Isolamento e Paralelismo Total:**  
   Cada teste é concebido como uma unidade atômica e independente. Cada teste deve utilizar IDs de missão exclusivos para viabilizar execução multi-worker paralela sem condições de corrida (*race conditions*).

7. **Navegação relativa ao `baseURL` do project:**  
   Page Objects navegam com caminhos (`/`, `/mission-control/login`, `/booking/:id`). O host de cada módulo é definido somente no `baseURL` do `project` correspondente em `playwright.config.ts`.

---

## 2. Estrutura de Diretórios do Projeto

Organização do repositório com a aplicação reservada em `src/` e a suíte E2E inteira em `playwright/`:

```plaintext
lunarpass-tests/
├── docs/                                  # Documentações técnicas e guias do projeto
│   ├── aderencia.md                       # Análise de aderência de seletores e acessibilidade
│   ├── arquitetura.md                     # Este documento de arquitetura
│   ├── storefront.md                      # Regras de negócio e especificações funcionais
│   └── prompt/                            # Prompts e instruções de automação
├── src/                                   # Código da aplicação (reservado; hoje ilustrativo)
│   ├── .gitkeep
│   └── README.md
├── playwright/                            # Suíte E2E
│   ├── e2e/                               # Especificações de teste (*.spec.ts) por módulo
│   │   ├── mission-control/
│   │   │   ├── login.spec.ts              # Validações de fluxos de autenticação
│   │   │   └── register.spec.ts           # Validações de cadastro e integridade de missões
│   │   └── storefront/
│   │       ├── home.spec.ts               # Validações da vitrine pública
│   │       ├── missions.spec.ts           # Busca e listagem de missões
│   │       ├── passengers.spec.ts         # Cadastro de passageiros
│   │       ├── payment.spec.ts            # Pagamento e emissão de tickets
│   │       └── seats.spec.ts              # Seleção de assentos
│   └── support/                           # Fixtures, páginas, serviços e dados
│       ├── pages/
│       │   ├── mission-control/           # Páginas e componentes do Mission Control
│       │   │   ├── dash.page.ts           # Painel de controle e listagem de missões
│       │   │   ├── login.page.ts          # Formulário de autenticação
│       │   │   ├── navbar.ts              # Barra de navegação do Mission Control
│       │   │   └── register.page.ts       # Formulário de cadastro de missões
│       │   ├── shared/                    # Componentes compartilhados entre módulos
│       │   │   └── toast.ts               # Feedback flutuante e notificações
│       │   └── storefront/                # Páginas e componentes do Storefront
│       │       ├── booking.page.ts        # Reserva, passageiros e pagamento
│       │       ├── home.page.ts           # Vitrine pública e landing page
│       │       └── missions.page.ts       # Resultados da busca de missões
│       ├── services/
│       │   └── stripe.service.ts          # Mock da função de pagamento Stripe
│       ├── db.ts                          # Conexão Kysely e queries de apoio
│       ├── helpers.ts                     # Funções utilitárias puras (datas, formatações)
│       ├── index.ts                       # Extensão do runner e fixture { app }
│       └── types.ts                       # Tipagem do modelo de domínio
├── package.json                           # Dependências, scripts e metadados do projeto
├── playwright.config.ts                   # Configuração mestre com projects por módulo
└── yarn.lock                              # Lockfile do gerenciador de pacotes
```

---

## 3. Detalhamento das Camadas

### 3.1. Camada de Fixtures e Injeção de Dependências (`playwright/support/index.ts`)

A inicialização e o ciclo de vida dos Page Objects e serviços são gerenciados através da extensão do objeto `test` nativo do Playwright, com os objetos agrupados pelo módulo de negócio:

```typescript
import { test as base, expect, Page } from '@playwright/test'

import { LoginPage } from './pages/mission-control/login.page'
import { DashPage } from './pages/mission-control/dash.page'
import { RegisterPage } from './pages/mission-control/register.page'
import { Navbar } from './pages/mission-control/navbar'

import { HomePage } from './pages/storefront/home.page'
import { MissionsPage } from './pages/storefront/missions.page'
import { BookingPage } from './pages/storefront/booking.page'

import { StripeService } from './services/stripe.service'

import { Toast } from './pages/shared/toast'

const createApp = (page: Page) => ({
  mission: {
    loginPage: new LoginPage(page),
    dashPage: new DashPage(page),
    registerPage: new RegisterPage(page),
    navbar: new Navbar(page),
  },
  store: {
    homePage: new HomePage(page),
    missionsPage: new MissionsPage(page),
    bookingPage: new BookingPage(page),
  },
  services: {
    stripe: new StripeService(page),
  },
  toast: new Toast(page),
})

type App = ReturnType<typeof createApp>

export const test = base.extend<{ app: App }>({
  app: async ({ page }, use) => {
    await use(createApp(page))
  },
})

export { expect }
```

**Benefícios:**
- Os testes em `playwright/e2e/<modulo>/` importam `test` e `expect` de `../../support`.
- O parâmetro `{ app }` disponibiliza namespaces (`app.mission.*`, `app.store.*`, `app.services.*`, `app.toast`) com auto-complete no TypeScript.

---

### 3.2. Camada de Abstração de Interface (PCOM) (`playwright/support/pages/`)

* **Páginas por Módulo:** Encapsulam as rotas pertencentes a cada módulo funcional (`playwright/support/pages/mission-control/` e `playwright/support/pages/storefront/`).
* **Componentes Compartilhados:** Componentes residem em `playwright/support/pages/shared/` **apenas** quando mais de um módulo consome o elemento (ex.: `toast.ts`). Componentes específicos (ex.: `navbar.ts` do Mission Control) pertencem à pasta do seu próprio módulo.
* **Navegação:** Os métodos `go()` usam caminho relativo. O `baseURL` do `project` em execução completa a URL.

#### Diretriz de Seletores (Selector Strategy)

1. **`page.getByRole()`**: Primeira escolha para botões, links, títulos, diálogos e alertas.
2. **`page.getByLabel()`**: Preferencial para inputs associados a rótulos.
3. **`page.getByPlaceholder()`**: Usado para campos de entrada de texto com dicas descritivas.
4. **`page.getByTestId()`**: Utilizado quando a semântica de acessibilidade não for suficiente.
5. **Seletores a Evitar**: XPath absoluto, subidas no DOM (`/..`) e dependência exclusiva de classes de estilização (CSS).

---

### 3.3. Camada de Serviços (`playwright/support/services/`)

Integrações externas que não representam uma tela ficam aqui e entram no fixture em `app.services`. O `StripeService` intercepta `**/functions/v1/stripe-payment` para aprovar, negar ou recusar os dados do cartão sem depender da operadora.

---

### 3.4. Camada de Suporte e Banco de Dados (`playwright/support/db.ts`)

O acesso direto ao banco PostgreSQL é feito utilizando **Kysely** com **pg Pool**. A string de conexão vem de `DATABASE_URL`, carregada por `dotenv/config` a partir do `.env` na raiz do repositório.

Funções expostas hoje:
- **Missões:** `cleanMission`, `cleanAndInsertMission`, `insertMission`, `deleteMission`.
- **Reservas e tickets (limpeza):** `deleteReservation` e `deleteTicket`, chamadas por `cleanMission` antes de remover a missão.

Tipos de domínio (`Mission`, `Reservation`, `Ticket`, `LunarBase`, `CardBrand`, `StripePaymentResponse`) ficam em `playwright/support/types.ts`. Utilitários puros, como `formatDate`, ficam em `playwright/support/helpers.ts`.

---

### 3.5. Camada de Especificação de Testes (`playwright/e2e/`)

Os cenários são implementados seguindo a estrutura **Arrange-Act-Assert (AAA)** dentro das pastas dos seus módulos.

Um spec em `playwright/e2e/<modulo>/` importa o runner assim:

```typescript
import { test, expect } from '../../support'
```

> [!IMPORTANT]
> **Nota de Isolamento de Dados:**
> 1. Cada cenário deve utilizar **IDs de missão exclusivos** (ex.: `LP-0128A`, `LP-3001A`) para evitar colisões entre testes paralelos do Mission Control e do Storefront.
> 2. No **Storefront**, sempre validar missões específicas semeadas pelo próprio teste, **nunca asserções baseadas em contagem total de missões ou posição fixa na lista**, pois a vitrine pública reflete dados compartilhados.

---

## 4. Configuração de Execução e Projects (`playwright.config.ts`)

O arquivo de configuração fica na raiz do repositório. O `testDir` global e o `testDir` de cada `project` apontam para `playwright/e2e`:

```typescript
export default defineConfig({
  testDir: './playwright/e2e',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: 'html',
  use: {
    trace: 'on-first-retry',
    screenshot: 'only-on-failure'
  },
  projects: [
    {
      name: 'mission-control',
      testDir: './playwright/e2e/mission-control',
      use: {
        ...devices['Desktop Chrome'],
        baseURL: 'http://localhost:3000',
      },
    },
    {
      name: 'storefront',
      testDir: './playwright/e2e/storefront',
      use: {
        ...devices['Desktop Chrome'],
        baseURL: 'http://localhost:3000', // TODO: confirmar baseURL do storefront
      },
    },
  ],
});
```

### Comandos de Execução

- **Executar todos os testes:**
  ```bash
  yarn test
  ```
- **Executar apenas o módulo Mission Control:**
  ```bash
  yarn test:mc
  ```
- **Executar apenas o módulo Storefront:**
  ```bash
  yarn test:sf
  ```
- **Listar testes por projeto sem executar:**
  ```bash
  yarn playwright test --list --project=mission-control
  yarn playwright test --list --project=storefront
  ```

Os mesmos recortes existem via `yarn playwright test --project=mission-control` e `--project=storefront`.

---

## 5. Como Adicionar um Novo Módulo

Para criar um novo módulo no projeto (por exemplo, `checkout` ou `account`), siga o roteiro:

1. **Criar a estrutura de páginas:**  
   Crie a pasta `playwright/support/pages/<modulo>/` e implemente os Page Objects específicos da funcionalidade.  
   *Regra de Componentes:* Um componente só deve ir para `playwright/support/pages/shared/` se for comprovadamente reutilizado por mais de um módulo; caso contrário, deve ficar dentro de `playwright/support/pages/<modulo>/`.  
   *Regra de Serviços:* Uma integração externa (mock de API, provedor de pagamento) vai para `playwright/support/services/` e é exposta em `app.services`.

2. **Registrar no App Fixture:**  
   Em `playwright/support/index.ts`, importe os Page Objects criados e adicione um novo grupo no objeto `createApp`:
   ```typescript
   const createApp = (page: Page) => ({
     mission: { ... },
     store: { ... },
     novoModulo: {
       minhaPage: new MinhaPage(page),
     },
     services: { ... },
     toast: new Toast(page),
   })
   ```

3. **Criar a estrutura de testes:**  
   Crie a pasta `playwright/e2e/<modulo>/` e adicione seus arquivos de especificação `*.spec.ts`, importando `{ test, expect }` de `../../support` e consumindo `app.novoModulo.minhaPage`.

4. **Configurar o Project no Playwright:**  
   Em `playwright.config.ts`, adicione a nova entrada em `projects`. O `baseURL` desse project é a única definição de host do módulo:
   ```typescript
   {
     name: 'novo-modulo',
     testDir: './playwright/e2e/novo-modulo',
     use: {
       ...devices['Desktop Chrome'],
       baseURL: 'http://localhost:3000',
     },
   }
   ```

---

## 6. Recomendações e Próximos Passos de Evolução

> [!NOTE]
> **Aviso de Priorização:** As recomendações descritas abaixo representam oportunidades de evolução técnica e melhorias mapeadas para a maturidade do projeto, porém **não serão priorizadas neste momento**. O foco atual permanece na expansão da cobertura e estabilização dos cenários existentes.

1. **Gestão de Variáveis de Ambiente (`.env`):**  
   Extrair a string de conexão com o banco de dados e URLs base para arquivos `.env`, evitando credenciais codificadas diretamente em arquivos do repositório. O `baseURL` de cada módulo continua declarado no `project`.

2. **Reaproveitamento de Sessão de Autenticação (`storageState`):**  
   Implementar um mecanismo de *setup* de autenticação global para persistir o estado do login (cookies/localStorage) em arquivo JSON, permitindo que os testes que exigem autenticação iniciem já autenticados sem refazer o login pela UI a cada teste.

3. **Fábrica de Dados Dedicada (Data Factories):**  
   Estruturar geradores de dados com `@faker-js/faker` encapsulados em módulos de *factory*, padronizando a geração de identificadores de missão (`LP-0000`), datas válidas e valores monetários.

4. **Tratamento de Fechamento de Pool no Teardown:**  
   Adicionar um hook de encerramento (`db.destroy()`) no encerramento da suíte para garantir liberação imediata das conexões do pool do PostgreSQL.
