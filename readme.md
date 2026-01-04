# MCP Server (.NET)

Este repositório contém um **server .NET** configurado para ser iniciado a partir do **VS Code**.

## Como rodar o server

1. Abra o repositório no **VS Code**
2. Abra o arquivo:

    .vscode/servers.json

3. Ao abrir o arquivo, clique em **Start** exibido no próprio JSON

O VS Code executará o comando definido (`command` + `args`) e manterá o server em execução.

## Usando no GitHub Copilot Chat

Após o server estar em execução, utilize o **GitHub Copilot Chat** e faça uma solicitação relacionada a alguma **tool exposta pelo MCP Server**.  
Quando o Copilot identificar que a solicitação pode ser atendida por uma tool disponível, ele solicitará sua confirmação para utilizá-la.  
Ao confirmar, a chamada será encaminhada ao MCP Server e a resposta retornada será exibida diretamente no chat.
