# **Projeto prático: do Kaggle aos Relatórios de QA com Python e Playwright**

A proposta é construir um projeto completo de Quality Assurance, utilizando dados públicos do Kaggle para gerar massas de testes, alimentar uma aplicação, executar testes automatizados e produzir relatórios.

Vamos estruturar isso como um projeto real, que poderá ser publicado no GitHub e utilizado como material de estudo no **Hora do QA**.

## **1. Visão geral do projeto**

## **Pipeline de automação de QA**

1. **Kaggle – Fonte de dados**

   Baixar datasets de produtos e clientes.
2. **Python – Preparação dos dados**

   Limpar, validar, transformar e gerar massas de testes em JSON.
3. **API – Integração com a aplicação**

   Cadastrar produtos e usuários por meio de requisições HTTP.
4. **Playwright – Automação**

   Executar testes de API e interface (E2E).
5. **Relatórios de QA – Análise**

   Consolidar resultados, evidências, falhas e indicadores.

### **Tecnologias utilizadas**

| Tecnologia     | Finalidade                  |
| -------------- | --------------------------- |
| Kaggle         | Obter bases de dados        |
| Python         | Tratar e gerar massas       |
| Pandas         | Manipular dados             |
| JSON           | Armazenar dados de teste    |
| ServeRest      | Aplicação de teste          |
| Playwright     | Automação de API e E2E      |
| Pytest         | Opcional para testes Python |
| GitHub Actions | Execução automatizada       |
| HTML/JSON      | Relatórios                  |

**Aplicação de referência:** vamos utilizar o ServeRest, que disponibiliza uma API e uma interface simulando um e-commerce.

- API: [ServeRest](https://serverest.dev)
- Frontend: [ServeRest Frontend](https://front.serverest.dev)

## **2. Estrutura do projeto**

Crie um repositório chamado `kaggle-qa-automation`.

A estrutura inicial será:

```plaintext
kaggle-qa-automation/
│
├── datasets/
│   ├── raw/
│   │   ├── products.csv
│   │   └── customers.csv
│   │
│   └── processed/
│       ├── products.json
│       └── customers.json
│
├── python/
│   ├── requirements.txt
│   ├── process_data.py
│   └── generate_test_data.py
│
├── playwright/
│   ├── tests/
│   │   ├── api/
│   │   │   ├── products.spec.js
│   │   │   └── users.spec.js
│   │   │
│   │   └── e2e/
│   │       └── products.spec.js
│   │
│   ├── utils/
│   │   └── data.factory.js
│   │
│   └── playwright.config.js
│
├── reports/
│
├── .gitignore
├── package.json
└── README.md
```

A separação entre `raw` e `processed` é importante: os arquivos originais ficam preservados e os dados preparados para automação ficam em outro diretório.

## **3. Etapa 1 – Kaggle: baixar os datasets**

### **3.1 Criar uma conta**

Acesse [Kaggle](https://www.kaggle.com) e crie uma conta gratuita.

Depois, acesse a área de datasets.

### **3.2 Escolher as bases de dados**

Para este projeto, procure duas bases:

[CSV Optimization Checklist for Faster Digital Shelf Onboarding](https://images.openai.com/static-rsc-4/0sIwyvggjHcxy9y5Un0dudWUP2FTd_gr_DwOYQ1-NuNbZGJMYYDWvadZMOBKNDDEdEogGcHtgUwrDO2fUmCya9XUM2aN6rT-DZNPHvLr4T9QvFrfBvsMfcCgC3yatD71nCtRM-t2rbf3PoV2XERTk7ZUKLon0NLZJM8jSBxwk28?purpose=inline)

**Base de produtos**

Pesquise por `E-commerce Products Dataset`.

Procure registros que tenham:

- Nome do produto
- Preço
- Descrição
- Quantidade em estoque

[Pesquisar produtos no Kaggle](https://www.kaggle.com/datasets?search=ecommerce+products\&utm_source=chatgpt.com)

[How to Effortlessly Filter Large Datasets Using Gigasheet](https://images.openai.com/static-rsc-4/9wtYzp8eVBir5NPxNKAMZB6J8CSabMH0T7Q7vYKBkvxcRpXb0XqUWsx7Y0cXiWpoRePG6mF-3wUpWzPWHNZOSQ2oHdyDW_v2PKHVbGSQc24Vx5qnndzhQNOTm4JotQ3ki78nxj64qabwkLkPCC0ndAFpwJUaGUuegnwGvS14BbM?purpose=inline)

**Base de clientes**

Pesquise por `E-commerce Customers Dataset`.

Procure registros que tenham:

- Nome
- E-mail
- Identificador do cliente

[Pesquisar clientes no Kaggle](https://www.kaggle.com/datasets?search=ecommerce+customers\&utm_source=chatgpt.com)

**Importante:** os datasets podem ter nomes de colunas diferentes. Por isso, vamos normalizar os campos com Python.

### **3.3 Baixar os arquivos**

1. Abra o dataset escolhido.
2. Verifique a descrição, licença e estrutura dos dados.
3. Clique em Download.
4. Extraia os arquivos ZIP.
5. Copie os CSVs para:

```plaintext
datasets/raw/
```

O resultado esperado:

```plaintext
datasets/raw/
    products.csv
    customers.csv
```

Não utilize dados pessoais reais de clientes. Prefira dados públicos anonimizados ou fictícios e verifique a licença de cada dataset.

## **4. Etapa 2 – Python: tratar e gerar massas de testes**

Agora vamos transformar os arquivos CSV em JSON.

O objetivo é produzir dados compatíveis com os campos que a API do ServeRest espera.

### **4.1 Preparar o ambiente Python**

Dentro da pasta do projeto, execute:

```bash
python -m venv venv
```

Ative o ambiente virtual.

Windows:

```bash
venv\Scripts\activate
```

Linux:

```bash
source venv/bin/activate
```

Crie o arquivo `python/requirements.txt`:

```plaintext
pandas
```

Instale a dependência:

```bash
pip install -r python/requirements.txt
```

### **4.2 Criar o script de tratamento**

Crie `python/process_data.py`.

Este exemplo considera que o CSV de produtos possui as colunas `product_name`, `price`, `description` e `stock`, enquanto o CSV de clientes possui `name` e `email`.

Se o dataset tiver outros nomes, ajuste o mapeamento.

```python

import pandas as pd
import json
import re
from pathlib import Path

BASE_DIR = Path(__file__).resolve().parents[1]

RAW_DIR = BASE_DIR / "datasets" / "raw"
OUTPUT_DIR = BASE_DIR / "datasets" / "processed"

OUTPUT_DIR.mkdir(parents=True, exist_ok=True)


def normalize_email(email):
    email = str(email).strip().lower()
    return email


def process_products():

    df = pd.read_csv(RAW_DIR / "products.csv")

    products = []

    for _, row in df.iterrows():

        nome = str(row["product_name"]).strip()
        descricao = str(row["description"]).strip()

        try:
            preco = float(row["price"])
            quantidade = int(row["stock"])
        except (ValueError, TypeError):
            continue

        if not nome or nome.lower() == "nan":
            continue

        if preco < 0 or quantidade < 0:
            continue

        products.append({
            "nome": nome,
            "preco": preco,
            "descricao": descricao,
            "quantidade": quantidade
        })

    with open(OUTPUT_DIR / "products.json", "w",
              encoding="utf-8") as file:
        json.dump(products, file, ensure_ascii=False, indent=4)

    print(f"Produtos processados: {len(products)}")


def process_customers():

    df = pd.read_csv(RAW_DIR / "customers.csv")

    customers = []
    emails = set()

    for _, row in df.iterrows():

        nome = str(row["name"]).strip()
        email = normalize_email(row["email"])

        if not nome or nome.lower() == "nan":
            continue

        if not re.match(r"^[^@\s]+@[^@\s]+\.[^@\s]+$", email):
            continue

        if email in emails:
            continue

        emails.add(email)

        customers.append({
            "nome": nome,
            "email": email,
            "password": "Teste@123",
            "administrador": "false"
        })

    with open(OUTPUT_DIR / "customers.json", "w",
              encoding="utf-8") as file:
        json.dump(customers, file, ensure_ascii=False, indent=4)

    print(f"Clientes processados: {len(customers)}")


if __name__ == "__main__":

    process_products()
    process_customers()

    print("Processamento finalizado!")

```

### **4.3 Executar o processamento**

Na raiz do projeto:

```bash
python python/process_data.py
```

Resultado esperado:

```plaintext
Produtos processados: 500
Clientes processados: 300

Processamento finalizado!
```

Os números acima são apenas ilustrativos.

### **4.4 Resultado dos arquivos JSON**

`products.json`:

```json
[
    {
        "nome": "Notebook",
        "preco": 3500.00,
        "descricao": "Notebook para uso profissional",
        "quantidade": 20
    },
    {
        "nome": "Mouse",
        "preco": 89.90,
        "descricao": "Mouse sem fio",
        "quantidade": 100
    }
]
```

`customers.json`:

```json
[
    {
        "nome": "Cliente QA 001",
        "email": "cliente001@qa.com.br",
        "password": "Teste@123",
        "administrador": "false"
    }
]
```

Observe que estamos utilizando os dados do Kaggle, mas também adaptando os campos para o formato esperado pela aplicação.

**Uma observação importante:** os e-mails devem ser únicos para que os testes de cadastro não falhem por duplicidade. Para um projeto real, recomendo gerar identificadores únicos para cada execução, em vez de depender dos e-mails originais.

## **5. Etapa 3 – Playwright: configurar a automação**

Vamos utilizar JavaScript com Playwright para testar a API.

### **5.1 Preparar o Node.js**

Entre na pasta `playwright`:

```bash
cd playwright
npm init -y
npm install -D @playwright/test
npx playwright install
```

Configure o `package.json`:

```json
{
  "name": "kaggle-qa-automation",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "test": "npx playwright test",
    "test:api": "npx playwright test tests/api",
    "test:e2e": "npx playwright test tests/e2e",
    "report": "npx playwright show-report"
  },
  "devDependencies": {
    "@playwright/test": "latest"
  }
}
```

### **5.2 Configurar o Playwright**

Crie `playwright.config.js`:

```javascript

import { defineConfig } from '@playwright/test';

export default defineConfig({

    testDir: './tests',

    fullyParallel: false,

    reporter: [
        ['list'],
        ['html', {
            outputFolder: '../reports/html',
            open: 'never'
        }],
        ['json', {
            outputFile: '../reports/results.json'
        }]
    ],

    use: {
        baseURL: 'https://serverest.dev',
        extraHTTPHeaders: {
            'Content-Type': 'application/json'
        }
    },

    timeout: 30000
});

```

O relatório HTML e o JSON serão armazenados na pasta `reports`.

### **5.3 Criar os testes de cadastro de clientes**

Crie `tests/api/users.spec.js`.

```javascript

import { test, expect } from '@playwright/test';
import fs from 'node:fs';

const customers = JSON.parse(
    fs.readFileSync(
        '../datasets/processed/customers.json',
        'utf-8'
    )
);

test.describe('API - Cadastro de clientes', () => {

    for (const customer of customers.slice(0, 10)) {

        test(`Cadastrar cliente: ${customer.nome}`, async ({ request }) => {

            const response = await request.post('/usuarios', {
                data: customer
            });

            const body = await response.json();

            expect(response.status()).toBe(201);
            expect(body.message).toBe('Cadastro realizado com sucesso');
            expect(body._id).toBeTruthy();

        });
    }
});

```

Aqui estamos utilizando os primeiros dez clientes do dataset para executar os testes.

Isso permite controlar a quantidade de requisições durante a execução.

### **5.4 Criar os testes de cadastro de produtos**

Crie `tests/api/products.spec.js`.

Para cadastrar produtos, primeiro precisamos autenticar um usuário administrador e utilizar o token retornado pela API.

```javascript

import { test, expect } from '@playwright/test';
import fs from 'node:fs';

const products = JSON.parse(
    fs.readFileSync(
        '../datasets/processed/products.json',
        'utf-8'
    )
);

test.describe('API - Cadastro de produtos', () => {

    let token;

    test.beforeAll(async ({ request }) => {

        const userResponse = await request.post('/usuarios', {
            data: {
                nome: 'Administrador QA',
                email: `admin_${Date.now()}@qa.com.br`,
                password: 'Teste@123',
                administrador: 'true'
            }
        });

        expect(userResponse.status()).toBe(201);

        const loginResponse = await request.post('/login', {
            data: {
                email: (await userResponse.json())._id
                    ? `admin_${Date.now()}@qa.com.br`
                    : '',
                password: 'Teste@123'
            }
        });

        expect(loginResponse.status()).toBe(200);

        token = (await loginResponse.json()).authorization;

    });

    for (const product of products.slice(0, 10)) {

        test(`Cadastrar produto: ${product.nome}`, async ({ request }) => {

            const response = await request.post('/produtos', {

                headers: {
                    Authorization: token
                },

                data: {
                    ...product,
                    nome: `${product.nome} QA ${Date.now()}`
                }
            });

            const body = await response.json();

            expect(response.status()).toBe(201);
            expect(body.message).toBe('Cadastro realizado com sucesso');

        });
    }
});

```

**Atenção: correção necessária no fluxo de autenticação acima.** O e-mail precisa ser preservado antes do cadastro, pois o timestamp gerado no login deve ser exatamente o mesmo utilizado na criação do usuário. A versão correta desse trecho é:

```javascript
const email = `admin_${Date.now()}@qa.com.br`;

const userResponse = await request.post('/usuarios', {
    data: {
        nome: 'Administrador QA',
        email,
        password: 'Teste@123',
        administrador: 'true'
    }
});

expect(userResponse.status()).toBe(201);

const loginResponse = await request.post('/login', {
    data: {
        email,
        password: 'Teste@123'
    }
});

expect(loginResponse.status()).toBe(200);
token = (await loginResponse.json()).authorization;
```

### **5.5 Quais cenários testar?**

Além do cadastro positivo, recomendo desenvolver os seguintes cenários:

| ID      | Cenário                              | Resultado esperado |
| ------- | ------------------------------------ | ------------------ |
| API-001 | Cadastrar cliente válido             | HTTP 201           |
| API-002 | Cadastrar e-mail duplicado           | HTTP 400           |
| API-003 | Cadastrar cliente sem nome           | HTTP 400           |
| API-004 | Consultar cliente cadastrado         | HTTP 200           |
| API-005 | Cadastrar produto válido             | HTTP 201           |
| API-006 | Cadastrar produto sem autenticação   | HTTP 401           |
| API-007 | Cadastrar produto com preço inválido | HTTP 400           |
| API-008 | Consultar produtos                   | HTTP 200           |

Esses cenários permitem trabalhar com testes positivos, negativos, validações e autenticação.

## **6. Etapa 4 – Executar os testes de API**

Antes de executar, precisamos corrigir um detalhe importante de organização: cada teste de produto deve criar seu próprio usuário administrador e autenticar esse usuário.

Assim, não dependemos de dados compartilhados entre testes.

Uma versão mais segura do teste de produtos é:

```javascript

import { test, expect } from '@playwright/test';
import fs from 'node:fs';

const products = JSON.parse(
    fs.readFileSync(
        '../datasets/processed/products.json',
        'utf-8'
    )
);

test.describe('API - Cadastro de produtos', () => {

    for (const product of products.slice(0, 10)) {

        test(`Cadastrar produto: ${product.nome}`, async ({ request }) => {

            // Criar usuário administrador
            const email = `admin_${Date.now()}@qa.com.br`;

            const userResponse = await request.post('/usuarios', {
                data: {
                    nome: 'Administrador QA',
                    email,
                    password: 'Teste@123',
                    administrador: 'true'
                }
            });

            expect(userResponse.status()).toBe(201);

            // Realizar login
            const loginResponse = await request.post('/login', {
                data: {
                    email,
                    password: 'Teste@123'
                }
            });

            expect(loginResponse.status()).toBe(200);

            const loginBody = await loginResponse.json();
            const token = loginBody.authorization;

            expect(token).toBeTruthy();

            // Cadastrar produto
            const response = await request.post('/produtos', {
                headers: {
                    Authorization: token
                },
                data: {
                    ...product,
                    nome: `${product.nome} QA ${Date.now()}`
                }
            });

            const body = await response.json();

            expect(response.status()).toBe(201);
            expect(body.message).toBe(
                'Cadastro realizado com sucesso'
            );
        });
    }
});

```

### **6.1 Executar os testes**

Na pasta `playwright`:

```bash
npm run test:api
```

Para executar somente os testes de usuários:

```bash
npx playwright test tests/api/users.spec.js
```

Para executar somente os testes de produtos:

```bash
npx playwright test tests/api/products.spec.js
```

### **6.2 O que estamos validando?**

Neste momento, o fluxo está fazendo o seguinte:

1. Lê os dados gerados pelo Python.
2. Seleciona os registros para teste.
3. Cria usuários na API.
4. Autentica os usuários.
5. Obtém o token de autorização.
6. Cadastra produtos.
7. Valida o status HTTP.
8. Valida as mensagens retornadas pela aplicação.

Isso já representa uma integração entre engenharia de dados e automação de testes.

## **7. Etapa 5 – Executar testes E2E com Playwright**

Agora vamos utilizar os mesmos dados para validar o comportamento da interface.

O frontend do ServeRest simula um e-commerce.

[Building a Robust CI/CD Pipeline for Multi-Browser Cypress Testing with GitHub Actions | by Clark Ewerton | Medium](https://images.openai.com/static-rsc-4/UFu-w9WcZa9Xc964sosU1xYcYJw5g7TtpNRuHTonZ9iVQas2jWaOP579VoNAnB7b8LPv8gNIqX8BcUz6pV09eAKP1RZIX00DzsJiz80lNmL7UA4SxoGEwGJTi5K0jeyIuqtdKpdvwu6-0fgTCGVla1BgnXrF1J_466jfs4xhe4E?purpose=inline)

Endereço: [Abrir o frontend do ServeRest](https://front.serverest.dev).

### **Cenários E2E recomendados**

| ID      | Cenário            | Validação                  |
| ------- | ------------------ | -------------------------- |
| E2E-001 | Acessar aplicação  | Página carregada           |
| E2E-002 | Realizar login     | Redirecionamento para home |
| E2E-003 | Cadastrar usuário  | Mensagem de sucesso        |
| E2E-004 | Consultar produtos | Produtos apresentados      |
| E2E-005 | Cadastrar produto  | Produto cadastrado         |
| E2E-006 | Pesquisar produto  | Produto localizado         |

Uma recomendação: não tente cadastrar centenas de produtos pela interface. Utilize a API para preparar os dados e reserve a automação E2E para validar os fluxos principais do usuário.

Isso deixa a execução mais rápida e reduz a instabilidade dos testes.

## **8. Etapa 6 – Relatórios de QA**

Esta etapa é muito importante porque não queremos apenas executar testes: precisamos transformar os resultados em informações úteis para análise da qualidade.

O Playwright permite gerar relatórios HTML e JSON.

### **8.1 Relatório HTML**

Execute:

```bash
npm run test:api
```

Depois:

```bash
npm run report
```

O Playwright abrirá o relatório HTML com informações como:

- Total de testes executados.
- Testes aprovados.
- Testes reprovados.
- Testes ignorados.
- Tempo de execução.
- Detalhes das falhas.

[Trace viewer | Playwright](https://images.openai.com/static-rsc-4/NboR4rCATXgbRkpzPaBfEEoWGt2_njMV_uNbFAXs6P7AJ71soQO9dg_JJxHofmiDK1GT_sGH9bAKwlRV5VP-i9eeSFpHIuaEokx0w-ku7W4UJQmxNeoNUm4r0dJxb3fxhNGv2kfeL-ezIBmh0IQ7txBxLmndgBgHO_ZINqpkFjc?purpose=inline)

[playwright.dev](https://playwright.dev/docs/trace-viewer-intro?utm_source=chatgpt.com)

### **8.2 Relatório JSON**

Também teremos o arquivo:

```plaintext
reports/results.json
```

Ele poderá ser utilizado para criar um segundo relatório, utilizando Python.

Por exemplo, crie `python/generate_report.py`:

```python

import json
from pathlib import Path
from datetime import datetime

BASE_DIR = Path(__file__).resolve().parents[1]

INPUT = BASE_DIR / "reports" / "results.json"
OUTPUT = BASE_DIR / "reports" / "qa_summary.json"

with open(INPUT, encoding="utf-8") as file:
    report = json.load(file)


def count_tests(suites):
    results = {
        "passed": 0,
        "failed": 0,
        "skipped": 0,
        "timedOut": 0,
        "other": 0
    }

    def visit(suite):
        for spec in suite.get("specs", []):
            for test in spec.get("tests", []):
                for result in test.get("results", []):
                    status = result.get("status", "other")

                    if status in results:
                        results[status] += 1
                    else:
                        results["other"] += 1

        for child in suite.get("suites", []):
            visit(child)

    for suite in suites:
        visit(suite)

    return results


summary = count_tests(report.get("suites", []))

total = sum(summary.values())

passed = summary["passed"]
failed = summary["failed"]

success_rate = (
    round((passed / total) * 100, 2)
    if total else 0
)

result = {
    "execution_date": datetime.now().isoformat(),
    "total_tests": total,
    "passed": passed,
    "failed": failed,
    "skipped": summary["skipped"],
    "timed_out": summary["timedOut"],
    "other": summary["other"],
    "success_rate": success_rate,
    "status": "APPROVED" if total > 0 and failed == 0
              else "REPROVED"
}

OUTPUT.parent.mkdir(parents=True, exist_ok=True)

with open(OUTPUT, "w", encoding="utf-8") as file:
    json.dump(result, file, indent=4, ensure_ascii=False)

print(json.dumps(result, indent=4, ensure_ascii=False))

```

Execute:

```bash
python python/generate_report.py
```

Exemplo de resultado:

```json
{
    "total_tests": 20,
    "passed": 18,
    "failed": 2,
    "skipped": 0,
    "timed_out": 0,
    "other": 0,
    "success_rate": 90.0,
    "status": "REPROVED"
}
```

Os valores são ilustrativos.

**Atenção:** o cálculo acima considera o status das tentativas individuais. Em uma execução com retries, é recomendável consolidar o resultado final de cada teste, para não contabilizar tentativas repetidas como testes independentes.

### **8.3 Indicadores que recomendo acompanhar**

| Indicador         | Objetivo                                         |
| ----------------- | ------------------------------------------------ |
| Total de testes   | Volume executado                                 |
| Pass rate         | Percentual aprovado                              |
| Fail rate         | Percentual reprovado                             |
| Tempo de execução | Duração da suíte                                 |
| Taxa de timeout   | Identificar instabilidade                        |
| Erros HTTP 4xx    | Identificar problemas de requisição ou validação |
| Erros HTTP 5xx    | Identificar falhas no servidor                   |

Também é interessante relacionar cada falha ao seu cenário, endpoint, status HTTP, mensagem de erro e evidência.

## **9. Etapa 7 – Automatizar tudo com GitHub Actions**

O próximo passo é integrar o projeto ao CI/CD.

A ideia é que, sempre que alguém enviar alterações para o GitHub, o pipeline execute os testes automaticamente.

Crie:

```plaintext
.github/workflows/qa-pipeline.yml
```

Exemplo:

```yaml

name: Kaggle QA Automation

on:
  push:
    branches: [main]

  pull_request:
    branches: [main]

  workflow_dispatch:

jobs:
  qa-tests:

    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.12'

      - name: Install Python dependencies
        run: |
          pip install -r python/requirements.txt

      - name: Process datasets
        run: |
          python python/process_data.py

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 'lts/*'

      - name: Install Playwright
        working-directory: playwright
        run: |
          npm install
          npx playwright install --with-deps

      - name: Execute API tests
        working-directory: playwright
        run: |
          npm run test:api

      - name: Generate QA summary
        if: always()
        run: |
          python python/generate_report.py

      - name: Upload reports
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: qa-reports
          path: reports/

```

Para esse pipeline funcionar em uma execução real, os datasets precisam estar disponíveis no repositório ou ser baixados durante o workflow. Também é necessário garantir que a massa seja reproduzível e que o ambiente de testes esteja disponível.

**Importante:** como o cadastro gera dados persistentes no ServeRest, será necessário controlar a limpeza dos registros ou utilizar dados únicos em cada execução.

## **10. Resultado final: o que teremos construído?**

## **Projeto Kaggle QA Automation**

Pipeline completo

**Datasets**

# **2**

Produtos e clientes

**Linguagens**

# **2**

Python e JavaScript

**Automação**

# **API + E2E**

Playwright

**Relatórios**

# **HTML + JSON**

Resultados e indicadores

**Entregáveis do projeto:**

- Bases de dados originais.
- Scripts Python de preparação.
- Massas de testes em JSON.
- Testes automatizados de API.
- Testes automatizados E2E.
- Relatórios de execução.
- Pipeline CI/CD.
- Documentação no GitHub.

## **11. Plano de execução recomendado**

Para não tentar desenvolver tudo de uma vez, sugiro dividir o projeto em cinco fases:

| Fase | Atividade                      | Entrega                       |
| ---- | ------------------------------ | ----------------------------- |
| 1    | Baixar datasets do Kaggle      | CSVs originais                |
| 2    | Tratar dados com Python        | JSON de testes                |
| 3    | Automatizar APIs               | Testes de usuários e produtos |
| 4    | Automatizar interface          | Testes E2E                    |
| 5    | Gerar relatórios e integrar CI | Pipeline completo             |

## **12. Evolução futura: incluir testes de performance com k6**

Existe uma oportunidade interessante de ampliar esse projeto.

Como você já trabalha com k6, podemos aproveitar os mesmos dados gerados pelo Python para alimentar testes de performance.

## **Pipeline evolutivo de QA**

**Kaggle**

Dados de produtos e clientes

**Python**

Preparação e geração das massas

**Playwright**

API e E2E

**k6**

Performance

**Validação**

Dados e banco

**Central de Relatórios de QA**

Resultados funcionais, performance e qualidade

Com isso, você terá um laboratório de QA que reúne testes funcionais, testes de API, testes E2E, testes de performance e análise de resultados.

**Minha sugestão:** comece pela integração Kaggle + Python + ServeRest + Playwright. Depois que essa primeira versão estiver funcionando, integre o k6.

Esse projeto tem potencial para se tornar um excelente projeto de portfólio e também um conteúdo prático para o Hora do QA.

Para as referências técnicas, consulte:

- [Documentação oficial da API do Kaggle](https://www.kaggle.com/docs/api?utm_source=chatgpt.com).
- [Tutorial de download de datasets do Kaggle](https://github.com/Kaggle/kaggle-cli/blob/main/docs/tutorials.md?utm_source=chatgpt.com).
- [Documentação de testes de API do Playwright](https://playwright.dev/docs/api-testing?utm_source=chatgpt.com).
- [Documentação de relatórios do Playwright](https://playwright.dev/docs/test-reporters?utm_source=chatgpt.com).