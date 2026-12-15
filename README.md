
# 🎵 O Mistério do Festival Ilha do Som

**Desafio 03 · Trilha de Ciência de Dados · Python**

Análise dos registros de vendas e dos relatos do público do Festival Ilha do Som, em São Luís (MA), para investigar problemas operacionais nos pontos de alimentação e identificar períodos em que as reclamações coincidiram com quedas nas vendas.

Equipe Ohms - Matheus Macário Sousa, Ana de Kassia da Silva Soares, Maria Eduarda de Sousa do Nascimento, Tiago Cardoso Ferreira, Ruan Henrique Coelho e Dayane Baima Cruz.
---

## 📌 Contexto

O Festival Ilha do Som teve os ingressos esgotados, mas a operação dos bares e da praça de alimentação apresentou um prejuízo inesperado de aproximadamente 25%. A equipe precisava investigar três hipóteses: filas que levaram o público a desistir de comprar, falta de estoque nos horários de pico e falhas no sistema de pagamento.

A frente de Ciência de Dados ficou responsável por tratar as bases, cruzar os relatos com os registros de vendas e apresentar à diretoria o ponto crítico da operação e recomendações de melhoria. O trabalho foi integrado à frente de Automação, responsável pela coleta e organização dos relatos.

## 🎯 Objetivos

- Limpar e padronizar os registros de vendas e de feedbacks.
- Classificar os relatos por local, categoria e faixa horária.
- Relacionar o volume de reclamações ao valor vendido em cada ponto de venda e período.
- Calcular a variação das vendas em relação à faixa horária anterior.
- Identificar o ponto crítico e propor ações para futuras edições do festival.

## 🧰 Ferramentas

- **Python** — linguagem utilizada no tratamento e na análise.
- **Pandas** — leitura, limpeza, transformação e agregação dos dados.
- **Matplotlib e Seaborn** — construção dos mapas de calor.
- **Google Colab** — ambiente utilizado para executar os notebooks.
- **Excel / Google Planilhas** — armazenamento e integração das bases do squad.

## 📂 Acesso aos dados

As planilhas abaixo documentam as diferentes etapas do fluxo de dados:

| Base | Descrição | Acesso |
|---|---|---|
| Feedbacks originais | Registros originais recebidos do público | [Abrir planilha](https://docs.google.com/spreadsheets/d/1pWkdLTEMQ5S7E0IYhl9i8uQCw1tleLoLDsdsTwQcRWQ/edit?usp=sharing) |
| Relatos do festival | Base de relatos organizada para análise | [Abrir planilha](https://docs.google.com/spreadsheets/d/1zE_dm70yhBvFxXiTnVieF9HYrJIOIj4iOEN4g8t3FT0/edit?usp=sharing) |
| Relatos tratados | Relatos filtrados por categoria e ponto de venda, com faixa horária | [Abrir planilha](https://docs.google.com/spreadsheets/d/1NIpLZPQeB3OrfwQlcfk2_8F9B7UITUlz3od5MYMtLWc/edit?usp=sharing) |
| Vendas do festival | Registros operacionais e financeiros dos pontos de venda | [Abrir planilha](https://docs.google.com/spreadsheets/d/1ouh_y5-BDJ5YDf3oVWmonQNfXfT5RZcAAQsrJijFJ1Y/edit?usp=sharing) |
| Planilha final do squad | Integração dos dados, cruzamento e resumo para a diretoria | [Abrir planilha](https://docs.google.com/spreadsheets/d/1fXrpMzBaLy3MzCKrT-v9wSBgN7dS2aBDGZPWpq4LoUg/edit?usp=sharing) |

## 📓 Notebooks

Os notebooks utilizados no projeto também estão disponíveis neste repositório:

1. [Tratamento das bases de dados](notebooks/01_tratamento_das_bases.ipynb)
2. [Tratamento dos relatos](notebooks/02_tratamento_dos_relatos.ipynb)
3. [Mapas de calor e cálculo da variação das vendas](notebooks/03_mapas_de_calor_e_variacao.ipynb)

## ⚙️ Etapas da análise

### 1. Tratamento dos registros de vendas

A base inicial continha **134 registros**. Foram removidas seis linhas duplicadas, resultando em **128 registros**. Também foram padronizados os nomes dos setores e das faixas horárias e convertidos os valores de `valor_vendido`, originalmente armazenados como texto no padrão monetário brasileiro, para valores numéricos.

Após a limpeza, seis registros permaneceram sem informação em `qtd_vendas`. Esses valores não foram estimados. A comparação de desempenho apresentada neste projeto utiliza `valor_vendido`.

### 2. Preparação dos relatos

A base original continha **49 relatos**. A partir da data e hora de cada registro, foi criada a variável `faixa_horaria`, agrupando os horários em quatro intervalos: 16h–18h, 18h–20h, 20h–22h e 22h–00h.

Para o cruzamento, foram mantidos os relatos classificados como **Fila**, **Estoque** ou **Pagamento**, referentes aos quatro pontos de venda: Bar Central, Bar Lagoa, Bar Palco Principal e Praça de Alimentação. Após os filtros, a base utilizada na análise ficou com **39 relatos de problema**.

### 3. Cruzamento das bases

As vendas e os relatos foram agregados por ponto de venda e faixa horária, somando os dois dias do festival (14 e 15 de novembro de 2026). O resultado reúne **16 combinações**: quatro pontos de venda multiplicados por quatro faixas horárias.

### 4. Mapas de calor

Foram elaborados dois mapas de calor para facilitar a comparação dos indicadores:

- **Vendas (R$):** valor vendido por ponto de venda e faixa horária.
- **Relatos de problema:** quantidade de relatos classificados como Fila, Estoque ou Pagamento nos mesmos locais e períodos.

![Mapas de calor de vendas e relatos de problema](imagens/mapas_de_calor.png)

*Os mapas consolidam os dados dos dois dias do festival.*

### 5. Variação das vendas

A variação percentual foi calculada comparando o valor vendido em cada faixa com o valor da faixa imediatamente anterior, no mesmo ponto de venda:

\[
\text{Variação (\%)} = \left(\frac{\text{Venda atual}}{\text{Venda anterior}} - 1\right) \times 100
\]

Para a primeira faixa (16h–18h), não existe faixa anterior para comparação.

## 🔎 Principais resultados

O cruzamento apontou a **Praça de Alimentação, entre 20h e 22h**, como o ponto crítico da operação.

| Indicador | Resultado |
|---|---:|
| Relatos de problema no ponto crítico | **10** |
| Relatos relacionados a Estoque | **4** |
| Relatos relacionados a Fila | **3** |
| Relatos relacionados a Pagamento | **3** |
| Vendas entre 18h e 20h | R$ 33.803,26 |
| Vendas entre 20h e 22h | R$ 27.538,66 |
| Diferença entre as faixas | **−R$ 6.264,60** |
| Variação das vendas | **−18,5%** |

O motivo mais frequente no ponto crítico foi **Estoque**. Na faixa de 20h–22h, os relatos de problema chegaram a dez, ao mesmo tempo em que o valor vendido caiu 18,5% em relação ao período anterior.

## 💡 Recomendações para a diretoria

1. **Reforçar o gerenciamento de estoque:** aumentar a disponibilidade dos produtos mais procurados na Praça de Alimentação antes do pico das 20h, com reposição programada entre 20h e 22h. O resumo do squad destaca arroz de cuxá, camarão, peixe frito e caranguejo.
2. **Preparar uma contingência para pagamentos:** testar previamente o sistema de fichas e a recarga de pulseiras e manter suporte técnico durante o horário de maior movimento.
3. **Reduzir o tempo de atendimento:** ampliar a quantidade de caixas em operação na Praça de Alimentação entre 20h e 22h e avaliar a integração da compra da ficha com a retirada do pedido, evitando duas filas separadas.

## ⭐ Análises bônus

Além da identificação do ponto crítico, foram realizadas análises complementares para observar a experiência do público, a distribuição dos relatos entre autores e o comportamento das vendas ao longo da noite.

### 1. Média de estrelas por local e horário

A média foi calculada a partir dos **49 relatos originais**, incluindo elogios e registros de locais que não são pontos de venda. Cada célula apresenta a média de estrelas e, entre parênteses, a quantidade de relatos usada no cálculo. O traço (—) indica que não houve relato naquele cruzamento.

| Local | 16h–18h | 18h–20h | 20h–22h | 22h–00h |
|---|---:|---:|---:|---:|
| Bar Central | — | 2,50 (n=4) | 1,67 (n=3) | 2,00 (n=5) |
| Bar Lagoa | — | 2,50 (n=2) | 1,50 (n=4) | 2,00 (n=2) |
| Bar Palco Principal | — | 3,00 (n=1) | 1,60 (n=5) | 1,33 (n=3) |
| Praça de Alimentação | 5,00 (n=1) | — | 1,60 (n=10) | 2,00 (n=1) |
| Entrada | 5,00 (n=1) | — | — | — |
| Palco Bumba | — | 4,50 (n=2) | — | — |
| Palco Principal | — | 5,00 (n=1) | — | — |
| Palco Reggae | — | 5,00 (n=2) | — | — |
| Saída | — | — | — | 3,00 (n=1) |
| Área Kids | 4,00 (n=1) | — | — | — |

A média geral dos 49 relatos foi de **2,33 estrelas**. Na Praça de Alimentação, entre 20h e 22h — o ponto crítico identificado — a média foi de **1,60 estrela em 10 relatos**, reforçando a avaliação negativa da experiência nesse período.

### 2. Concentração de reclamações por autor

Foram identificados **49 autores distintos para 49 relatos**. Cada autor aparece uma única vez; portanto, não há evidência, nesta base, de que poucas pessoas tenham concentrado uma quantidade desproporcional de reclamações. Esse resultado descreve apenas os registros disponíveis e não permite concluir se um mesmo participante utilizou nomes diferentes.

### 3. Vendas totais por faixa horária

O gráfico soma os valores vendidos nos quatro pontos de venda, considerando os dois dias do festival (14 e 15/11/2026).

![Gráfico de vendas totais por faixa horária](imagens/vendas_por_faixa_horaria.png)

O maior volume ocorreu entre **20h e 22h**, com **R$ 76.324,11**. Na faixa seguinte, de 22h a 00h, o total foi de **R$ 59.314,36**, uma redução de **22,3%** em relação ao pico anterior. Esse gráfico apresenta o comportamento agregado dos quatro pontos de venda; por isso, complementa, mas não substitui, a comparação por setor usada para encontrar o ponto crítico.

### 4. Correlação entre relatos e variação das vendas

Para avaliar a associação entre reclamações e desempenho, foi calculada a correlação de Pearson entre a quantidade de relatos de problema e a variação percentual das vendas em relação à faixa anterior, considerando os **12 cruzamentos com comparação válida** (quatro pontos de venda e três transições horárias por ponto).

![Gráfico de correlação entre relatos e variação das vendas](imagens/correlacao_relatos_variacao.png)

O coeficiente encontrado foi **r = -0,35**, indicando uma associação inversa de intensidade fraca a moderada: em geral, mais relatos estiveram associados a uma variação menos favorável nas vendas. Considerando somente os **5 cruzamentos em que houve queda efetiva**, a correlação entre quantidade de relatos e magnitude da queda foi **r = 0,19**, uma associação fraca.

Esses coeficientes devem ser interpretados com cautela, pois a amostra de cruzamentos é pequena e a correlação não demonstra causalidade. Os dados apoiam a investigação de problemas operacionais, mas não provam que as reclamações, isoladamente, tenham causado a redução das vendas.

## ✅ Conclusão

A análise identificou a Praça de Alimentação, entre 20h e 22h, como o principal ponto crítico observado nos dados. Nesse intervalo, foram registrados dez relatos de problemas — quatro deles relacionados a estoque — e houve uma redução de 18,5% no valor vendido em comparação com a faixa anterior.

Os resultados indicam que a disponibilidade de produtos merece atenção prioritária, acompanhada de melhorias no fluxo de pagamento e atendimento. O cruzamento de dados operacionais e feedbacks mostrou-se útil para localizar períodos e setores que exigem investigação e ação gerencial.

> **Limitação da análise:** a queda de vendas e a concentração de reclamações no mesmo local e período indicam uma associação entre os fenômenos, mas não comprovam, isoladamente, que esses problemas expliquem todo o prejuízo operacional estimado em 25%. Para medir a parcela do prejuízo atribuível a cada causa, seriam necessários dados adicionais de custos, margem, estoque e desistências de compra.

---

**Desafio 03 — O Mistério do Festival Ilha do Som**  
Projeto colaborativo das trilhas de Ciência de Dados e Automação.
