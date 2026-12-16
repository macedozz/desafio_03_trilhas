# Documentação — Preparação dos Relatos e Cruzamento das Bases (`desafio3.ipynb`)

Depois de deixar a base de `Vendas` limpinha e conferida, partimos para o coração do desafio: organizar os relatos do público e cruzar essas reclamações com o faturamento de cada bar e da praça de alimentação ao longo da noite.

Este documento resume, de forma direta e fácil de acompanhar, tudo o que construímos nessas duas etapas no notebook `desafio3.ipynb` e os números que validamos pelo caminho.

---

## Etapa 2 — Preparação da aba `Relatos` (Seção `3.4` do notebook)

A primeira preocupação aqui foi fazer um código que funcionasse tanto agora (usando a cópia local dos feedbacks) quanto depois, quando os dados chegarem direto da trilha de Automação na planilha compartilhada do squad.

### O que fizemos passo a passo

1. **Alinhamento ao contrato da Automação:**
   - Partimos sempre de `df_original1.copy().drop_duplicates()`, assim qualquer pessoa do squad pode reexecutar a célula quantas vezes precisar sem gerar erro ou duplicar colunas.
   - Padronizamos todos os nomes de colunas para minúsculo (`autor`, `data_hora`, `estrelas`, `local`, `tag`, `comentario`) e tiramos espaços sobrando nos textos.
   - Como a cópia local de feedback não trazia a coluna `id_relato`, fizemos uma checagem automática: se `id_relato` não existir, o código gera de `001` até `049`. Quando a base vier pronta da Automação com os IDs reais, essa etapa é ignorada automaticamente e o restante do código segue funcionando sem mudar uma linha.

2. **Extração da `hora` (col. H) e criação da `faixa_horaria` (col. I):**
   - A coluna `data_hora` vem no formato `"dd/mm/aaaa às hh:mm"` (por exemplo, `"14/11/2026 às 19:40"`). Extraímos a hora como número inteiro usando regex e classificamos cada relato nas mesmas 4 faixas horárias da base de vendas:
     - `16h - 18h` (16h até 17h59)
     - `18h - 20h` (18h até 19h59)
     - `20h - 22h` (20h até 21h59)
     - `22h - 00h` (22h até 23h59)
   - Reorganizamos a tabela na ordem exata das colunas `A` a `I` da aba `Relatos` (`id_relato` até `faixa_horaria`), fechando com shape `(49, 9)` e **zero nulos** em `hora` e `faixa_horaria`.

3. **Separação dos relatos de problema (`df_relatos_problema`):**
   - Para a análise de perda de receita, filtramos apenas os relatos ligados aos **4 pontos de venda** (`Bar Central`, `Bar Lagoa`, `Bar Palco Principal` e `Praça de Alimentação`) e às **3 tags de problema** (`Fila`, `Estoque` e `Pagamento`), deixando elogios, outros comentários e áreas sem venda (como palcos, entrada e área kids) de fora desse recorte específico — mas mantendo todos os 49 registros intactos na aba `Relatos` da planilha.

### Conferência dos resultados da Etapa 2 (`LEIA-ME`)

Todos os números bateram na risca:

- **Total de relatos no site:** `49` *(esperado: 49)*
- **Relatos de problema (`Fila`, `Estoque` ou `Pagamento`):** `39` *(esperado: 39)* — e todos os 39 aconteceram nos 4 pontos de venda.
- **Problemas por local:** Bar Central (`12`), Praça de Alimentação (`11`), Bar Palco Principal (`9`) e Bar Lagoa (`7`).
- **Problemas por motivo:** `Fila` (`14`), `Pagamento` (`13`) e `Estoque` (`12`).
- **Problemas por faixa horária:** `16h - 18h` (`0`), `18h - 20h` (`7`), `20h - 22h` (`22`) e `22h - 00h` (`10`).

---

## Etapa 3 — Cruzamento das Bases e Variação das Vendas (Seção `4` do notebook)

Com `Vendas` e `Relatos` falando a mesma língua (mesmos nomes de setores e mesmas 4 faixas horárias), juntamos tudo na tabela `df_cruzamento`, somando os dois dias de festival (`14/11` e `15/11`).

### Como montamos a tabela `Cruzamento`

1. **Grade fixa na ordem da planilha modelo:**
   - Criamos primeiro a grade exata das **16 combinações** (`4 setores × 4 faixas horárias`) na mesma sequência da aba `Cruzamento`, garantindo que a ordem das linhas nunca seja alterada.

2. **Agregação das duas bases (colunas `C` a `G`):**
   - **`valor_vendido`:** soma de `valor_numero` por setor e faixa horária (arredondada em 2 casas decimais).
   - **`transacoes_recusadas`:** soma das transações recusadas por setor e faixa.
   - **`relatos_problema`:** total de relatos de `Fila`, `Estoque` e `Pagamento` em cada combinação (preenchendo com `0` onde não houve reclamação).
   - **`relatos_estoque`:** total específico de relatos com tag `Estoque` (também com `0` onde não houve ocorrência).
   - **`media_estrelas`:** média das notas considerando todos os relatos recebidos naquele local e faixa horária (seguindo o mesmo critério do `MÉDIASES` no Google Sheets).

3. **Cálculo da variação de vendas (colunas `H` e `I`):**
   - Usamos `.groupby('setor', sort=False)['valor_vendido'].shift(1)` para puxar a `venda_faixa_anterior` dentro do **mesmo setor**. Assim, a primeira faixa (`16h - 18h`) fica corretamente vazia (sem faixa anterior).
   - Calculamos `variacao` como `(valor_vendido - venda_faixa_anterior) / venda_faixa_anterior`.

4. **Pequeno ajuste que fizemos na visualização das quedas:**
   - Ao montar a tabela filtrada apenas com as faixas de queda (`variacao < 0`), apareceu um `KeyError: 'variacao'` porque inicialmente estávamos selecionando as colunas de exibição (com `variacao_%`) antes de chamar o `.sort_values(...)`. Corrigimos invertendo a ordem: primeiro ordenamos usando `relatos_problema` e `variacao`, e só depois selecionamos as colunas formatadas para mostrar na tela.

### Conferência dos resultados da Etapa 3 (`LEIA-ME`)

Mais uma vez, 100% de aderência aos números de conferência:

- **Número de linhas no `Cruzamento`:** `16` *(esperado: 16)*
- **`Bar Central, 16h - 18h` — valor vendido:** `R$ 5.665,44` *(esperado: R$ 5.665,44)*
- **Soma total de `valor_vendido`:** `R$ 225.993,47` *(esperado: R$ 225.993,47)*
- **Soma total de `relatos_problema`:** `39` *(esperado: 39)*

### O que o cruzamento já deixou muito claro

Olhando apenas para as faixas em que as vendas **caíram** em relação ao horário anterior, um cenário já salta aos olhos:

| Setor | Faixa horária | Valor vendido | Faixa anterior | Variação | Relatos de problema | Relatos de estoque | Transações recusadas |
|---|---|---:|---:|---:|---:|---:|---:|
| **Praça de Alimentação** | **20h - 22h** | **R$ 27.538,66** | **R$ 33.803,26** | **-18,5%** | **10** | **4** | **58** |
| Bar Central | 22h - 00h | R$ 11.424,12 | R$ 17.282,04 | -33,9% | 5 | 3 | 15 |
| Bar Palco Principal | 22h - 00h | R$ 13.379,39 | R$ 16.727,56 | -20,0% | 3 | 1 | 43 |
| Praça de Alimentação | 22h - 00h | R$ 21.764,69 | R$ 27.538,66 | -21,0% | 1 | 1 | 12 |
| Bar Lagoa | 22h - 00h | R$ 12.746,16 | R$ 14.775,85 | -13,7% | 1 | 0 | 18 |

Repare como isso confirma o aviso do desafio: embora `Fila` seja a reclamação mais frequente no festival inteiro (`14` relatos), o ponto onde o volume de problemas explode junto com a queda nas vendas é a **Praça de Alimentação entre `20h - 22h`**, somando **10 relatos de problema**, **-18,5% de queda no faturamento** e **58 transações recusadas**, com `Estoque` liderando as queixas.

---

## Exportação atualizada (Seção `4.1`)

Por fim, atualizamos a célula de exportação para gravar, em uma única execução, as três abas já tratadas na planilha `Planilha_modelo_squad_tratada.xlsx`:
- **`Vendas`** (128 linhas tratadas, com a coluna `J` `valor_numero` preenchida)
- **`Relatos`** (49 relatos completos, colunas `A` a `I` no contrato do squad)
- **`Cruzamento`** (16 linhas completas, prontas para os mapas de calor e para fechar a aba `Resumo`)
