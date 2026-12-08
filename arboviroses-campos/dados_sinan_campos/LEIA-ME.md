# Dados locais — Subsecretaria de Vigilância Epidemiológica de Campos

Esta pasta concentra os arquivos brutos fornecidos pela **Subsecretaria de
Vigilância Epidemiológica de Campos dos Goytacazes** e os produtos gerados pelo
pipeline descritivo de dengue.

## Arquivos esperados

| Arquivo | Origem | Versionado? |
|---|---|---|
| `DENGUE2020.xlsx` … `DENGUE2025.xlsx` | Subsecretaria de Vigilância Epidemiológica de Campos | **Não** (ignorado pelo `.gitignore`) |
| `outputs/figuras/` | Gerado por `pipeline_dengue_sinan.R` | **Não** |
| `outputs/tabelas/` | Gerado por `pipeline_dengue_sinan.R` | **Não** |
| `outputs/relatorios/` | Gerado por `pipeline_dengue_sinan.R` | **Não** |
| `pipeline_dengue_sinan.R` | Código do pipeline | Sim |

> **Privacidade:** as planilhas contêm registros individuais de notificação.
> Elas **não devem ser publicadas** no GitHub nem enviadas no deploy do app
> (ver `scripts/deploy.R` e `scripts/06_export_app.R`). O app publicado lê
> apenas os caches agregados em `data/cache_app/`.

## Como usar

1. Coloque as planilhas `DENGUEYYYY.xlsx` nesta pasta (mesmo nível do
   `pipeline_dengue_sinan.R`).
2. Rode o pipeline a partir desta pasta ou de qualquer diretório:

   ```bash
   Rscript dados_sinan_campos/pipeline_dengue_sinan.R
   ```

   O caminho do diretório de dados é detectado automaticamente a partir da
   localização do próprio script (`DIR_DADOS`), sem caminho absoluto fixo.
3. Para atualizar o app com os resultados, rode os scripts de exportação a
   partir da raiz do projeto (`arboviroses-campos/`):

   ```bash
   Rscript scripts/07_risco.R
   Rscript scripts/06_export_app.R
   ```
