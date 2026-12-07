# OpsTrack API

[![CI](https://github.com/HexeSociety/opstrack-api/actions/workflows/ci.yml/badge.svg)](https://github.com/HexeSociety/opstrack-api/actions/workflows/ci.yml/badge.svg)

A **OpsTrack API** é uma API desenvolvida em Python com Flask para simular o gerenciamento de chamados e informações de um serviço. O projeto também utiliza ferramentas de qualidade de código para manter um padrão durante o desenvolvimento.

## 1. Pré-requisitos

Antes de começar, é necessário ter instalado:

- [Python](https://www.python.org/)
- [Git](https://git-scm.com/)
- VS Code (opcional, mas recomendado)

Para verificar se estão instalados:

```
python --version
git --version
```

## 2. Configurando o ambiente

### 1. Clone o repositório

```
git clone https://github.com/matvieira7/opstrack-api.git
```

### 2. Acesse a pasta do projeto

```
cd opstrack-api
```

### 3. Crie o ambiente virtual

No Windows:

```
python -m venv venv
```

### 4. Ative o ambiente virtual

No PowerShell:

```
venv\Scripts\Activate.ps1
```

No Prompt de Comando:

```
venv\Scripts\activate
```

### 5. Instale as dependências

```
pip install -r requirements.txt
```

### 6. Instale o pre-commit

```
pip install pre-commit
```

### 7. Instale o hook

```
pre-commit install
```

Após essa etapa, o hook estará configurado na máquina.

Para verificar se o pre-commit está instalado:

```
pre-commit --version
```

O Flake8 será executado automaticamente antes de cada commit.

## 3. Executando a aplicação

Com o ambiente virtual ativado, execute:

```
python app.py
```

A API estará disponível em:

```
http://127.0.0.1:5000
```

Abra esse endereço no navegador para testar a aplicação.

## 4. Qualidade de código

O projeto utiliza o **Flake8** para verificar problemas de estilo e possíveis erros no código Python.

Para executar o Flake8 manualmente:

```
flake8
```

Para verificar a versão instalada:

```
flake8 --version
```

### Pre-commit

O projeto utiliza o **pre-commit** para executar o Flake8 automaticamente antes de cada commit.

O fluxo funciona da seguinte forma:

```
git commit
    ↓
pre-commit
    ↓
Flake8
    ↓
┌─────────────────────┐
│ Código sem erros?   │
└─────────────────────┘
       ↓        ↓
      SIM      NÃO
       ↓        ↓
   Commit     Commit
   realizado  bloqueado
```

Se o Flake8 encontrar algum erro, o commit será bloqueado. Nesse caso, os problemas devem ser corrigidos antes de realizar o commit novamente.

## 5. Como contribuir

O projeto utiliza um fluxo de trabalho baseado em **branches, Conventional Commits e Pull Requests**.

### 1. Crie uma nova branch

A partir da `main`:

```
git checkout main
git pull origin main
git checkout -b feature/nome-da-alteracao
```

Exemplo:

```
git checkout -b feature/qualidade-codigo
```

### 2. Faça as alterações

Implemente a funcionalidade, correção ou documentação necessária.

### 3. Adicione os arquivos

```
git add .
```

### 4. Faça o commit

Utilize o padrão **Conventional Commits**:

```
git commit -m "feat: adiciona nova funcionalidade"
```

Exemplos:

```
feat: adiciona endpoint de chamados
fix: corrige resposta do endpoint
docs: atualiza README
chore: configura pre-commit
```

O pre-commit executará o Flake8 automaticamente antes de finalizar o commit.

### 5. Envie a branch para o GitHub

```
git push -u origin feature/nome-da-alteracao
```

### 6. Abra um Pull Request

Após enviar a branch para o GitHub, abra um **Pull Request** direcionando a branch de desenvolvimento para a `main`.

O fluxo de contribuição é:

```
main
  │
  └──→ feature/nova-alteracao
           │
           ├── alterações
           ├── git add
           ├── commit
           └── push
                    │
                    ↓
             Pull Request
                    │
                    ↓
                  main
```

As alterações devem ser integradas à `main` por meio de Pull Requests, evitando alterações diretas na branch principal.

## 6. Rodando os testes

O projeto utiliza o **Pytest** para executar os testes automatizados e verificar o funcionamento da aplicação.

Para instalar as dependências de desenvolvimento, incluindo as ferramentas necessárias para os testes, execute:

```
pip install -r requirements-dev.txt
```

Para executar os testes automatizados e visualizar os resultados detalhados:

```
pytest -v
```

O parâmetro `-v` exibe informações detalhadas sobre cada teste executado, facilitando a identificação de falhas.

## 7. Cobertura de testes

A equipe definiu como meta mínima **85%** de cobertura de código para o projeto.

Para verificar a cobertura e garantir que o limite mínimo seja atingido, execute:

```
pytest --cov=app --cov-fail-under=85
```

Nesse comando:

- `--cov=app`: verifica a cobertura do código da aplicação.
- `--cov-fail-under=85`: faz a execução falhar caso a cobertura seja inferior a 85%.

Essa verificação ajuda a identificar partes do código que precisam de mais testes e contribui para a qualidade e a confiabilidade da aplicação.

## 8. Integração Contínua (CI)

O projeto utiliza o **GitHub Actions** para automatizar as verificações de qualidade de código e a execução dos testes.

A configuração da esteira de integração contínua está localizada no arquivo:

```
.github/workflows/ci.yml
```

### Funcionamento da esteira

O workflow é executado automaticamente nos seguintes eventos direcionados à branch `main`:

- **Push:** quando alterações são enviadas para a branch `main`.
- **Pull Request:** quando um Pull Request tem a branch `main` como destino.

### Etapas executadas

A esteira realiza as seguintes verificações:

1. **Flake8:** verifica o estilo do código Python e identifica possíveis erros.
2. **Pytest:** executa a suíte de testes automatizados para verificar o funcionamento da aplicação.
3. **Cobertura de testes:** valida se o projeto atingiu o limite mínimo de 85% de cobertura de código.

O comando utilizado para validar a cobertura é:

```
pytest --cov=app --cov-fail-under=85
```

Se alguma das verificações configuradas falhar, a execução da esteira será sinalizada como falha no GitHub Actions.

## 9. Endpoints da API

A aplicação (`app.py`) expõe os seguintes endpoints, todos com o método `GET` e resposta em JSON:

| Endpoint    | Descrição                                      |
| ----------- | ---------------------------------------------- |
| `/`         | Informa o nome do serviço e se ele está online |
| `/status`   | Verifica a saúde da aplicação                  |
| `/tickets`  | Lista os chamados cadastrados                  |
| `/usuarios` | Lista os usuários cadastrados                  |
| `/versao`   | Retorna a versão da API                        |

### Exemplos de resposta

`GET /`

```json
{
  "servico": "OpsTrack API",
  "status": "online"
}
```

`GET /status`

```json
{
  "status": "ok"
}
```

`GET /tickets`

```json
{
  "tickets": [
    { "id": 1, "titulo": "Erro no login", "status": "aberto" },
    { "id": 2, "titulo": "Problema no sistema", "status": "em andamento" },
    { "id": 3, "titulo": "Solicitacao de acesso", "status": "fechado" }
  ]
}
```

`GET /usuarios`

```json
{
  "usuarios": [
    { "id": 1, "nome": "Ana" },
    { "id": 2, "nome": "Carlos" }
  ]
}
```

`GET /versao`

```json
{
  "versao": "1.0.0"
}
```

Os dados de chamados e usuários são fixos (simulados) e não há banco de dados no projeto.

Para testar os endpoints com a aplicação em execução:

```
curl http://127.0.0.1:5000/status
```

## 10. Executando com Docker

O projeto possui um `Dockerfile` para executar a API em um contêiner. É necessário ter o [Docker](https://www.docker.com/) instalado.

### Características da imagem

- Imagem base `python:3.12-slim`.
- Instala as dependências de `requirements.txt` e copia o `app.py` para o contêiner.
- Executa a aplicação com um usuário sem privilégios (`appuser`).
- Utiliza o **Gunicorn** como servidor da aplicação, na porta `8000`.
- Possui um `HEALTHCHECK` que consulta o endpoint `/status` a cada 30 segundos.

### 1. Construa a imagem

```
docker build -t opstrack-api .
```

### 2. Execute o contêiner

```
docker run -p 8000:8000 opstrack-api
```

A API estará disponível em:

```
http://localhost:8000
```

Ao executar com Docker, a porta é a `8000`. Ao executar com `python app.py`, a porta continua sendo a `5000`.

O arquivo `.dockerignore` define o que não é enviado ao contexto de build da imagem.

## 11. Estrutura do projeto

```
opstrack-api/
├── .github/               # Configurações do GitHub (workflow de CI)
├── tests/                 # Testes automatizados (conftest.py e test_api.py)
├── .dockerignore          # Arquivos ignorados no build da imagem Docker
├── .flake8                # Configuração do Flake8
├── .gitignore             # Arquivos ignorados pelo Git
├── .pre-commit-config.yaml # Configuração dos hooks do pre-commit
├── Dockerfile             # Imagem Docker da aplicação
├── LEIA-ME.txt            # Instruções do kit de testes automatizados
├── README.md              # Documentação do projeto
├── app.py                 # Aplicação Flask e definição dos endpoints
├── ci.yml                 # Configuração da esteira de CI
├── pytest.ini             # Configuração do Pytest
├── requirements-dev.txt   # Dependências de desenvolvimento e testes
├── requirements.txt       # Dependências da aplicação
└── utils.py               # Funções utilitárias
```

### Funções utilitárias

O arquivo `utils.py` contém a função `saudacao(nome)`, que recebe um nome e retorna a mensagem de saudação `Ola, <nome>`.

## 12. Dependências

As dependências da aplicação estão em `requirements.txt`:

| Pacote       | Versão  |
| ------------ | ------- |
| Flask        | 3.1.3   |
| Werkzeug     | 3.1.8   |
| Jinja2       | 3.1.6   |
| MarkupSafe   | 3.0.3   |
| itsdangerous | 2.2.0   |
| click        | 8.4.2   |
| blinker      | 1.9.0   |
| colorama     | 0.4.6   |
| gunicorn     | 26.2.0  |

As dependências de desenvolvimento e testes (como o Pytest) estão em `requirements-dev.txt`.
