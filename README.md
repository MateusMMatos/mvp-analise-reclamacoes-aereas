# MVP: reclamações contra companhias aéreas no Consumidor.gov.br em 2025

Projeto final (MVP) da Sprint 4, Análise de Dados e Boas Práticas, da Pós-Graduação em Ciência de
Dados e Analytics. Trabalho individual.

O trabalho é uma análise exploratória, seguida do pré-processamento dos dados, das reclamações que
passageiros registraram contra companhias aéreas no Consumidor.gov.br ao longo de 2025. Os dados são
publicados pela Agência Nacional de Aviação Civil (ANAC) em seu portal de dados abertos.

Situação: em desenvolvimento. O notebook com a análise será acrescentado a este repositório.

## Dados

| Item | Descrição |
|---|---|
| Arquivo | `dados/dadosconsumidor2025.zip` |
| Conteúdo | `dadosconsumidor2025.csv`, como publicado pela ANAC, sem alteração. O arquivo foi apenas compactado, de 41,9 MB para 3,1 MB |
| Tamanho | 103.340 reclamações (linhas) e 28 colunas |
| Período | Reclamações abertas de 01/01/2025 a 31/12/2025 |
| Versão | Arquivo com a marca "Atualizado em: 2026-11-01", baixado em 17/12/2026 |
| Fonte | ANAC, conjunto [Dados do consumidor.gov](https://www.anac.gov.br/acesso-a-informacao/dados-abertos/areas-de-atuacao/voos-e-operacoes-aereas/dados-do-consumidor-gov) |
| Licença | Creative Commons Attribution, conforme a [ficha do conjunto](https://dados.gov.br/dados/conjuntos-dados/voos-e-operacoes-aereas-dados-do-consumidor-gov) no Portal Brasileiro de Dados Abertos |
| SHA-256 do CSV | `3fe5ab1cd39659954da1761ccddec8a49f22015e1a2ba993ed3e3a5d06b4b416` |

O notebook lê esse arquivo pelo endereço público do repositório, sem login, senha ou arquivo local:

```
https://raw.githubusercontent.com/MateusMMatos/mvp-analise-reclamacoes-aereas/main/dados/dadosconsumidor2025.zip
```

## Autor

Mateus Medeiros Matos
