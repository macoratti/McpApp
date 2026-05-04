# 🧠 McpApp - Servidor MCP com .NET 10

Este projeto demonstra a criação de um **MCP Server (Model Context Protocol)** utilizando .NET 10, permitindo que clientes como o Claude Code executem comandos e interajam com a aplicação via **JSON-RPC**.

---

## 🚀 Visão Geral

O **McpApp** é um servidor MCP que permite:

- ✅ Criar notas persistentes
- ✅ Listar notas salvas
- ✅ Interagir com o cliente via JSON-RPC
- ✅ Executar localmente usando `stdio` (sem HTTP)

---

## 🏗️ Arquitetura

O projeto segue uma estrutura simples inspirada em boas práticas:

```text
McpApp
├── Domain
│   └── Entities (Nota)
├── Application
│   ├── Interfaces (INotaRepository)
│   └── Services (NotaService)
├── Infrastructure
│   └── Repositories (NotaRepository - SQLite + Dapper)
├── Tools
│   └── NotaTools (expostos como ferramentas MCP)
└── Program.cs (configuração do servidor MCP)
```


---

## 🔌 Como funciona

O cliente (ex: Claude Code):

1. Lê o arquivo `.mcp.json`
2. Executa o comando:

```bash
dotnet run --project McpApp

🧩 Tools disponíveis
📝 salvar_nota

Salva uma nova nota:

{
  "method": "salvar_nota",
  "params": {
    "conteudo": "Minha primeira nota"
  }
}

📄 listar_notas

Lista todas as notas salvas:

{
  "method": "listar_notas"
}


Configuração MCP

Arquivo .mcp.json:

{
  "mcpServers": {
    "NotasMcp": {
      "type": "stdio",
      "command": "dotnet",
      "args": [
        "run",
        "--project",
        "D:\\net10\\csharp\\mcpapp\\McpApp"
      ]
    }
  }
}
