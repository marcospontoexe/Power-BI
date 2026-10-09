# Power BI
O Power BI é uma ferramenta de Business Intelligence (BI) desenvolvida pela Microsoft, que permite analisar, visualizar e compartilhar dados de forma interativa. Ele é amplamente utilizado por empresas e profissionais para transformar grandes volumes de informações em relatórios e dashboards visuais que auxiliam na tomada de decisão.

Com o Powe BI é possível construir **dash board** através de **relatórios**

## Sobre este repositório
Anotações de estudo e projetos desenvolvidos no curso **Intensivão de Power BI**, da plataforma **Hashtag Treinamentos**. Em 4 aulas foram construídos 4 dashboards completos, cada um sobre uma área de negócio diferente, partindo de uma base de dados em Excel até o relatório interativo final.

Cada pasta de aula em [Intensivão #](Intensiv%C3%A3o%20%23/) contém a apostila em PDF, o arquivo inicial (`Do Zero`, só com a base carregada), a solução final (`Gabarito`), a base de dados `.xlsx` e as imagens usadas no layout.

## Projetos desenvolvidos

| # | Dashboard | Área | Base de dados | Destaques |
|---|---|---|---|---|
| 1 | [Vendas](#1-dashboard-de-vendas) | Comercial | `Vendas.xlsx` | Gráfico combinado, mapa, filtro N superior |
| 2 | [Produção](#2-dashboard-de-produção) | Industrial | `Produção.xlsx` | Medidas DAX com `CALCULATE`, medidores, plano de fundo personalizado |
| 3 | [RH](#3-dashboard-de-rh) | Recursos Humanos | `BaseFuncionarios.xlsx` | Tooltip personalizada, árvore de decomposição, sparkline |
| 4 | [Financeiro](#4-dashboard-financeiro) | Financeiro | `Base Financeiro.xlsx` | Gráfico de cascata e 3 visuais personalizados (Scroller, Image Grid, Enlighten Data Story) |

> As imagens foram exportadas dos arquivos `Gabarito` pelo Power BI Desktop.

### 1. Dashboard de Vendas
![Dashboard de Vendas](imagens/dashboard-vendas.png)

**Objetivo:** acompanhar o faturamento e a quantidade vendida ao longo do tempo, por marca e por continente.
* **Indicadores:** faturamento total, quantidade vendida e produto mais vendido.
* **Visuais:** gráfico de colunas e linhas combinado (faturamento × quantidade vendida por ano e mês), gráfico de barras (vendas por marca), cartões e mapa de bolhas (faturamento por continente).
* **Técnicas:** importação de base do Excel, tratamento no Power Query, hierarquia de datas e filtro **N superior** para encontrar o produto mais vendido.
* **Arquivos:** [solução final](Intensiv%C3%A3o%20%23/aula%201/Aula%201%20-%20Gabarito.pbix) · [arquivo inicial](Intensiv%C3%A3o%20%23/aula%201/Aula%201%20-%20Do%20Zero.pbix) · [base de dados](Intensiv%C3%A3o%20%23/aula%201/Vendas.xlsx) · [apostila](Intensiv%C3%A3o%20%23/aula%201/Apostila%20Intensiv%C3%A3o%20de%20Power%20BI%20-%20Aula%201.pdf)

### 2. Dashboard de Produção
![Dashboard de Produção](imagens/dashboard-producao.png)

**Objetivo:** monitorar a produção de uma fábrica: quantidade aprovada e rejeitada, horas produtivas e paradas, e os indicadores de disponibilidade e qualidade.
* **Indicadores** (medidas DAX): Quant. Aprovada, Quant. Rejeitada, Horas Produtivas, Horas Paradas, Disponibilidade e Qualidade.
* **Visuais:** cartões com ícones, gráfico de área (produção mensal), medidores de Disponibilidade e Qualidade, e segmentações por operador e por mês.
* **Técnicas:** `CALCULATE` com filtro `BLANK()` para separar horas produtivas de horas paradas, medidas calculadas a partir de outras medidas, e plano de fundo desenhado no PowerPoint e aplicado como imagem da página.
* **Arquivos:** [solução final](Intensiv%C3%A3o%20%23/aula%202/Aula%202%20-%20Gabarito.pbix) · [arquivo inicial](Intensiv%C3%A3o%20%23/aula%202/Aula%202%20-%20Do%20Zero.pbix) · [base de dados](Intensiv%C3%A3o%20%23/aula%202/Produ%C3%A7%C3%A3o.xlsx) · [apostila](Intensiv%C3%A3o%20%23/aula%202/Apostila%20Intensiv%C3%A3o%20de%20Power%20BI%20-%20Aula%202.pdf)

### 3. Dashboard de RH
![Dashboard de RH](imagens/dashboard-rh.png)

**Objetivo:** acompanhar o quadro de funcionários (contratações, funcionários ativos, demissões e turnover) e o perfil por gênero, cidade, área e cargo.
* **Indicadores:** total de contratações, funcionários ativos, demissões e % de turnover.
* **Visuais:** cartões, sparkline de contratações por ano (visual personalizado *Sparkline by OKViz*), gráfico de rosca (gênero), funil (cidade) e árvore de decomposição (área → cargo).
* **Técnicas:** **página de tooltip** com funcionários ativos, salário total e horas extras por cargo, exibida ao passar o mouse sobre os visuais; plano de fundo próprio para o dashboard e para a tooltip.
* **Arquivos:** [solução final](Intensiv%C3%A3o%20%23/aula%203/Aula%203%20-%20Gabarito.pbix) · [arquivo inicial](Intensiv%C3%A3o%20%23/aula%203/Aula%203%20-%20Do%20Zero.pbix) · [base de dados](Intensiv%C3%A3o%20%23/aula%203/BaseFuncionarios.xlsx) · [apostila](Intensiv%C3%A3o%20%23/aula%203/Apostila%20Intensiv%C3%A3o%20de%20Power%20BI%20-%20Aula%203.pdf)

### 4. Dashboard Financeiro
![Dashboard Financeiro](imagens/dashboard-financeiro.png)

**Objetivo:** analisar as movimentações financeiras de uma empresa (receita, despesas, impostos, lucro e margem) por mês, banco e município.
* **Indicadores:** receita, despesas, imposto, lucro, margem, número de transações e % de transações feitas via PIX.
* **Visuais:** cartões com ícones, gráfico de cascata (lucro mensal), gráfico de rosca (margem) e três visuais personalizados:
    * **Scroller:** barra animada no topo com a margem e o desvio por município.
    * **Image Grid:** logos dos bancos (Nubank, Safra, Santander, Bradesco e Itaú), carregados a partir de uma coluna com o link de cada imagem e usados para filtrar o dashboard.
    * **Enlighten Data Story:** frase com valores dinâmicos ("O número de transações foi de X, sendo Y feitas via PIX...") que se atualiza conforme os filtros.
* **Técnicas:** medida auxiliar (`Margem Auxiliar`) para montar o gráfico de rosca da margem, texto narrativo com medidas e layout desenhado no PowerPoint.
* **Arquivos:** [solução final](Intensiv%C3%A3o%20%23/aula%204%20%28fim%29/Aula%204%20-%20Gabarito.pbix) · [arquivo inicial](Intensiv%C3%A3o%20%23/aula%204%20%28fim%29/Aula%204%20-%20Do%20Zero.pbix) · [base de dados](Intensiv%C3%A3o%20%23/aula%204%20%28fim%29/Base%20Financeiro.xlsx) · [apostila](Intensiv%C3%A3o%20%23/aula%204%20%28fim%29/Apostila%20Intensiv%C3%A3o%20de%20Power%20BI%20-%20Aula%204.pdf)

## Ambientes do power bi
O power bi disponibiliza três ambientes de trabalho; 
* **Exibição de relatórios**: Mostra os gráficos criados.
* **Exibição de tabelas**: Mostra as tabelas criadas.
* **Exibição de modelos**: Mostras o relacionamento criado entre as diversas tabelas criadas.

## Processo de criação de dash boards
1. Importar dados.
2. tratar os dados com o power query:
    * Remover colunas em branco
    * Remover linhas em branco: página inicial/reduzir linhas/remover linhas/remover linhas em branco.
    * Selecionar o tipo de dado correto para cada coluna (moeda, número, percental, data, texto...).
    * Segmentar os dados, dividir colunas: transformar/dividir coluna.
    * organizar em ordem cronológica (data, item, horário, valor...).
2. Relacionar as tabelas.
3. Criar fórmulas e equações para criação de indicadores.
    * Multiplicar valores: Selecione as colunas/adicionar coluna/padrão/multiplicação
    * Organizar a sequência de caracterres de uma coluna existente: Selecione a coluna/adicionar coluna/coluna de exemplo/ escreva a sequncia correta nas linhas da nova coluna.
    * Fórmulas DAX. 

4. Criar dash board. (pagina inicial/fechar e aplicar)
    * Listar os indicadores que você quer apresentar.
    1. Criar visual
        * Insirir as ferramentas visuais (gráfico, tabela...) no ambiente exibição de relatórios.
        * Gráfico de barras e funil: Para mostrar ranking,
        * Gráfico de colunas, linhas, área: Para mostar valores ao longo do tempo.
        * Gráfico de pizza ou rosca: Para mostar porcentagem de até 4 elementos no máximo, acima de 4 elementos o gráfico fica poluido visualmente.
        * Cartão: Para mostrar um único valor (faturamento, produto mais vendido, total de clientes...)
        * Indicador: Para mostrar porcentagem.
        * Gráfico de árvore hierarquica: Para representar cascata.
        Gráfico de cascata: Para representar valores negativos e positivos (acumulado) ao longo do tempo (candle)
        * Segmentação de dados: Usado para filtrar dados (lista suspensa).
        * Arrastar a coluna desejada para dentro do campo do da ferramenta visual escolhida.
        * Somando os valores de uma coluna: dentro da aba "campo" escolha a operação de soma.
        * Para mostrar o item mais vendido: Filtros/ arraste a coluna que contem o nome dos itens para o campo "neste visual"/em "tipo de filtro" selecionar N superior/ em "mostrar itens selecione superior e o numero 1/em "por valor" selecione qual coluna usar para ranquear o item mais vendido (quantidade vendida)/aplicar filtro
    2. Fomartar visual
        * Para copiar a formatação de uma ferramenta ja existente para outra nova: selecione a ferramenta visual a ser copiada/página inicial/selecione o pincel/clique na nova ferramenta visual.

## Fórmulas DAX (Data Analysis Expression)
DAX são fórmulas prontas do Power BI, e algumas até lembram um pouco o Excel. Então com uma fórmula DAX você consegue somar valores (SUM), calcular a média de valores
(AVERAGE), contar (COUNT), e mito mais.

Para criar uma fórmula basta clicar com o botão direito em qualquer lugar da sua tabela e selecionar **nova medida**. Veja a baixo alguns exemplos:
1. Criar Medidas
    * São cálculos dinâmicos que dependem do contexto da visualização.
    * Exemplo; Soma de todas as vendas de uma determinada coluna: `Total Vendas = SUM(nome_da_tabela[nome_da_coluna])`.

2. Criar Colunas Calculadas
    * São adicionadas a uma tabela e armazenam valores fixos por linha.
    * Exemplo: `Preço Final = Tabela[Preço] * (1 - Tabela[Desconto])`.

3. Criar Tabelas Calculadas
    * Geram tabelas baseadas em cálculos, úteis para segmentação de dados.
    * Exemplo: `TabelaFiltrada = FILTER(Tabela, Tabela[Categoria] = "Eletrônicos")`.

4. Calculo entre equações DAX
    * Não precisa informar o nome da tabela, apenas o nome da função dax já criada.
    * Exemplo: `Qualidade = ([nome_equação_1]) / ([nome_equação_2] + [nome_equação_3])`


**Dica**: Aperte a tecla TAB para habilitar a fórmula depois de começar a digitar.
**Dica**: Para pular uma linha dentro da área para escrever a formula, aperte *shift* + *enter*.

Ao criar uma medida, a princípio, logo de cara, nada acontece. Mas vemos que
na lista de Campos são adicionadas novas informações, com um símbolo de
calculadora. Isso significa que acabamos de criar uma nova medida. Porém, só conseguimos
visualizar estes resultados no nosso relatório, colocando essas medidas em
algum gráfico.

### Funções de Agregação:
TotalVendas = SUM(Tabela[Vendas])
MédiaVendas = AVERAGE(Tabela[Vendas])
total de linhas da tabela = COUNTROWS(nome_da_tabela)

### Funções de Filtragem:
Permite usar filtros junto com as fórmulas: Nome_qualquer = CALCULATE(expressão(), condição_1(), condição_2(), condição_3()).
* Horas Produtivas = CALCULATE(SUM('BaseProdução'[Total Horas]), 'BaseProdução'[Ocorrência]=BLANK()). Para esse cálculo nós vamos fazer a soma de horas, mas filtrando
apenas as informações da coluna Ocorrência que são vazias (BLANK).
* Horas Paradas = CALCULATE(SUM('BaseProdução'[Total Horas]), 'BaseProdução'[Ocorrência]<>BLANK()): Para segundo cálculo nós vamos somar as horas, só que agora vamos filtrar
as informações da coluna Ocorrência que são diferentes de vazio (BLANK).
* Vendas2024 = CALCULATE(SUM('Tabela'[Vendas]), YEAR('Tabela'[Data]) = 2024)
* curitibanos = CALCULATE(SUM('Tabela'[Cliente]), 'Tabela'[Cidade]="Curitiba")

### Funções de Tempo (Time Intelligence):
VendasAnoPassado = CALCULATE(SUM(Tabela[Vendas]), PREVIOUSYEAR(Tabela[Data]))

### Funções Lógicas:
AltoDesempenho = IF(Tabela[Lucro] > 1000, "Bom", "Regular")

## Criando Tooltip (Dica de Ferramenta’)
O Tooltip é uma maneira de
detalhar ainda mais
uma informação de
um gráfico sem que
você precise alterar o seu Dashboard.

1. **crie uma nova página** para
que possamos criar um novo visual para a nossa
Tooltip. Dentro dessa nova página nós vamos fazer 2
configurações:
2. Habitie a nova página para funcionar como uma tooltip: Na aréa de ferramentas de visualização/Formato da página/ na área de `Informação da Página`/ habilitar a opção `permitir usar como dica de ferramenta`.
3. Tamanho da Página: ir até a guia Exibição/Exibição de página/ e selecionar a opção **Ajustar à Página**.
4. Crie as ferramentas visuais da página de tooltip, que apareceram quando selecionarmos uma passamos o mouse em uma ferramenta visual do dashboard.
5. Configurar para que essa Tooltip apareça dentro do dashboard ao passar o mouse em cima: Dentro clique na ferramenta visaul desejada/na área de ferramentas 
de visualização clique em **formatar visual**/geral/dicas de ferramenta/opções/página/escolha a página criada como tooltip.

## Visuais personalizados
Além dos visuais nativos, dá para baixar visuais extras da loja do Power BI: na área de ferramentas de visualização/`...`/obter mais visuais. Para baixar é preciso ter uma **conta gratuita no Power BI**. Nos arquivos `Do Zero` do curso esses visuais já vêm instalados, logo abaixo dos visuais nativos.
* **Scroller**: texto que fica rolando na tela, como as notícias na parte de baixo do jornal. Campos: *Category* (ex.: Município), *Measure Absolute* (o valor) e *Measure Deviation* (a variação, mostrada com seta para cima ou para baixo).
* **Image Grid**: mostra imagens dentro do visual. A base de dados precisa ter uma coluna com o **link** de cada imagem (campo *Image URL*), então as imagens têm que estar hospedadas na internet (ver o site de hospedagem em [Sites.txt](Intensiv%C3%A3o%20%23/Sites.txt)). Em *Settings*, *Render Type* = *Weighted circles* deixa todos os círculos do mesmo tamanho.
* **Enlighten Data Story**: caixa de texto onde se escreve uma frase e se inserem medidas, que se atualizam conforme os filtros selecionados.
* **Sparkline by OKViz**: minigráfico de linha para mostrar uma tendência ocupando pouco espaço.

## Recursos úteis
* Download do Power BI Desktop (gratuito): https://www.microsoft.com/pt-BR/download/details.aspx?id=58494
* Sites de cores, paletas, ícones, modelos de dashboard e imagens: [Sites.txt](Intensiv%C3%A3o%20%23/Sites.txt)
