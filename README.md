# SmartBank AI — Assistente financeiro com MCP

Projeto educacional DIO. O cliente está no aplicativo de um banco digital e pode consultar saldos, dívida, extrato, categorias e padrões de consumo em português.

## Executar
Abra `index.html` no navegador. Não há dependências. Para testar a lógica, execute `node test.js`.

## Dados e arquitetura
Etapa 1: `app.js` contém dados sintéticos locais inspirados no formato Plaid, não extraídos da API. Pergunta → regras locais → cálculo sobre contas/transações → resposta. Não há LLM ou MCP ativo no app. Valores positivos de transação são saídas; negativos são entradas. Saldo do cartão é dívida. Melhoria: conversão ilustrativa para reais (USD 1 = BRL 5, sem cotação ao vivo) e gastos por categoria.

## MCP no Windows
1. No cliente MCP/Codex, adicione um servidor Streamable HTTP com URL `https://mcp.pluggy.ai/mcp`, sem chave. Confira a conexão com `/mcp` e solicite a definição de Item com fontes.
2. Crie uma conta Plaid e obtenha Client ID e secret de Sandbox em Developers > Keys. Instale uv (`winget install --id astral-sh.uv -e`) e reabra o terminal. Use `where.exe uvx` para localizar o executável.
3. Configure um servidor STDIO no cliente MCP, comando com o caminho absoluto de uvx, argumento `mcp-server-plaid`, variáveis `PLAID_CLIENT_ID` e `PLAID_SECRET` com credenciais de Sandbox. Confira os nomes de variáveis e configuração de ambiente na documentação da versão do servidor. Nunca versione credenciais.
4. Confira as ferramentas disponíveis e solicite a criação de um Item Sandbox, leitura de contas, saldos e transações, e três padrões de gasto. Registre prints sem segredos. Essas etapas dependem de execução real na conta do usuário e ainda não foram verificadas.

## Lovable
O prompt proposto está em `PROMPT-LOVABLE.md`. O protótipo deste repositório foi implementado diretamente em HTML/CSS/JS, não exportado pelo Lovable. Caso utilize Lovable, envie o prompt no modo chat, revise o resultado e exporte para GitHub. Registre aqui os ajustes efetivamente feitos.

## Publicação
Crie um repositório público `smartbank-ai-mcp`, envie os arquivos e ative GitHub Pages em Settings > Pages > Deploy from a branch > main > /(root). Alternativamente publique pelo Lovable. 

## Evidências
Adicione prints reais das consultas MCP e da conversa no aplicativo após realizar os testes. Não inclua tokens, chaves ou senhas.

## Aplicação publicada

O SmartBank AI está disponível publicamente através do GitHub Pages.

🔗 [Acessar SmartBank AI](https://wagnxfps.github.io/smartbank-ai-mcp/)

A aplicação utiliza dados bancários fictícios e possui funcionalidades demonstrativas de consulta de saldos, transações, análise de gastos e conversão de moedas.

A integração real com MCP, Pluggy e Plaid permanece como evolução futura do projeto.
## Demonstração do aplicativo

![SmartBank AI em funcionamento](Captura%20de%20tela%202026-12-04%20203311.png)
