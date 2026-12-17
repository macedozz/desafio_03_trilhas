# Desafio 03 — O Mistério do Festival Ilha do Som

Investigação orientada a dados sobre a queda de receita (~25%) na operação de bares e da praça de alimentação do **Festival Ilha do Som** (São Luís — 14/11 e 15/11/2026), cruzando os registros de vendas por horário com os relatos do público para identificar a causa raiz e propor um plano de ação para a diretoria.

---

## Squad

| Integrante | Trilha |
|---|---|
| LUIS CARLOS TEIXEIRA MACEDO | Ciência de Dados |
| MARCELO ANTONIO CARVALHO FLORENTINO | Ciência de Dados |
| ANA PATRÍCIA BRAGA GARROS | Ciência de Dados |
| SAMARA SANTOS VIEGAS | Ciência de Dados |

---

## Ferramenta utilizada

- **Python** (`pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`, `openpyxl`) no notebook [desafio3.ipynb](Desafio%203%20-%20Trilhas%202026/desafio3.ipynb).

---

## Planilha do squad

- **Google Sheets (compartilhamento: "Qualquer pessoa com o link: Leitor"):** *(inserir link da planilha compartilhada aqui)*
- **Arquivo local tratado gerado pelo notebook:** [Planilha_modelo_squad_tratada.xlsx](Desafio%203%20-%20Trilhas%202026/Planilha_modelo_squad_tratada.xlsx)

---

## Como fizemos

1. **Tratamento de `Vendas`:** removemos 6 linhas duplicadas (`134` → `128` registros), padronizamos os nomes dos 4 setores, das 4 faixas horárias (`16h - 18h`, `18h - 20h`, `20h - 22h`, `22h - 00h`) e da coluna `estoque_zerado` (`Sim`/`Não`), e convertemos `valor_vendido` para número na coluna `J` (`valor_numero`). Os 6 valores nulos em `qtd_vendas` foram mantidos como `NaN` (e documentados) por possuírem faturamento real preenchido. Todos os checkpoints da aba `LEIA-ME` bateram: **R$ 225.993,47** em vendas e **339** transações recusadas.
2. **Preparação dos `Relatos`:** padronizamos os cabeçalhos para o contrato da aba `Relatos` (incluindo `id_relato`), extraímos a `hora` (col. H) e classificamos cada relato em `faixa_horaria` (col. I) a partir de `data_hora`. Filtramos os relatos de problema (`Fila`, `Estoque` e `Pagamento`) nos 4 pontos de venda, conferindo **49 relatos totais** e **39 relatos de problema**.
3. **Cruzamento e variação de vendas:** montamos a grade fixa de **16 linhas** (`4 setores × 4 faixas horárias`) somando os dois dias do festival (`14/11` e `15/11`), agregando `valor_vendido`, `transacoes_recusadas`, `relatos_problema`, `relatos_estoque` e `media_estrelas`, além da `venda_faixa_anterior` e da `variacao` percentual dentro de cada setor (`Bar Central, 16h - 18h` = **R$ 5.665,44**).
4. **Mapas de calor e análises bônus:** geramos os mapas de calor de vendas e de relatos (com contorno destacando o ponto crítico) e complementamos com mapa de média de estrelas, verificação de concentração por autor, curva de vendas ao longo da noite e análise de correlação.

---

## Mapas de calor

### Vendas por local e horário (R$)
![Mapa de vendas](Desafio%203%20-%20Trilhas%202026/imagens/mapa_vendas.png)

### Relatos de problema por local e horário
![Mapa de relatos](Desafio%203%20-%20Trilhas%202026/imagens/mapa_relatos.png)

---

## Respostas às 3 perguntas

### 1. Em qual horário e setor houve mais reclamação?
Na **Praça de Alimentação, das 20h às 22h**, com **10 dos 39** relatos de problema (25,6% de todas as queixas do festival em uma única faixa). Considerando o festival inteiro, **20h - 22h** é a faixa com mais reclamações (**22 de 39**) e o **Bar Central** é o setor com maior volume acumulado ao longo da noite (**12 de 39**).

### 2. Qual foi o principal motivo das reclamações em cada local?

| Local | Principal motivo | Relatos |
|---|---|---|
| Bar Central | **Fila** | 5 de 12 |
| Bar Lagoa | **Fila e Pagamento** *(empate)* | 3 cada, de 7 |
| Bar Palco Principal | **Pagamento** | 4 de 9 |
| Praça de Alimentação | **Estoque** | 5 de 11 |

*(No total geral do festival: **Fila** = 14, **Pagamento** = 13 e **Estoque** = 12.)*

### 3. Onde e quando as reclamações coincidem com a queda nas vendas?
Na **Praça de Alimentação, das 20h às 22h**. As vendas caíram **-18,5%** em relação à faixa anterior (`18h - 20h`), recuando de **R$ 33.803,26** para **R$ 27.538,66** (**R$ 6.264,60 a menos**), exatamente no horário em que o local concentrou **10 relatos de problema**.

O principal motivo nesse ponto crítico foi **falta de estoque** (**4 relatos**, contra 3 de Fila e 3 de Pagamento) — confirmado pelos registros operacionais da base de vendas, que apontam **estoque zerado em 8 de 8 registros** de meia hora (100% da faixa) e o maior volume de **transações recusadas** do festival (**58**). Embora `Fila` seja a reclamação mais citada no evento como um todo (14), é a ruptura de **Estoque** na Praça de Alimentação que mais puxa a perda direta de receita.

---

## Resumo (contrato de saída — aba `Resumo`, linha 2)

| Campo | Valor |
|---|---|
| `ponto_critico` | Praça de Alimentação, 20h - 22h |
| `principal_motivo` | Estoque |
| `qtd_relatos_ponto_critico` | 10 |
| `variacao_vendas` | -18,5% |
| `recomendacoes` | 1) Reforçar o estoque e estruturar reposição rápida antes das 20h na Praça de Alimentação (priorizando pratos típicos de maior saída, como arroz de cuxá e torta de camarão) e no Bar Central para o fim da noite, evitando a ruptura registrada em 100% dos horários entre 20h e 00h na Praça.<br>2) Garantir redundância de rede, link dedicado e plano de contingência para o sistema de pagamento (fichas, pulseiras, cartão e Pix) entre 20h e 22h na Praça de Alimentação e no Bar Palco Principal, que concentraram 58 e 51 transações recusadas nesse pico.<br>3) Manter 100% dos caixas abertos nos horários de pico (18h às 22h) — evitando a redução de caixas observada no Bar Central e na Praça de Alimentação — e adotar pagamento direto nas barracas ou recarga antecipada para eliminar a fila dupla e reduzir desistências. |

---

## Recomendações para a diretoria

1. **Reforçar o estoque e estruturar reposição rápida antes das 20h** na Praça de Alimentação (priorizando pratos típicos de maior saída, como arroz de cuxá e torta de camarão) e no Bar Central para o fim da noite, evitando a ruptura registrada em 100% dos horários entre 20h e 00h na Praça.
2. **Garantir redundância de rede, link dedicado e plano de contingência para o sistema de pagamento** (fichas, pulseiras, cartão e Pix) entre 20h e 22h na Praça de Alimentação e no Bar Palco Principal, que concentraram 58 e 51 transações recusadas nesse pico.
3. **Manter 100% dos caixas abertos nos horários de pico (18h às 22h)** — evitando a redução de caixas observada no Bar Central e na Praça de Alimentação — e adotar pagamento direto nas barracas ou recarga antecipada para eliminar a fila dupla e reduzir desistências.

---

## Análises Bônus

- **Concentração por autor:** todos os **49 relatos** (incluindo os **39 problemas**) vieram de **autores distintos** (máximo de 1 relato por pessoa), descartando viés de concentração.
- **Média de estrelas:** a nota da Praça de Alimentação cai de **5,00** na abertura (`16h - 18h`) para **1,60** no ponto crítico (`20h - 22h`).
- **Correlação com a queda nas vendas (`n = 12` faixas com variação):** `relatos_estoque` apresenta a correlação negativa mais forte e estatisticamente significativa (**r = -0,58**, **p < 0,05**), superando `relatos_problema` total (`r = -0,35`) e `transacoes_recusadas` (`r = -0,29`).

![Média de estrelas](Desafio%203%20-%20Trilhas%202026/imagens/mapa_estrelas.png)

![Vendas ao longo da noite](Desafio%203%20-%20Trilhas%202026/imagens/vendas_por_horario.png)

![Correlação entre reclamações e variação nas vendas](Desafio%203%20-%20Trilhas%202026/imagens/correlacao_relatos_variacao.png)
