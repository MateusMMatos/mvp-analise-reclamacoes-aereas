# MVP: reclamações contra companhias aéreas no Consumidor.gov.br em 2025

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MateusMMatos/mvp-analise-reclamacoes-aereas/blob/main/notebook.ipynb)

Projeto final (MVP) da Sprint 4, Análise de Dados e Boas Práticas, da Pós-Graduação em Ciência de
Dados e Analytics. Trabalho individual.

O trabalho faz a análise exploratória e o pré-processamento das 103.340 reclamações que consumidores
registraram contra companhias aéreas no Consumidor.gov.br ao longo de 2025. Os dados são publicados
pela Agência Nacional de Aviação Civil (ANAC) em seu portal de dados abertos. Não há treinamento de
modelo: o trabalho termina com os dados preparados e com as perguntas respondidas.

Todo o trabalho está em um único arquivo, [`notebook.ipynb`](notebook.ipynb), que reúne o código, os
resultados, as interpretações, as decisões e as limitações.

## Perguntas

No Consumidor.gov.br, a empresa tem até 10 dias para responder à reclamação, e depois o consumidor
pode dar uma nota de 1 a 5 ao atendimento. O trabalho examina o tempo de resposta e essa nota:

| | Pergunta |
|---|---|
| H1 | Reclamações respondidas em menos dias recebem notas maiores do consumidor? |
| H2 | O tempo de resposta muda conforme o tipo de problema reclamado? |

O objetivo é descritivo. As relações encontradas são associações observadas nestes registros, e não
relações de causa e efeito.

## Dados

| Item | Descrição |
|---|---|
| Arquivo | `dados/dadosconsumidor2025.zip` |
| Conteúdo | `dadosconsumidor2025.csv`, como publicado pela ANAC, sem alteração. O arquivo foi apenas compactado, de 41,9 MB para 3,1 MB |
| Tamanho | 103.340 reclamações (linhas) e 28 colunas |
| Unidade de observação | Cada linha é uma reclamação aberta em 2025 por um consumidor contra uma empresa aérea, já finalizada |
| Período | Reclamações abertas de 01/01/2025 a 31/12/2025 |
| Versão | Arquivo com a marca "Atualizado em: 2026-11-01", baixado em 17/12/2026 |
| Fonte | ANAC, conjunto [Dados do consumidor.gov](https://www.anac.gov.br/acesso-a-informacao/dados-abertos/areas-de-atuacao/voos-e-operacoes-aereas/dados-do-consumidor-gov) |
| Dicionário | [Metadados do conjunto](https://www.anac.gov.br/acesso-a-informacao/dados-abertos/areas-de-atuacao/voos-e-operacoes-aereas/dados-do-consumidor-gov/52-dados-do-consumidor-gov), da ANAC. A seção 2.2 do notebook traz o dicionário das 28 colunas |
| Condições de uso | Dados abertos do Poder Executivo federal, de livre utilização (Decreto nº 8.777/2016, art. 4º). Licença Creative Commons Attribution, conforme a [ficha do conjunto](https://dados.gov.br/dados/conjuntos-dados/voos-e-operacoes-aereas-dados-do-consumidor-gov) no Portal Brasileiro de Dados Abertos |
| Dados pessoais | O arquivo não traz nome, documento nem o texto da reclamação |
| SHA-256 do CSV | `3fe5ab1cd39659954da1761ccddec8a49f22015e1a2ba993ed3e3a5d06b4b416` |

O notebook lê esse arquivo pelo endereço público do repositório, sem login, senha ou arquivo local:

```
https://raw.githubusercontent.com/MateusMMatos/mvp-analise-reclamacoes-aereas/main/dados/dadosconsumidor2025.zip
```

O repositório redistribui somente o arquivo original da ANAC. Todo o tratamento acontece no notebook
e é refeito a cada execução.

## Como executar

1. Abrir o notebook no Google Colab pelo botão no topo desta página, ou por
   [este endereço](https://colab.research.google.com/github/MateusMMatos/mvp-analise-reclamacoes-aereas/blob/main/notebook.ipynb).
2. No menu, escolher **Ambiente de execução > Executar tudo**.

Não é preciso instalar bibliotecas, enviar arquivos nem informar credenciais. O notebook usa pandas,
Matplotlib e seaborn, que já vêm instalados no Colab, e registra na seção 3 as versões em uso. Não
há operações aleatórias, e por isso os resultados são os mesmos em toda execução.

O notebook foi executado do início ao fim no Google Colab em 19/12/2026, com Python 3.13.18,
pandas 2.2.3, Matplotlib 3.10.0 e seaborn 0.13.2. O código também foi testado fora do Colab, com
pandas 2.3.3 e com pandas 3.1.2 (Python 3.14.4, Matplotlib 3.11.2 e seaborn 0.13.2), e os números
coincidem nas três execuções. As saídas gravadas no notebook, inclusive as versões impressas na
seção 3, são as da execução com pandas 2.3.3.

## Estrutura do notebook

| Seção | Conteúdo |
|---|---|
| 1. Problema e perguntas | Contexto, relevância, unidade de observação, objetivo, H1 e H2, e o que os dados não permitem concluir |
| 2. Fonte e significado dos dados | Proveniência, versão, condições de uso e dicionário das variáveis |
| 3. Ambiente e carregamento | Versões das bibliotecas e leitura dos dados pelo endereço *raw* do GitHub |
| 4. Análise exploratória | Dimensões, tipos, ausências, linhas repetidas, inconsistências, valores extremos e erros de registro; estatísticas descritivas; sete figuras, cada uma seguida de achado, evidência e limite; três conferências do resultado principal de H1 |
| 5. Pré-processamento e decisões | Plano de preparação, decisões D1 a D3 com alternativas executadas e medidas, e estado final dos dados |
| 6. Respostas e conclusão | Respostas a H1 e H2, incertezas, limitações, próximos passos, referências e declaração de uso de IA |
| 7. Checklist de entrega | Localização de cada item exigido |

## Principais resultados

**Qualidade dos dados.** O diagnóstico encontrou quatro pontos que pediam decisão:

- 312 reclamações têm tempo de resposta impossível (219 negativos e 93 de 34 dias ou mais). Nessas
  linhas, as datas foram gravadas com o dia e o mês trocados.
- A nota do consumidor falta em 49,63% das reclamações, porque avaliar é opcional.
- Três colunas de categoria têm espaços sobrando. Um filtro pelo texto exato de uma das categorias
  devolve zero linhas, sem erro.
- 36 reclamações estão sem o grupo de problema.

**Decisões de preparação.**

| Decisão | Problema | Alternativas medidas | Escolha |
|---|---|---|---|
| D1 | Tempos de resposta impossíveis | Manter, tratar como ausentes ou corrigir | Corrigir, relendo as datas com o dia e o mês na ordem em que foram gravados. Os 312 tempos passam a ficar entre 0 e 10 dias |
| D2 | Notas ausentes | Manter, preencher com a mediana, preencher com a média ou excluir as linhas | Manter ausentes, porque não há nota a recuperar. Preencher criaria 51 mil avaliações que não aconteceram, e o resultado de H1 passaria a depender do valor escolhido: a correlação entre tempo e nota, de -0,12 sem preencher, iria para -0,03 com a mediana e para -0,11 com a média |
| D3 | Espaços nos textos e grupo de problema ausente | Manter ou padronizar os textos; manter o grupo ausente, preencher com o mais frequente ou recuperar | Padronizar os textos e recuperar o grupo a partir do problema, o que foi possível em 34 das 36 reclamações |

**Respostas.**

- **H1: sim, dentro de cada uma das três maiores empresas, como associação fraca** (correlação de
  Spearman de -0,14 a -0,22). Na Azul, na Gol e na Latam, a parcela de nota 5 diminui conforme a
  resposta demora mais: de 81,28% para 55,54% na Azul, de 78,12% para 42,01% na Gol e de 66,69% para
  34,73% na Latam. No conjunto das empresas, a leitura da relação fica distorcida, porque a queda
  que aparece no dia 9 vem, em grande parte, da troca das empresas que respondem em cada dia, e não
  da demora. A relação acompanha o desfecho declarado pelo consumidor: a parcela de reclamações
  dadas como resolvidas cai com os dias quase tanto quanto a de nota 5.
- **H2: muda pouco.** O tempo médio de resposta varia cerca de 1 dia entre o grupo de problema mais
  rápido e o mais lento (de 5,09 a 6,15 dias). As diferenças entre os grupos de problema explicam
  1,98% da variação do tempo de resposta. Na comparação entre empresas, a parcela explicada é de
  23,30% com quatro blocos (Azul, Latam, Gol e as demais juntas) e de 38,06% com cada empresa em
  separado.

## Limitações

- Os registros cobrem apenas quem reclamou por este canal, e não há número de passageiros ou de voos
  por empresa. O trabalho não compara a qualidade do serviço das empresas.
- H1 só pode ser examinada nas reclamações avaliadas, que são metade do total, e quem recebe a
  resposta mais tarde avalia menos.
- As 938 reclamações sem resposta não têm tempo de resposta e ficam fora das duas perguntas.
- A análise é descritiva: não há teste de hipótese nem modelo, e as conclusões valem para as
  reclamações de 2025.
- A correção dos 312 tempos se apoia na coerência do próprio arquivo, sem confirmação da ANAC.

A seção 6.2 do notebook detalha as incertezas, as limitações e os próximos passos.

## Estrutura do repositório

```
mvp-analise-reclamacoes-aereas/
├── notebook.ipynb                   # o trabalho completo: código, resultados e análise
├── dados/
│   └── dadosconsumidor2025.zip      # CSV original da ANAC, apenas compactado
└── README.md
```

## Referências

As referências completas, no padrão da ABNT, estão na seção 6.3 do notebook. As principais são:

- AGÊNCIA NACIONAL DE AVIAÇÃO CIVIL (Brasil). [Dados do consumidor.gov](https://www.anac.gov.br/acesso-a-informacao/dados-abertos/areas-de-atuacao/voos-e-operacoes-aereas/dados-do-consumidor-gov): conjunto de dados e metadados.
- BRASIL. [Decreto nº 8.777, de 11 de maio de 2016](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2016/decreto/d8777.htm). Institui a Política de Dados Abertos do Poder Executivo federal.
- BRASIL. Secretaria Nacional do Consumidor. [Conheça o Consumidor.gov.br](https://consumidor.gov.br/pages/conteudo/publico/1).

## Autor

Mateus Medeiros Matos
