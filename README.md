# Automação fiscal e-CAC

Aplicativo local para captar documentos fiscais no e-CAC, consultar dados públicos de CNPJ, conferir arquivos SPED e gerar um relatório de documentos em texto. Esta pasta foi preparada para publicação sem credenciais, dados de clientes ou arquivos de trabalho.

## Requisitos

Windows, Python 3.11+ e Google Chrome. Para acessar o e-CAC, use certificado digital válido e procuração eletrônica dos CNPJs atendidos. WinRAR é opcional para compactação na finalização: instale `Rar.exe` no `PATH` se desejar essa etapa.

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python Master_Automacao.py
```

## Uso

1. Em **Ajustes**, escolha opcionalmente pasta temporária, pasta modelo (copypasta) e pasta padrão de clientes. As preferências locais são salvas em `%LOCALAPPDATA%\Automacao_Fiscal\config.json`.
2. Informe um cliente e crie sua pasta, ou selecione uma pasta existente. Sem pasta padrão, o aplicativo cria `CLIENTES/<nome do cliente>` ao lado do código. Se houver modelo, copia sua estrutura. O arquivo `RELATORIO_DOCUMENTOS.txt` e as subpastas `SPEDS/EFD-ICMS IPI`, `SPEDS/EFD-Contribuicoes`, `SPEDS/ECF` e `SPEDS/ECD` são criados na pasta do cliente.
   No Bloco 01, informe o CNPJ e clique em **Consultar CNPJ** para definir a data inicial. Coloque cada SPED `.txt` na subpasta correspondente e clique em **Verificar SPEDs**. O programa lê o período do registro `0000`, mostra a contagem na tela e anota cada arquivo, seu período e os faltantes em `RELATORIO_DOCUMENTOS.txt`. Sem consulta prévia, mostra arquivos e períodos encontrados, sem calcular faltantes.
3. Abra o Chrome pelo aplicativo e conclua o login no e-CAC manualmente. Só depois clique em **Iniciar**: o Selenium se conecta à sessão autenticada. Escolha no Bloco 02 um módulo de captação ou **Todos os módulos**: DCTF, DCTF-Web, PER/DCOMP, PGDAS e DARF. A interface do portal pode mudar; confira os downloads e logs após cada execução.
4. Para lote, crie localmente `LOTE CNPJ.txt` com um CNPJ por linha. O aplicativo consulta `https://open.cnpja.com/office/<cnpj>` por HTTPS, sem chave de API, usa a razão social no nome da pasta e registra abertura e histórico do Simples no relatório. Confira disponibilidade e termos da API antes de uso intensivo.
5. Coloque os arquivos a conferir em `PLANILHAS MA` dentro da pasta do cliente. **Finalizar** verifica os nomes esperados e registra presentes e ausentes no relatório. Se `Rar.exe` estiver disponível, cria arquivos compactados das subpastas de `DOCUMENTOS` e preserva os originais.

O relatório local registra dados do cliente, resultados da captação, conferência de SPED e uma lista dos arquivos da pasta com caminho relativo e tamanho. É atualizado durante a execução e na finalização. A consulta cadastral envia o CNPJ informado à API pública CNPJá. O aplicativo grava os documentos captados e os relatórios na pasta local do cliente.

## Segurança ao publicar

Mantenha lotes, modelos preenchidos e documentos de clientes em uma pasta de trabalho local. O `.gitignore` cobre os nomes e tipos comuns de dados fiscais, incluindo o progresso do lote, os relatórios gerados e os certificados. Revise `git status` e o diff antes do push, especialmente ao usar nomes de pastas personalizados.

## Limites

A automação depende da estrutura atual do e-CAC e não foi testada com uma sessão real nesta preparação. A conferência de SPED procura nomes de arquivos e registros esperados; ela não valida o conteúdo fiscal completo. Revise os resultados manualmente.

O e-CAC pode identificar e restringir sessões automatizadas. O aplicativo não contorna esse controle; faça a autenticação manual e respeite as mensagens do portal. Para integrar serviços fiscais de forma estável, avalie o catálogo oficial da API Integra Contador do Serpro e os requisitos de credenciais, certificado e procuração.
