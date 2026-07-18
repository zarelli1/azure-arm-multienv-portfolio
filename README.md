# Azure ARM – Deploy Multi-Ambiente com Compliance Suíço

Templates ARM (Azure Resource Manager) escritos do zero para provisionar infraestrutura de **Storage Account** e **Virtual Network** de forma parametrizada, cobrindo três ambientes (desenvolvimento, testes e produção) a partir de um único template.

## Por que este projeto existe

A maioria dos exemplos de ARM template por aí resolve um único ambiente fixo. Aqui o objetivo foi ir um passo além: um template que se adapta ao ambiente de destino — trocando SKU de storage, nomenclatura de recursos e postura de compliance — sem duplicar código.

## Estrutura

```
.
├── template.json                  # Template inicial: 1 storage account fixo (baseline)
├── template-multambiente.json     # Template parametrizado, multi-ambiente
├── desenvolvimento-parameters.json
├── testes-parameters.json
└── producao-parameters.json
```

## Como funciona o template multi-ambiente

`template-multambiente.json` recebe três parâmetros:

| Parâmetro | Tipo | Valores aceitos | Descrição |
|---|---|---|---|
| `ambiente` | string | `desenvolvimento`, `testes`, `producao` | Define para qual ambiente o deploy é feito |
| `storageSku` | string | `Standard_LRS`, `Standard_GRS`, `Premium_LRS` | Nível de performance/redundância da storage, varia por ambiente |
| `complianceSuico` | bool | `true` / `false` | Ativa tagging e postura de compliance suíço nos recursos |

A partir desses parâmetros, o template deriva dinamicamente:

- **Nome curto do ambiente** (`dev` / `tst` / `prd`) via função `if(equals(...))` aninhada
- **Nome único da storage account**: `stg<ambiente-curto><uniqueString(resourceGroup().id)>`
- **Nome da VNet**: `vnet-<ambiente>`
- **Tags de recurso**: `ambiente` e `complianceSuico` (`sim`/`nao`) aplicadas em todos os recursos

### Recursos provisionados

- **Storage Account** — `supportsHttpsTrafficOnly: true`, `minimumTlsVersion: TLS1_2`, `accessTier: Hot`
- **Virtual Network** — address space `10.0.0.0/16`, subnet `10.0.1.0/24`

### Outputs

- `storageAccountName`
- `vnetId`

## Os três ambientes

| Ambiente | Arquivo de parâmetros | SKU da Storage | Compliance suíço |
|---|---|---|---|
| Desenvolvimento | `desenvolvimento-parameters.json` | `Standard_LRS` | Não |
| Testes | `testes-parameters.json` | `Standard_LRS` | Sim |
| Produção | `producao-parameters.json` | `Premium_LRS` | Sim |

A ideia: ambientes de menor criticidade usam SKU mais barato e sem exigência de compliance; à medida que se aproxima de produção, o SKU sobe (redundância/performance) e a exigência de compliance suíço é ativada.

## Deploy

```bash
# Login e seleção da subscription
az login
az account set --subscription "<subscription-id>"

# Criar resource group (se necessário)
az group create --name rg-portfolio-demo --location switzerlandnorth

# Deploy para o ambiente desejado
az deployment group create \
  --resource-group rg-portfolio-demo \
  --template-file template-multambiente.json \
  --parameters @producao-parameters.json
```

Troque `@producao-parameters.json` por `@desenvolvimento-parameters.json` ou `@testes-parameters.json` para os demais ambientes.

## Stack

- Azure Resource Manager (ARM) JSON templates
- Azure CLI

---
Projeto de estudo/portfólio — infraestrutura como código aplicada a um cenário multi-ambiente com requisitos regulatórios regionais (Suíça).
