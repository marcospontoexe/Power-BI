# Power BI

Anotações de estudo e os quatro dashboards do curso **Intensivão de Power BI**, da Hashtag Treinamentos. O Power BI é a ferramenta da Microsoft que transforma planilhas e bancos de dados em relatórios interativos, os *dashboards*, em que um clique num gráfico filtra todos os outros. Aqui você vê o que cada dashboard mostra e quais técnicas ele usa, e encontra anotações para consulta sobre como montar um dashboard: tratamento dos dados no Power Query, fórmulas DAX, tooltips e visuais personalizados.

## Índice

- [Sobre este repositório](#sobre-este-repositório)
  - [Como abrir os arquivos](#como-abrir-os-arquivos)
- [Projetos desenvolvidos](#projetos-desenvolvidos)
  - [1. Dashboard de Vendas](#1-dashboard-de-vendas)
  - [2. Dashboard de Produção](#2-dashboard-de-produção)
  - [3. Dashboard de RH](#3-dashboard-de-rh)
  - [4. Dashboard Financeiro](#4-dashboard-financeiro)
- [Ambientes do Power BI](#ambientes-do-power-bi)
- [Como criar um dashboard](#como-criar-um-dashboard)
  - [Tratar os dados no Power Query](#tratar-os-dados-no-power-query)
  - [Escolher os visuais](#escolher-os-visuais)
  - [Montar e formatar os visuais](#montar-e-formatar-os-visuais)
- [Fórmulas DAX](#fórmulas-dax)
  - [Como criar uma medida](#como-criar-uma-medida)
  - [Medida, coluna calculada e tabela calculada](#medida-coluna-calculada-e-tabela-calculada)
  - [Funções de agregação](#funções-de-agregação)
  - [Cálculos com filtro](#cálculos-com-filtro)
  - [Medidas que usam outras medidas](#medidas-que-usam-outras-medidas)
  - [Inteligência de tempo](#inteligência-de-tempo)
  - [Funções lógicas](#funções-lógicas)
- [Tooltip](#tooltip)
- [Visuais personalizados](#visuais-personalizados)
- [Recursos úteis](#recursos-úteis)

## Sobre este repositório

O curso tem quatro aulas. Em cada uma se constrói um dashboard completo sobre uma área de negócio, partindo de uma base de dados em Excel até o relatório interativo final.

As aulas ficam em [Intensivão #](Intensiv%C3%A3o%20%23/), uma pasta por aula, todas com o mesmo conjunto de arquivos:

| Arquivo | O que é |
| --- | --- |
| `Apostila Intensivão de Power BI - Aula N.pdf` | Apostila com o passo a passo da aula |
| `Aula N - Do Zero.pbix` | Ponto de partida: só a base carregada, sem nenhum visual |
| `Aula N - Gabarito.pbix` | Dashboard pronto, a solução do curso |
| Base `.xlsx` | Os dados usados no dashboard |
| Arquivos `.png` e `.pptx` | Planos de fundo, ícones e logos do layout (aulas 2 a 4) |

Fora das aulas, o repositório tem:

- [imagens/](imagens/): uma imagem de cada dashboard, as mesmas que aparecem em [Projetos desenvolvidos](#projetos-desenvolvidos).
- [DOCS/versao-pessoal.md](DOCS/versao-pessoal.md): guia para refazer cada dashboard com melhorias além do gabarito, com as medidas DAX já testadas e os valores que elas devem mostrar.
- [DOCS/tema-portfolio.json](DOCS/tema-portfolio.json): tema de cores escuro para importar no Power BI e usar nos quatro dashboards.
- [Sites.txt](Intensiv%C3%A3o%20%23/Sites.txt): links de sites de cores, paletas, ícones, modelos de dashboard e hospedagem de imagens.

### Como abrir os arquivos

1. Instale o Power BI Desktop. Ele é gratuito e só existe para Windows (link em [Recursos úteis](#recursos-úteis)).
2. Abra o `.pbix` com um duplo clique ou pelo menu Arquivo/Abrir. Para praticar, faça uma cópia do `Do Zero` e siga a apostila; assim os arquivos originais continuam intactos.
3. Na aula 1, se o mapa aparecer em branco ou com um aviso, ative Arquivo/Opções e configurações/Opções/Global/Segurança/**Usar visuais de Mapa e Mapa Preenchido**, e depois feche e abra o arquivo de novo.
4. Na aula 4, os logos dos bancos são carregados da internet. Sem conexão, eles não aparecem.

## Projetos desenvolvidos

Um resumo de cada dashboard. Os termos técnicos usados aqui, como Power Query, medida DAX e tooltip, são explicados nas anotações, a partir de [Ambientes do Power BI](#ambientes-do-power-bi).

| # | Dashboard | Área | Base de dados | Destaques |
| --- | --- | --- | --- | --- |
| 1 | [Vendas](#1-dashboard-de-vendas) | Comercial | `Vendas.xlsx` | Gráfico combinado, mapa, filtro N superior |
| 2 | [Produção](#2-dashboard-de-produção) | Industrial | `Produção.xlsx` | Medidas DAX com `CALCULATE`, medidores, plano de fundo personalizado |
| 3 | [RH](#3-dashboard-de-rh) | Recursos Humanos | `BaseFuncionarios.xlsx` | Tooltip personalizada, árvore de decomposição, sparkline |
| 4 | [Financeiro](#4-dashboard-financeiro) | Financeiro | `Base Financeiro.xlsx` | Gráfico de cascata e 3 visuais personalizados (Scroller, Image Grid, Enlighten Data Story) |

> As imagens abaixo foram exportadas dos arquivos `Gabarito` pelo Power BI Desktop.

### 1. Dashboard de Vendas

![Dashboard de Vendas](imagens/dashboard-vendas.png)

**Objetivo:** acompanhar o faturamento e a quantidade vendida ao longo do tempo, por marca e por continente.

- **Indicadores:** faturamento total, quantidade vendida e produto mais vendido.
- **Visuais:** gráfico de colunas e linhas combinado (faturamento × quantidade vendida por ano e mês), gráfico de barras (vendas por marca), cartões e mapa de bolhas (faturamento por continente).
- **Técnicas:** importação de base do Excel, tratamento no Power Query, hierarquia de datas e filtro **N superior** para encontrar o produto mais vendido.
- **Arquivos:** [solução final](Intensiv%C3%A3o%20%23/aula%201/Aula%201%20-%20Gabarito.pbix) · [arquivo inicial](Intensiv%C3%A3o%20%23/aula%201/Aula%201%20-%20Do%20Zero.pbix) · [base de dados](Intensiv%C3%A3o%20%23/aula%201/Vendas.xlsx) · [apostila](Intensiv%C3%A3o%20%23/aula%201/Apostila%20Intensiv%C3%A3o%20de%20Power%20BI%20-%20Aula%201.pdf)

### 2. Dashboard de Produção

![Dashboard de Produção](imagens/dashboard-producao.png)

**Objetivo:** monitorar a produção de uma fábrica: quantidade aprovada e rejeitada, horas produtivas e paradas, e os indicadores de disponibilidade e qualidade.

- **Indicadores** (medidas DAX): Quant. Aprovada, Quant. Rejeitada, Horas Produtivas, Horas Paradas, Disponibilidade e Qualidade.
- **Visuais:** cartões com ícones, gráfico de área (produção mensal), medidores de Disponibilidade e Qualidade, e segmentações por operador e por mês.
- **Técnicas:** `CALCULATE` com filtro `BLANK()` para separar horas produtivas de horas paradas, medidas calculadas a partir de outras medidas, e plano de fundo desenhado no PowerPoint e aplicado como imagem da página.
- **Arquivos:** [solução final](Intensiv%C3%A3o%20%23/aula%202/Aula%202%20-%20Gabarito.pbix) · [arquivo inicial](Intensiv%C3%A3o%20%23/aula%202/Aula%202%20-%20Do%20Zero.pbix) · [base de dados](Intensiv%C3%A3o%20%23/aula%202/Produ%C3%A7%C3%A3o.xlsx) · [apostila](Intensiv%C3%A3o%20%23/aula%202/Apostila%20Intensiv%C3%A3o%20de%20Power%20BI%20-%20Aula%202.pdf)

### 3. Dashboard de RH

![Dashboard de RH](imagens/dashboard-rh.png)

**Objetivo:** acompanhar o quadro de funcionários (contratações, funcionários ativos, demissões e turnover) e o perfil por gênero, cidade, área e cargo.

- **Indicadores:** total de contratações, funcionários ativos, demissões e % de turnover.
- **Visuais:** cartões, sparkline de contratações por ano (visual personalizado *Sparkline by OKViz*), gráfico de rosca (gênero), funil (cidade) e árvore de decomposição (área → cargo).
- **Técnicas:** **página de tooltip** com funcionários ativos, salário total e horas extras por cargo, exibida ao passar o mouse sobre os visuais; plano de fundo próprio para o dashboard e para a tooltip.
- **Arquivos:** [solução final](Intensiv%C3%A3o%20%23/aula%203/Aula%203%20-%20Gabarito.pbix) · [arquivo inicial](Intensiv%C3%A3o%20%23/aula%203/Aula%203%20-%20Do%20Zero.pbix) · [base de dados](Intensiv%C3%A3o%20%23/aula%203/BaseFuncionarios.xlsx) · [apostila](Intensiv%C3%A3o%20%23/aula%203/Apostila%20Intensiv%C3%A3o%20de%20Power%20BI%20-%20Aula%203.pdf)

### 4. Dashboard Financeiro

![Dashboard Financeiro](imagens/dashboard-financeiro.png)

**Objetivo:** analisar as movimentações financeiras de uma empresa (receita, despesas, impostos, lucro e margem) por mês, banco e município.

- **Indicadores:** receita, despesas, imposto, lucro, margem, número de transações e % de transações feitas via PIX.
- **Visuais:** cartões com ícones, gráfico de cascata (lucro mensal), gráfico de rosca (margem) e três visuais personalizados:
  - **Scroller:** barra animada no topo com a margem e o desvio por município.
  - **Image Grid:** logos dos bancos (Nubank, Safra, Santander, Bradesco e Itaú), carregados a partir de uma coluna com o link de cada imagem e usados para filtrar o dashboard.
  - **Enlighten Data Story:** frase com valores dinâmicos ("O número de transações foi de X, sendo Y feitas via PIX...") que se atualiza conforme os filtros.
- **Técnicas:** medida auxiliar (`Margem Auxiliar`) para montar o gráfico de rosca da margem, texto narrativo com medidas e layout desenhado no PowerPoint.
- **Arquivos:** [solução final](Intensiv%C3%A3o%20%23/aula%204%20%28fim%29/Aula%204%20-%20Gabarito.pbix) · [arquivo inicial](Intensiv%C3%A3o%20%23/aula%204%20%28fim%29/Aula%204%20-%20Do%20Zero.pbix) · [base de dados](Intensiv%C3%A3o%20%23/aula%204%20%28fim%29/Base%20Financeiro.xlsx) · [apostila](Intensiv%C3%A3o%20%23/aula%204%20%28fim%29/Apostila%20Intensiv%C3%A3o%20de%20Power%20BI%20-%20Aula%204.pdf)

## Ambientes do Power BI

O trabalho acontece em duas janelas. O **Power Query** é o editor de consultas: abre numa janela à parte e serve para limpar e organizar os dados antes de usá-los. A janela principal do Power BI é onde se criam as fórmulas e os gráficos. Ela tem vários modos de exibição, trocados pelos ícones da barra à esquerda, e o curso usa três:

- **Exibição de relatório:** a tela em que se monta o dashboard.
- **Exibição de tabela:** mostra os dados carregados, parecido com uma planilha do Excel, mas sem edição célula a célula. A apostila chama esse botão de **Dados**, o nome dele nas versões mais antigas.
- **Exibição de modelo:** mostra as tabelas e os relacionamentos entre elas, isto é, as colunas que ligam uma tabela a outra (como o código do produto numa tabela de vendas e numa tabela de produtos).

## Como criar um dashboard

Nas quatro aulas o caminho é o mesmo, da base de dados ao relatório:

```mermaid
flowchart TD
    A[Importar a base] --> B[Tratar no Power Query]
    B --> C[Fechar e aplicar]
    C --> D{Mais de uma tabela?}
    D -- Sim --> E[Relacionar as tabelas]
    D -- Não --> F[Criar as medidas DAX]
    E --> F
    F --> G[Montar os visuais]
    G --> H[Formatar e aplicar o plano de fundo]
```

Siga as setas de cima para baixo. O losango é uma decisão: o passo de relacionar só existe quando os dados vêm de mais de uma tabela. Cada caixa corresponde a um passo da lista a seguir.

1. **Importar a base.** Na guia Página inicial, clique em Pasta de trabalho do Excel e escolha o arquivo. Na janela de pré-visualização, marque a planilha com os dados (na aula 1, `Planilha1`) e clique em **Transformar dados**, e não em Carregar, para que a base abra no Power Query antes de ir para o relatório.
2. **Tratar no Power Query.** Remova o que está em branco, acerte os tipos das colunas e crie as colunas que faltam. Os detalhes estão em [Tratar os dados no Power Query](#tratar-os-dados-no-power-query).
3. **Fechar e aplicar.** Página inicial/Fechar e aplicar leva a base tratada de volta ao Power BI. A tela continua em branco, mas a tabela e as colunas aparecem no painel **Dados**, à direita.
4. **Relacionar as tabelas**, quando houver mais de uma. Na exibição de modelo, arraste a coluna em comum de uma tabela até a coluna correspondente da outra.
5. **Criar as medidas DAX** com os cálculos do dashboard (totais, percentuais, filtros). Veja [Fórmulas DAX](#fórmulas-dax).
6. **Montar os visuais.** Antes de começar, liste os indicadores que o dashboard precisa mostrar e escolha um visual para cada um. Veja [Escolher os visuais](#escolher-os-visuais).
7. **Formatar e aplicar o plano de fundo.** Veja [Montar e formatar os visuais](#montar-e-formatar-os-visuais).

### Tratar os dados no Power Query

O Power Query registra cada alteração como uma etapa e não mexe no arquivo Excel original. Os tratamentos usados no curso:

- **Remover colunas em branco:** selecione a coluna e aperte Delete, ou use Página inicial/Remover colunas. É comum a importação trazer uma coluna vazia no fim, como a `Column10` da base de vendas.
- **Remover linhas em branco:** Página inicial/Reduzir linhas/Remover linhas/Remover linhas em branco.
- **Acertar o tipo de cada coluna** (moeda, número, percentual, data, texto...): o ícone à esquerda do cabeçalho mostra o tipo atual, e um clique nele abre a lista para trocar. Com o tipo errado, somas e filtros de data não funcionam.
- **Dividir uma coluna em duas:** Transformar/Dividir coluna/Por delimitador. Na aula 1, a coluna `Localidade` traz valores como `Estados Unidos - América do Norte`; dividindo por espaço + traço + espaço, ela vira `País` e `Continente` sem sobrar espaço nas pontas.
- **Criar uma coluna a partir de exemplos:** selecione a coluna de origem e use Adicionar coluna/Coluna de exemplos/Da seleção. Digite o resultado esperado em duas ou três linhas e o Power Query descobre o padrão e preenche o resto. Na aula 1, foi assim que nomes no formato "Sobrenome, Nome" viraram "Nome Sobrenome".
- **Multiplicar colunas:** selecione as duas colunas (Ctrl + clique) e use Adicionar coluna/Padrão/Multiplicar. Na aula 1, `PrecoUnitario` × `Qtd. Vendida` gera a coluna `Faturamento`.
- **Reordenar as colunas** numa sequência lógica (data, item, horário, valor...), arrastando os cabeçalhos.
- **Renomear:** um duplo clique no cabeçalho renomeia a coluna. O nome da tabela fica no campo Nome, no painel à direita; um nome claro, como `Base Vendas`, facilita escrever as fórmulas depois.
- **Desfazer:** use o painel **Etapas aplicadas**, à direita. O X ao lado de uma etapa a exclui, e a engrenagem reabre as configurações dela.

### Escolher os visuais

Cada tipo de visual serve para um tipo de pergunta:

| Visual | Quando usar | Onde aparece nos projetos |
| --- | --- | --- |
| Cartão | Um único número em destaque: faturamento, produto mais vendido, total de clientes | Todos os dashboards |
| Barras ou funil | Ranking | Vendas por marca (aula 1), funcionários por cidade (aula 3) |
| Colunas, linhas ou área | Valores ao longo do tempo | Faturamento por mês (aula 1), produção mensal (aula 2) |
| Pizza ou rosca | Partes de um total, com até 4 fatias; com mais que isso o gráfico fica poluído | Gênero (aula 3), margem (aula 4) |
| Medidor (a apostila chama de velocímetro) | Um percentual ou valor comparado com o máximo ou com uma meta | Disponibilidade e Qualidade (aula 2) |
| Cascata | Valores positivos e negativos que se acumulam ao longo do tempo | Lucro mensal (aula 4) |
| Árvore de decomposição (a apostila chama de árvore hierárquica) | Abrir um total em níveis, escolhendo por onde detalhar | Funcionários por área e cargo (aula 3) |
| Segmentação de dados | Filtro em que o usuário clica, em lista ou lista suspensa | Operador e mês (aula 2) |

### Montar e formatar os visuais

- **Criar o visual:** clique numa área vazia da página, escolha o visual no painel Visualizações e arraste as colunas ou medidas do painel Dados para os campos dele.
- **Somar uma coluna:** coluna numérica arrastada para um visual já entra somada. Para trocar a operação, clique na seta ao lado do campo, dentro do visual, e escolha Soma, Média, Contagem etc.
- **Mostrar mês a mês:** uma coluna de data entra como hierarquia (Ano, Trimestre, Mês, Dia). Remova Trimestre e Dia do campo do eixo e clique no ícone em forma de garfo, no alto do visual, que expande todos os níveis de uma vez. O eixo passa a mostrar cada mês de cada ano.
- **Mostrar o item mais vendido (filtro N superior, aula 1):** com o cartão selecionado, abra o painel Filtros e arraste a coluna `Produto` para **Filtros neste visual**. Em Tipo de filtro, escolha **N superior**; em Mostrar itens, Superior e o número 1; em Por valor, arraste `Qtd. Vendida`. Clique em Aplicar filtro.
- **Formatar:** com o visual selecionado, o ícone de pincel do painel Visualizações (Formatar visual) abre as opções de título, cores, fontes e rótulos. Com nada selecionado, o mesmo ícone abre **Formatar página**, com as opções da página inteira. A caixa de busca do painel acha uma opção pelo nome, por exemplo "Tamanho" para o tamanho do texto de um cartão.
- **Copiar a formatação de um visual para outro:** selecione o visual de origem, clique em Página inicial/Pincel de formatação e depois no visual de destino. Outro jeito é copiar e colar o visual (Ctrl + C, Ctrl + V) e trocar só os campos.
- **Plano de fundo:** com nada selecionado, abra Formatar página e, em Segundo plano da página, use + Adicionar imagem. Deixe a transparência em 0% e o ajuste da imagem em Ajustar. Esses são os nomes da apostila e podem variar entre versões do Power BI. Para o plano de fundo aparecer por trás dos visuais, desligue o fundo de cada um deles.

## Fórmulas DAX

DAX (*Data Analysis Expressions*) é a linguagem de fórmulas do Power BI. Algumas funções lembram as do Excel, como `SUM` (soma), `AVERAGE` (média) e `COUNT` (contagem), e todas têm nome em inglês. Os exemplos desta seção usam as tabelas e colunas das bases do curso e foram testados nos modelos dos gabaritos.

### Como criar uma medida

Uma **medida** é um cálculo com nome próprio que o Power BI refaz sempre que um filtro muda no relatório. Para criar uma, clique com o botão direito no nome da tabela, no painel Dados, e escolha Nova medida (ou use Ferramentas da tabela/Nova medida). Na barra de fórmulas, escreva o nome, o sinal de igual e o cálculo. Esta é a primeira medida da aula 2:

```dax
Quant. Rejeitada = SUM('BaseProdução'[Qtd Rejeitada])
```

- Colunas vão entre colchetes, depois do nome da tabela. Nomes de tabela com espaço ou caractere especial vão entre aspas simples, como `'Base Vendas'`. Na dúvida, use as aspas, que nunca atrapalham.
- Depois de começar a digitar o nome de uma função, aperte Tab para aceitar a sugestão. Para quebrar linha dentro da fórmula, use Shift + Enter.
- A medida aparece no painel Dados com um ícone de calculadora. Nada muda na página até ela ser colocada num visual.

### Medida, coluna calculada e tabela calculada

Com DAX também se criam colunas e tabelas, pela guia Ferramentas da tabela (Nova coluna e Nova tabela). A diferença está em quando o cálculo é feito:

| Tipo | Como funciona | Exemplo (aula 1) |
| --- | --- | --- |
| Medida | Calculada na hora, de acordo com os filtros do relatório | `Faturamento Total = SUM('Base Vendas'[Faturamento])` |
| Coluna calculada | Um valor fixo por linha, gravado na tabela quando os dados são carregados | `Custo da Venda = 'Base Vendas'[Qtd. Vendida] * 'Base Vendas'[Custo Unitário]` |
| Tabela calculada | Uma tabela nova, gerada por fórmula a partir de outra | `Vendas Europa = FILTER('Base Vendas', 'Base Vendas'[Continente] = "Europa")` |

Na prática, use medidas para totais e percentuais. Uma coluna calculada vale a pena quando você precisa do valor em cada linha, por exemplo para usá-lo no eixo de um gráfico ou num filtro.

### Funções de agregação

Agregar é resumir muitas linhas num número só:

```dax
Quant. Aprovada = SUM('BaseProdução'[Qtd Aprovada])
Salário Médio = AVERAGE(BaseFuncionarios[Salario])
Total de Vendas = COUNTROWS('Base Vendas')
```

`SUM` soma a coluna, `AVERAGE` calcula a média e `COUNTROWS` conta as linhas da tabela. Na base da aula 1 cada linha é uma venda, então `Total de Vendas` é o número de vendas.

### Cálculos com filtro

`CALCULATE` faz um cálculo usando só as linhas que atendem às condições informadas:

```text
CALCULATE(<cálculo>, <condição 1>, <condição 2>, ...)
```

Na base da aula 2, a coluna `Ocorrência` fica vazia (`BLANK()`) quando a produção correu normalmente e guarda o motivo quando ela parou (preparação de máquina, controle de qualidade e outros). As duas medidas de horas separam esses casos:

```dax
Horas Produtivas = CALCULATE(SUM('BaseProdução'[Total Horas]), 'BaseProdução'[Ocorrência] = BLANK())
Horas Paradas = CALCULATE(SUM('BaseProdução'[Total Horas]), 'BaseProdução'[Ocorrência] <> BLANK())
```

O mesmo padrão serve para qualquer condição:

```dax
Faturamento 2018 = CALCULATE(SUM('Base Vendas'[Faturamento]), YEAR('Base Vendas'[Data da Venda]) = 2018)
Funcionários Curitiba = CALCULATE(COUNTROWS(BaseFuncionarios), BaseFuncionarios[Cidade] = "Curitiba")
```

**Cuidado:** a condição dentro do `CALCULATE` substitui o filtro que o visual aplica na mesma coluna. Num visual por mês ou por operador isso não muda nada, porque o filtro do visual está em outra coluna. Já num gráfico com uma barra por `Ocorrência`, a `Horas Paradas` mostra o mesmo valor em todas as barras. Com `KEEPFILTERS`, a condição da medida e o filtro da barra valem juntos:

```dax
Horas Paradas por Motivo = CALCULATE(SUM('BaseProdução'[Total Horas]), KEEPFILTERS('BaseProdução'[Ocorrência] <> BLANK()))
```

Num teste com o modelo do `Aula 2 - Gabarito.pbix`, agrupando por `Ocorrência`, a `Horas Paradas` deu 8.890 h em todas as barras (o total de horas paradas), enquanto a versão com `KEEPFILTERS` deu 3.736 h para Preparação de Máquina e 3.137 h para Controle de Qualidade.

### Medidas que usam outras medidas

Uma medida pode usar outra pelo nome, entre colchetes e sem o nome da tabela. É assim que a aula 2 calcula os percentuais:

```dax
Disponibilidade = [Horas Produtivas] / ([Horas Produtivas] + [Horas Paradas])
Qualidade = [Quant. Aprovada] / ([Quant. Aprovada] + [Quant. Rejeitada])
```

A disponibilidade é a parte do tempo total em que a fábrica produziu, e a qualidade é a parte das peças que foi aprovada. Se o divisor puder ser zero, troque a barra por `DIVIDE(numerador, denominador)`, que devolve vazio em vez de erro.

### Inteligência de tempo

As funções de inteligência de tempo comparam um período com outro, como um ano com o anterior. Na aula 4, com dados de 2020 e 2021:

```dax
Receita Ano Anterior = CALCULATE([Receita], SAMEPERIODLASTYEAR('Movimentações'[Data da Movimentacao].[Date]))
```

`SAMEPERIODLASTYEAR` recua o período filtrado em um ano: num visual por ano, a linha de 2021 mostra a receita de 2020. O `.[Date]` usa a hierarquia de datas que o Power BI cria sozinho para cada coluna de data. A função `PREVIOUSYEAR` é parecida, mas devolve sempre o ano anterior inteiro.

Cuidado com anos incompletos. A base da aula 1 vai de junho de 2017 a agosto de 2019, então a comparação simples põe 12 meses de um ano contra 7 ou 8 do outro. O [guia de versão pessoal](DOCS/versao-pessoal.md#1-dashboard-de-vendas) mostra como comparar só os meses que existem nos dois anos.

### Funções lógicas

`IF` devolve um valor quando a condição é verdadeira e outro quando é falsa. Numa coluna calculada, a condição pode usar a coluna direto, porque o cálculo é feito linha a linha:

```dax
Faixa Salarial = IF(BaseFuncionarios[Salario] > 5000, "Acima de R$ 5 mil", "Até R$ 5 mil")
```

Numa medida não existe "a linha atual", então a condição precisa usar outra medida ou uma agregação, como `SUM(...)`. Usar a coluna sem agregação dá o erro "Não é possível determinar um único valor para a coluna". Exemplo de medida, com uma meta de 99% escolhida só para ilustrar:

```dax
Status Qualidade = IF([Qualidade] >= 0.99, "Dentro da meta", "Abaixo da meta")
```

## Tooltip

A tooltip (dica de ferramenta) é a caixa que aparece ao passar o mouse sobre um visual. Por padrão ela mostra os valores do ponto apontado. Com uma **página de tooltip**, ela passa a mostrar outros visuais, o que detalha a informação sem ocupar espaço no dashboard. Na aula 3, a página de tooltip mostra funcionários ativos, salário total e horas extras por cargo.

1. Crie uma página nova, no + da barra de páginas, embaixo da tela.
2. Com nada selecionado, abra Formatar página. Em Informação da página, ative a opção de usar a página como dica de ferramenta. Dar um nome à página é opcional, mas facilita achá-la no passo 6.
3. Em Tamanho da página (Configurações da tela, nas versões mais novas), mude o Tipo para **Dica de ferramenta**. A página encolhe para o tamanho de uma tooltip.
4. Se a página ficar pequena demais para trabalhar, use Exibir/Ajustar à página. Isso só muda o zoom.
5. Monte os visuais da tooltip, como em qualquer página. A aula 3 tem um plano de fundo próprio para ela (`Plano de Fundo Tooltip.png`).
6. Volte ao dashboard e selecione o visual que vai mostrar a tooltip (na apostila, o gráfico de funil). Em Formatar visual/Geral/Dicas de ferramenta, ative a opção e, em Opções/Página, escolha a página criada no passo 1.

Para conferir, passe o mouse sobre o visual configurado no passo 6. No funil da aula 3, a tooltip aparece com os números da cidade apontada.

## Visuais personalizados

Além dos visuais nativos, dá para baixar visuais extras da loja do Power BI, em Visualizações/`...`/Obter mais visuais. Para baixar é preciso ter uma **conta gratuita no Power BI**. Nos arquivos `Do Zero` do curso esses visuais já vêm instalados, logo abaixo dos visuais nativos.

- **Scroller:** texto que corre pela tela, como as notícias na parte de baixo do telejornal. Campos: *Category* (ex.: município), *Measure Absolute* (o valor) e *Measure Deviation* (a variação, mostrada com seta para cima ou para baixo).
- **Image Grid:** mostra imagens dentro do visual. A base precisa ter uma coluna com o **link** de cada imagem (campo *Image URL*), então as imagens têm que estar hospedadas na internet; há um site de hospedagem em [Sites.txt](Intensiv%C3%A3o%20%23/Sites.txt). Em *Settings*, *Render Type* = *Weighted circles* deixa todos os círculos do mesmo tamanho.
- **Enlighten Data Story:** caixa de texto em que se escreve uma frase e se inserem medidas no meio dela. Os valores mudam conforme os filtros.
- **Sparkline by OKViz:** minigráfico de linha que mostra uma tendência ocupando pouco espaço.

## Recursos úteis

- [Download do Power BI Desktop](https://www.microsoft.com/pt-BR/download/details.aspx?id=58494), gratuito, no site da Microsoft.
- Sites de cores, paletas, ícones, modelos de dashboard e hospedagem de imagens: [Sites.txt](Intensiv%C3%A3o%20%23/Sites.txt).
