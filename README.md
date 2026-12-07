# API Biblioteca (Django + DRF + PostgreSQL + Docker)

* **Aluno:** Guilherme Santos Rocha
* **Matrícula:** 202421329

## Links do Projeto

* **Repositório GitHub:** https://github.com/GuiRochaDev/biblioteca
* **Imagem no Docker Hub:** https://hub.docker.com/r/guirochadev10/biblioteca-web

## Como Rodar o Projeto

### 1. Clonar o repositório
```bash
git clone [https://github.com/GuiRochaDev/biblioteca.git](https://github.com/GuiRochaDev/biblioteca.git)
cd biblioteca
```

### 2. Criar o arquivo `.env`
Copie o arquivo `.env.example` para `.env` na raiz do projeto (e ajuste os valores se desejar):

```bash
# Linux / Mac / Git Bash
cp .env.example .env

# Windows (PowerShell / CMD)
copy .env.example .env
```

### 3. Subir os contêineres com Docker Compose
```bash
docker compose up --build
```

### 4. Acessar a API
Com os contêineres em execução, a API estará disponível em **`http://localhost:8000/`**:

* **Livros:** `http://localhost:8000/api/livros/`
* **Leitores:** `http://localhost:8000/api/leitores/`
* **Empréstimos:** `http://localhost:8000/api/emprestimos/`
* **Empréstimos ativos:** `http://localhost:8000/api/emprestimos/ativos/`
* **Filtro por status:** `http://localhost:8000/api/emprestimos/?status=DEVOLVIDO`
* **Painel Admin:** `http://localhost:8000/admin/`

## Baixar a Imagem do Docker Hub

```bash
docker pull guirochadev10/biblioteca-web:v1
```