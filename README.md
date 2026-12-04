# Análise e Filtragem de Dados de Telecomunicações — Amunorpi (R)

Pipeline de scripts em **R** (`dplyr`) para filtragem, limpeza e consolidação de dados de acessos de telefonia móvel e banda larga fixa nos municípios da **Amunorpi** e **Curitiba**.

## Arquivos principais

- `filter-curitiba-access-data.R` — Filtra dados de acesso para Curitiba.
- `fixed-broadband-access-data-filter.R` — Filtra dados de banda larga fixa.
- `mobile-access-data-filter.R` — Filtra dados de telefonia móvel por município.
- `mobile-access-data-merge.R` — Consolida os datasets filtrados de telefonia móvel.
- `merge-top4-info.R` — Consolida informações das principais operadoras (`Top4.csv`).
- `Municipios_Amunorpi.csv`, `Curitiba.csv`, `Top4.csv` — Tabelas auxiliares de referência.

## Pré-requisitos

- **R** (4.0+) com pacote `dplyr` instalado (`install.packages("dplyr")`).
- Ajustar o `setwd(...)` nos scripts para o diretório local onde estiverem os arquivos CSV brutos.
