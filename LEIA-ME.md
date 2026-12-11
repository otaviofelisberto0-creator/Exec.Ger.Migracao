# Conversão de Migração

## Auxiliar do analista
Baixe e abra `conversor_migracao_auxiliar.html` diretamente no Edge ou Chrome. Não use a prévia do chat. O HTML é independente e funciona sem internet. Selecione a planilha Geradas e clique em **Converter e baixar JSON**. Repita para Executadas. Use a primeira aba, cidades na coluna A, datas na primeira linha e um único mês por arquivo. O mês vem das datas, não do nome do arquivo. O conversor aceita XLSX sem senha; cada XML da aba ou de textos deve ter até 96 MB descompactados. Nenhuma planilha é enviada ao GitHub.

## Atualizar o painel
Na branch principal, substitua `index.html` e `.github/workflows/publicar-painel.yml`. O conversor também está embutido na Área do Analista; o arquivo avulso não precisa ser enviado ao repositório. O arquivo `assets/conversor-migracao-v2.js` da versão anterior não é mais utilizado.
Em **Settings > Pages**, mantenha **GitHub Actions** como fonte. Execute **Actions > Publicar painel de migracao > Run workflow** na branch principal se necessário.

## Publicar os dados
Anexe os dois JSONs do mesmo mês na mesma release normal (não pré-release). Exemplo: `Geradas-26-12.json` e `Executadas-26-12.json`. Confira a execução em Actions e abra o site publicado após o deploy. Se o fluxo automático não iniciar, use **Run workflow**. O painel só importa pares completos. A base inicial de Out/2026 continua disponível. Não publique dados sem autorização: em um site público, os JSONs e a base inicial também ficam acessíveis.
