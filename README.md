# IntroductionMCP

An introductory **Model Context Protocol (MCP)** server in Python, exposing tools to read and edit a small set of sample documents over the stdio transport.

[English](#english) | [Português](#português)

---

## English

### About

The [Model Context Protocol](https://modelcontextprotocol.io) (MCP) is an open standard that lets AI applications (such as Claude Desktop or Claude Code) connect to external tools and data through a common interface.

This project is a minimal, hands-on example of an MCP server built with the official Python SDK (`FastMCP`). It shows how to:

- create a server with `FastMCP`;
- register tools with the `@mcp.tool` decorator;
- describe tool parameters with `pydantic.Field`, so clients see clear descriptions for each argument;
- report errors to the client by raising exceptions;
- run the server over the **stdio** transport.

### Project structure

```text
.
├── mcp_server.py     # Server definition: sample documents and the MCP tools
├── main.py           # Entry point that starts the server over stdio
├── requirements.txt  # Python dependencies (mcp[cli])
└── README.md
```

### Available tools

| Tool | Parameters | What it does | Errors |
|------|------------|--------------|--------|
| `read_doc_contents` | `doc_id` — id of the document to read | Returns the document's content as a string. | `ValueError` if `doc_id` does not exist. |
| `edit_document` | `doc_id` — id of the document to edit<br>`old_str` — text to replace (must match exactly, including whitespace)<br>`new_str` — replacement text | Replaces `old_str` with `new_str` in the document (every occurrence) and returns a confirmation message. | `ValueError` if `doc_id` does not exist or `old_str` is not found in the document. |

### Sample documents

The server keeps these documents in memory (they are plain strings, not real files):

| Id | Content |
|----|---------|
| `deposition.md` | Testimony of Angela Smith, P.E. |
| `report.pdf` | State of a 20m condenser tower |
| `financials.docx` | Project budget and expenditures |
| `outlook.pdf` | Projected future performance of the system |
| `plan.md` | Steps for the project's implementation |
| `spec.txt` | Technical requirements for the equipment |

### Requirements

- Python 3.10 or later

### Installation

Windows (PowerShell):

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

macOS / Linux:

```bash
python3 -m venv .venv
./.venv/bin/python -m pip install -r requirements.txt
```

### Running

**With the MCP Inspector** (recommended for testing). This opens a web UI where you can list and call the tools:

```powershell
.\.venv\Scripts\mcp.exe dev mcp_server.py      # Windows
./.venv/bin/mcp dev mcp_server.py              # macOS / Linux
```

**Directly over stdio** (this is how MCP clients start the server):

```powershell
.\.venv\Scripts\python.exe main.py             # Windows
./.venv/bin/python main.py                     # macOS / Linux
```

When run directly, the server waits for MCP messages on stdin and prints nothing on its own. That is expected.

### Using it with an MCP client

**Claude Code:**

```bash
claude mcp add introduction-mcp -- <path-to-project>/.venv/Scripts/python.exe <path-to-project>/main.py
```

**Claude Desktop** (`claude_desktop_config.json`) or any client that uses the same format:

```json
{
  "mcpServers": {
    "introduction-mcp": {
      "command": "<path-to-project>/.venv/Scripts/python.exe",
      "args": ["<path-to-project>/main.py"]
    }
  }
}
```

On macOS / Linux, use `.venv/bin/python` instead of `.venv/Scripts/python.exe`.

### Example

1. Call `read_doc_contents` with `doc_id = "plan.md"`:
   ```text
   The plan outlines the steps for the project's implementation.
   ```
2. Call `edit_document` with `doc_id = "plan.md"`, `old_str = "steps"`, `new_str = "milestones"`:
   ```text
   Document plan.md updated successfully.
   ```
3. Read `plan.md` again:
   ```text
   The plan outlines the milestones for the project's implementation.
   ```

### Notes and limitations

- Documents live **in memory only**: edits are lost when the server restarts.
- `edit_document` replaces **every** occurrence of `old_str`, not just the first.
- The server log level is set to `ERROR` to keep stdio output clean.
- This project is meant for learning; it is not production-ready.

---

## Português

### Sobre

O [Model Context Protocol](https://modelcontextprotocol.io) (MCP) é um padrão aberto que permite que aplicações de IA (como o Claude Desktop ou o Claude Code) se conectem a ferramentas e dados externos por meio de uma interface comum.

Este projeto é um exemplo introdutório e prático de um servidor MCP em Python, construído com o SDK oficial (`FastMCP`) e usando transporte stdio. Ele mostra como:

- criar um servidor com `FastMCP`;
- registrar ferramentas com o decorador `@mcp.tool`;
- descrever os parâmetros das ferramentas com `pydantic.Field`, para que os clientes vejam descrições claras de cada argumento;
- informar erros ao cliente lançando exceções;
- executar o servidor sobre o transporte **stdio**.

### Estrutura do projeto

```text
.
├── mcp_server.py     # Definição do servidor: documentos de exemplo e ferramentas MCP
├── main.py           # Ponto de entrada que inicia o servidor via stdio
├── requirements.txt  # Dependências Python (mcp[cli])
└── README.md
```

### Ferramentas disponíveis

| Ferramenta | Parâmetros | O que faz | Erros |
|------------|------------|-----------|-------|
| `read_doc_contents` | `doc_id` — id do documento a ser lido | Retorna o conteúdo do documento como texto. | `ValueError` se o `doc_id` não existir. |
| `edit_document` | `doc_id` — id do documento a ser editado<br>`old_str` — texto a substituir (deve coincidir exatamente, incluindo espaços)<br>`new_str` — novo texto | Substitui `old_str` por `new_str` no documento (todas as ocorrências) e retorna uma mensagem de confirmação. | `ValueError` se o `doc_id` não existir ou se `old_str` não for encontrado no documento. |

### Documentos de exemplo

O servidor mantém estes documentos em memória (são apenas textos, não arquivos reais):

| Id | Conteúdo |
|----|----------|
| `deposition.md` | Depoimento de Angela Smith, P.E. |
| `report.pdf` | Estado de uma torre de condensação de 20 m |
| `financials.docx` | Orçamento e despesas do projeto |
| `outlook.pdf` | Desempenho futuro projetado do sistema |
| `plan.md` | Etapas para a implementação do projeto |
| `spec.txt` | Requisitos técnicos do equipamento |

### Requisitos

- Python 3.10 ou superior

### Instalação

Windows (PowerShell) — crie um ambiente virtual e instale as dependências:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

macOS / Linux:

```bash
python3 -m venv .venv
./.venv/bin/python -m pip install -r requirements.txt
```

### Execução

**Com o MCP Inspector** (recomendado para testes). O comando abre uma interface web onde é possível listar e chamar as ferramentas `read_doc_contents` e `edit_document`:

```powershell
.\.venv\Scripts\mcp.exe dev mcp_server.py      # Windows
./.venv/bin/mcp dev mcp_server.py              # macOS / Linux
```

**Diretamente via stdio** (é assim que os clientes MCP iniciam o servidor):

```powershell
.\.venv\Scripts\python.exe main.py             # Windows
./.venv/bin/python main.py                     # macOS / Linux
```

Ao ser executado diretamente, o servidor aguarda mensagens MCP na entrada padrão e não imprime nada por conta própria. Isso é esperado.

### Uso com um cliente MCP

**Claude Code:**

```bash
claude mcp add introduction-mcp -- <caminho-do-projeto>/.venv/Scripts/python.exe <caminho-do-projeto>/main.py
```

**Claude Desktop** (`claude_desktop_config.json`) ou qualquer cliente que use o mesmo formato:

```json
{
  "mcpServers": {
    "introduction-mcp": {
      "command": "<caminho-do-projeto>/.venv/Scripts/python.exe",
      "args": ["<caminho-do-projeto>/main.py"]
    }
  }
}
```

No macOS / Linux, use `.venv/bin/python` em vez de `.venv/Scripts/python.exe`.

### Exemplo

1. Chame `read_doc_contents` com `doc_id = "plan.md"`:
   ```text
   The plan outlines the steps for the project's implementation.
   ```
2. Chame `edit_document` com `doc_id = "plan.md"`, `old_str = "steps"`, `new_str = "milestones"`:
   ```text
   Document plan.md updated successfully.
   ```
3. Leia `plan.md` novamente:
   ```text
   The plan outlines the milestones for the project's implementation.
   ```

### Observações e limitações

- Os documentos ficam **apenas em memória**: as edições são perdidas quando o servidor reinicia.
- `edit_document` substitui **todas** as ocorrências de `old_str`, não apenas a primeira.
- O nível de log do servidor é `ERROR`, para manter a saída stdio limpa.
- Este projeto tem fins didáticos e não está pronto para produção.
