# Painel de Operações TentosCap (TV)

`index.html` + `data.js` (gerado do Excel). Troca de tela a cada 1 min; recarrega sozinho a cada 30 min.

## Jeito simples (sem Azure, sem Python no seu PC)
No SharePoint: Compartilhar → *Qualquer pessoa com o link* (somente visualização) → copiar link. No GitHub, criar só o secret `SHAREPOINT_FILE_URL` com esse link e rodar o fluxo em Actions. O Python roda nos servidores do GitHub. Se a empresa bloquear links públicos, use o jeito oficial abaixo.

## Jeito oficial (Azure, mais seguro)
1. **Azure / Entra ID** → App registrations → New registration. Em *API permissions* → Microsoft Graph → *Application* → `Files.Read.All` (ou `Sites.Selected` só para o site) → *Grant admin consent* (precisa do TI).
2. *Certificates & secrets* → New client secret.
3. **GitHub** → Settings → Secrets and variables → Actions, criar: `AZURE_TENANT_ID`, `AZURE_CLIENT_ID`, `AZURE_CLIENT_SECRET`, `SHAREPOINT_FILE_URL` (link de compartilhamento do Excel no SharePoint).
4. Settings → Pages → Branch `main` / pasta `/ (root)`.
5. Actions → *Atualizar painel* → *Run workflow* para testar. Depois roda sozinho às 09h (dias úteis).

## Teste local
`python scripts/gerar_dados.py caminho/da/planilha.xlsx data.js` e abra `index.html`.

## Atenção
- **Não suba o `.xlsx` para o repositório** (tem nomes e CPF/CNPJ de clientes); o `.gitignore` já bloqueia. A planilha só existe temporariamente no servidor do Actions.
- Se mudarem linhas/colunas das abas `Base Diario`, `Automatic` ou `Grafico Diario`, o script falha de propósito e o painel mantém os dados do dia anterior.
