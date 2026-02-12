# Desafio MBA Engenharia de Software com IA - Full Cycle

## O que é o projeto

Este projeto é um sistema de **RAG (Retrieval Augmented Generation)** para responder perguntas sobre documentos em PDF. Ele:

- **Ingere** um PDF, quebrando o texto em pedaços menores e criando embeddings vetoriais
- **Armazena** esses vetores no PostgreSQL (com extensão pgvector)
- **Busca** trechos relevantes quando você faz uma pergunta
- **Gera** respostas usando o contexto encontrado e um modelo LLM (Groq + LLaMA 3.1)

Ou seja: você faz perguntas em linguagem natural e recebe respostas baseadas apenas no conteúdo do seu documento, sem invenções.

---

## Como subir o projeto

### 1. Clonar o repositório e entrar na pasta

```bash
cd mba-ia-desafio-ingestao-busca
```

### 2. Criar e ativar o ambiente virtual (venv)

**Windows (PowerShell):**
```bash
python -m venv venv
.\venv\Scripts\Activate
```

**Linux/macOS:**
```bash
python -m venv venv
source venv/bin/activate
```

### 3. Instalar dependências

```bash
pip install -r requirements.txt
```

### 4. Subir o banco de dados com Docker Compose

O projeto usa PostgreSQL com pgvector para armazenar os vetores dos documentos.

```bash
docker compose up -d
```

Aguarde o serviço `postgres` estar saudável. O `bootstrap_vector_ext` irá criar a extensão `vector` automaticamente.

### 5. Configurar variáveis de ambiente

Copie o arquivo de exemplo e preencha as variáveis:

**Windows (PowerShell):**
```bash
copy .env.example .env
```

**Linux/macOS:**
```bash
cp .env.example .env
```

Edite o `.env` e preencha:

| Variável | Descrição | Exemplo |
|----------|-----------|---------|
| `GROQ_API_KEY` | Chave da API Groq ([groq.com](https://console.groq.com)) | `gsk_xxxx...` |
| `DATABASE_URL` | URL de conexão com o PostgreSQL | `postgresql://postgres:postgres@localhost:5432/rag` |
| `PG_VECTOR_COLLECTION_NAME` | Nome da coleção de vetores | `documentos` |
| `PDF_PATH` | Caminho absoluto ou relativo ao PDF | `document.pdf` |

Exemplo de `.env` funcionando com o Docker Compose padrão:

```env
GROQ_API_KEY=sua_chave_groq
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/rag
PG_VECTOR_COLLECTION_NAME=documentos
PDF_PATH=document.pdf
```

### 6. Rodar a ingestão (OBRIGATÓRIO primeiro)

Antes de usar o chat, é necessário processar o PDF e popular o banco de vetores:

```bash
cd src
python ingest.py
```

Isso irá:

- Carregar o PDF definido em `PDF_PATH`
- Dividir o texto em chunks
- Gerar embeddings com o modelo `all-MiniLM-L6-v2`
- Salvar os vetores no PostgreSQL

### 7. Rodar o chat

Com o banco já populado, execute:

```bash
cd src
python chat.py
```

O programa pedirá uma pergunta. Digite sua dúvida sobre o conteúdo do documento e receba a resposta baseada no contexto.

---

## Resumo da ordem de execução

1. `python -m venv venv` e ativar
2. `pip install -r requirements.txt`
3. `docker compose up -d`
4. Configurar `.env`
5. `python ingest.py` (dentro de `src/`)
6. `python chat.py` (dentro de `src/`)
