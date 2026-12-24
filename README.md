# ⚡ Ponte Chat Gemini — Transforme o Gemini Chat em uma API OpenAI Local

> **Chega de pagar fortunas em tokens de API.** Use o poder do Gemini Chat diretamente no **Cursor**, **OpenCode**, scripts Python, agentes autônomos e qualquer ferramenta compatível com o padrão OpenAI — tudo rodando localmente na sua máquina, em tempo real e com suporte completo a **Tool Calling**.

---

## 🚀 Por que isso é um divisor de águas?

A maioria dos desenvolvedores e criadores de IA esbarra no mesmo problema: **limites rígidos e custos altos de API**. Enquanto isso, a interface web do Gemini Chat continua disponível no seu navegador.

A **Ponte Chat Gemini** resolve isso de forma definitiva, criando uma ponte bidirecional de alta performance entre o seu navegador e as suas ferramentas de desenvolvimento.

- ✅ **API 100% compatível com OpenAI** (`/v1/chat/completions`, `/v1/models`, etc.)
- ✅ **Suporte real a Tool Calling (Chamadas de Ferramenta)** — agentes conseguem ler arquivos, editar código, rodar comandos e executar fluxos completos
- ✅ **Painel de Controle na Extensão (Manifest V3)** — monitore prontidão, fila de trabalhos e status da conexão WebSocket em tempo real
- ✅ **Gerenciamento Inteligente de Conversas** — controle de estado, fila ordenada e diferenciação incremental de texto
- ✅ **Segurança e Privacidade Local** — tudo roda no seu computador, com mascaramento automático de dados sensíveis nos logs
- ✅ **Cobertura Completa de Testes** — suíte automatizada garantindo estabilidade tanto no servidor Node.js quanto na extensão

---

## 📸 Interface e Arquitetura

> *Adicione aqui os prints do painel da extensão (`extensao/painel/painel.html`) e do terminal rodando a ponte integrada ao OpenCode / Cursor.*

```text
[ Seu IDE / Agente (Cursor, OpenCode, Python) ]
                    │
         HTTP (Padrão OpenAI /v1/...)
                    ▼
[ Ponte Local (Node.js) ]  ◄──── WebSocket ────►  [ Extensão Chrome (Manifest V3) ]
                                                                │
                                                                ▼
                                                       [ Gemini Chat Web ]
```

---

## 🛠️ Para quem é essa solução?

- **Desenvolvedores** que usam **Cursor**, **OpenCode** ou outras IDEs com IA todos os dias
- **Criadores de Agentes Locais** que precisam de `tool calling` confiável sem depender de faturamento por token
- **Equipes e Freelancers** que querem acelerar automações em Python, Node.js ou fluxos de código

---

## 📦 O que está incluso na Licença Comercial?

Ao adquirir uma licença, você recebe acesso ao **código-fonte completo e atualizado**:

- Servidor local **Node.js** (`ponte/`) com fila de trabalhos, logs e protocolo WebSocket
- **Extensão Chromium (Manifest V3)** completa (`extensao/`) com painel de controle e automação do chat
- **Agente de teste em Python** (`agente_local.py`) pronto para validação
- **Documentação técnica e especificações** (`specs/`) com contratos de API e protocolos
- **Suíte de testes automatizados** (`testes/`)
- **Scripts de inicialização rápida** para Windows (`iniciar-ponte.ps1`)

---

## 💼 Como adquirir uma licença

Este é um **software proprietário** com todos os direitos reservados. O código-fonte não é gratuito nem de código aberto.

Para licenciamento individual, comercial ou parcerias:

- **GitHub:** [@decsters01](https://github.com/decsters01)
- **Contato:** Abra uma *Issue* neste repositório com o título **`[LICENÇA] Interesse em licença comercial`**

---

## 📄 Licença

Copyright © 2026 **decsters01**. Todos os direitos reservados (*All Rights Reserved*).
Nenhuma parte deste software pode ser copiada, utilizada, modificada ou distribuída sem licença comercial válida.
