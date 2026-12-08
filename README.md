<div align="center">

# 🤖 Supplier Portal Automation

**Robô em Python + Selenium que lança pagamentos de fornecedores num portal financeiro web, sozinho, linha por linha.**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-4-43B02A?logo=selenium&logoColor=white)
![Chrome](https://img.shields.io/badge/ChromeDriver-automação-4285F4?logo=googlechrome&logoColor=white)
![Status](https://img.shields.io/badge/status-em%20refatoração-orange)

</div>

---

## 📖 Sobre

No setor financeiro, pagar despesas de fornecedores num sistema web costuma ser um trabalho **repetitivo**: filtrar por data, abrir cada linha, clicar em *Pagar*, escolher a conta contábil certa, preencher a data e confirmar. Isso se repete **dezenas de vezes**.

Este projeto automatiza esse ciclo inteiro com **Selenium**. O robô faz login, navega até as despesas, filtra pelo fornecedor e pela data e percorre a tabela pagando cada item pendente. Ele **identifica sozinho a conta contábil** a partir do texto da linha.

> 🔒 Todos os dados do repositório (URLs, contas, fornecedores) são **fictícios**. As credenciais reais ficam só no `.env`, fora do controle de versão.

## ✨ Destaques

- 🔐 **Credenciais fora do código:** URL, usuário e senha vêm do `.env` (`python-dotenv`), com validação de variáveis obrigatórias.
- 🧭 **Navegação resiliente:** esperas explícitas (`WebDriverWait`), refresh automático se o login não carregar e fechamento de modais inesperados.
- 🧠 **Identificação inteligente de conta:** normaliza o texto (sem acentos, minúsculo) e compara com o mapa de contas, testando primeiro a chave **mais específica**.
- ⏭️ **Não paga duas vezes:** linhas já marcadas como *Pago* são puladas.
- 🛟 **Tolerante a falhas:** se um item der erro, o robô fecha o modal, registra no terminal e **segue para o próximo**, sem derrubar a execução inteira.
- 🧩 **Código modular:** configuração, utilitários e automação separados em `src/`.

## ⚙️ Como funciona

```mermaid
flowchart TD
    A[Login no portal] --> B[Financeiro → Movimentações → Despesas]
    B --> C[Filtra por data e fornecedor]
    C --> D{Próxima linha da tabela}
    D -->|já está paga| D
    D -->|pendente| E[Abre o menu de ações e clica em Pagar]
    E --> F{Conta contábil identificada?}
    F -->|não| G[Fecha o modal e pula] --> D
    F -->|sim| H[Preenche data de pagamento e conta]
    H --> I[Confirma o pagamento ✅] --> D
    D -->|fim da lista| J[Concluído]
```

## 🗂️ Estrutura

```
supplier-portal-automation/
├── src/
│   ├── config.py      # lê o .env, mapa de contas e fornecedores, valida a configuração
│   ├── bot.py         # criar_driver · login · ir_financeiro · pagar_despesa
│   └── utils.py       # normalize(): remove acentos e padroniza texto
├── Main.py            # arquivo legado (redireciona para o novo ponto de entrada)
├── .env.example       # modelo das variáveis de ambiente
└── requirements.txt
```

| Função | O que faz |
|---|---|
| `criar_driver()` | Abre o Chrome com espera implícita configurável |
| `login(driver, user, password)` | Preenche usuário, senha e empresa e entra no portal |
| `ir_financeiro(driver)` | Navega pelo menu até a tela de despesas |
| `pagar_despesa(driver, fornecedor, data_despesa, data_pagamento)` | Filtra e paga cada item pendente da tabela |

## 🚀 Instalação

**Pré-requisitos:** Python 3.10+ e Google Chrome (o Selenium 4 baixa o ChromeDriver sozinho).

```bash
git clone https://github.com/NoteVH/supplier-portal-automation.git
cd supplier-portal-automation
pip install -r requirements.txt
```

Copie o `.env.example` para `.env` e preencha:

```env
PORTAL_URL=http://seu-portal/default.asp
PORTAL_USER=seu_usuario
PORTAL_PASSWORD=sua_senha
IMPLICIT_WAIT=50
DEFAULT_TIMEOUT=10
```

Os mapas de **contas** e **fornecedores** ficam em `src/config.py`. Ajuste-os para o seu sistema.

## 🚧 Status

O projeto está em **refatoração**: o script original, que era um arquivo único, foi dividido nos módulos de `src/`.
Toda a lógica de automação já está pronta. O que **falta** é o novo ponto de entrada (`main.py`), que vai ligar as funções em sequência:

```python
from src.config import validate_config, PORTAL_USER, PORTAL_PASSWORD
from src.bot import criar_driver, login, ir_financeiro, pagar_despesa

validate_config()
driver = criar_driver()
login(driver, PORTAL_USER, PORTAL_PASSWORD)
ir_financeiro(driver)
pagar_despesa(driver, "<fornecedor>", "<dd/mm/aaaa>", "<dd/mm/aaaa>")
```

- [x] Configuração via `.env`
- [x] Módulos `config`, `utils` e `bot`
- [ ] `main.py` com menu para escolher fornecedor e datas
- [ ] Log das execuções em arquivo

## ⚠️ Aviso

Este robô **executa pagamentos de verdade** no sistema em que for apontado. Teste antes num ambiente de homologação ou com poucos itens, e confira os resultados.

---

<div align="center">
<sub>Feito por <a href="https://github.com/NoteVH">NoteVH</a> para tirar o trabalho repetitivo do financeiro. 🐍</sub>
</div>
