# Versão pessoal dos dashboards (para o portfólio)

Os 4 dashboards prontos do repositório são os **gabaritos do curso**. Para o portfólio, o ideal é que cada um seja feito por você e tenha algo a mais que o gabarito não tem. Este guia traz, para cada dashboard, melhorias concretas e as medidas DAX prontas para colar.

As melhorias usam colunas que **já estão nas bases** do curso, mas que os gabaritos não aproveitam.

> Todas as medidas abaixo foram **testadas nos modelos dos gabaritos** (Power BI Desktop 2.158, em 08/10/2026). Os "valores esperados" servem para conferir se a sua versão está certa.

## Passo a passo geral

1. **Crie o seu arquivo:** copie `Aula N - Do Zero.pbix` como `Aula N - Minha Versão.pbix` (na mesma pasta da aula) e monte o dashboard seguindo a apostila.
2. **Aplique o tema:** Design/Importar tema/selecione [tema-portfolio.json](tema-portfolio.json). Em versões mais antigas do Power BI o caminho é Exibição/Temas/Procurar temas. Use o mesmo tema nos 4 dashboards: é o que dá identidade visual ao portfólio.
3. **Refaça o plano de fundo com as cores do tema:** abra o `Plano de Fundo.pptx` da aula (na aula 4 é o `Layout.pptx`), troque as cores (fundo `#1a1a19`, painéis um pouco mais claros, textos `#ffffff`), exporte como PNG e aplique como na apostila. Troque também o logo do curso pelo seu nome ou suas iniciais.
4. **Acrescente as melhorias** da seção do dashboard (abaixo).
5. **Exporte a imagem final:** Arquivo/Exportar/Exportar em PDF gera uma imagem nítida da página (dá para converter o PDF em PNG ou tirar um print dele). Salve em [imagens/](../imagens/) com o **mesmo nome** do arquivo atual (`dashboard-vendas.png`, `dashboard-producao.png`, `dashboard-rh.png`, `dashboard-financeiro.png`). O README passa a mostrar a sua versão; só ajuste a nota sobre a origem das imagens.

> Os nomes de colunas abaixo são os do modelo dos gabaritos. Se você renomear alguma coluna no Power Query, ajuste o nome na fórmula. Crie cada medida na mesma tabela das medidas do curso (em todas as aulas, a própria tabela da base).

## O tema de cores

O [tema-portfolio.json](tema-portfolio.json) é escuro e traz:
- **8 cores para séries**, numa ordem fixa testada para quem tem daltonismo. O Power BI usa as cores nessa ordem; evite trocar a ordem ou pintar cada barra de uma cor.
- **Cores de status** (bom, neutro, ruim) para formatação condicional e KPIs. Use-as só para status, nunca como cor de série.
- **Textos** brancos e cinza-claro na fonte Segoe UI, e **fundo dos visuais desligado**, para o plano de fundo aparecer (assim não é preciso desativar a tela de fundo visual por visual).

O que foi verificado:
- As cores passaram em todas as checagens de um validador de paletas (contraste com o fundo `#1a1a19`, separação para daltonismo e para visão normal). Num fundo claro o contraste não fica garantido.
- O Power BI importa o tema sem erro. Num dashboard já pronto, **os visuais que têm cor definida à mão mantêm a cor**; o tema muda as fontes e vale para os visuais novos ou sem cor própria. Por isso, aplique o tema **antes** de montar os visuais.
- Os cartões passam a usar Segoe UI. Se preferir a fonte DIN do curso, troque `"fontFace"` no arquivo do tema.

## 1. Dashboard de Vendas

**Melhorias:**
- **Lucro e margem:** a base tem a coluna `Custo Unitário`, que o gabarito não usa. Mostre o lucro e a margem em cartões, ao lado do faturamento.
- **Crescimento em relação ao ano anterior:** um cartão com o crescimento % (com seta verde ou vermelha, usando as cores de status) mostra se as vendas estão melhorando. Atenção à armadilha explicada abaixo das medidas.
- **Faturamento por categoria:** a base tem 20 categorias. Um gráfico de barras com as 10 maiores (filtro N superior, como no produto mais vendido) mostra o que mais vende.
- **Separar o gráfico combinado:** o gabarito mostra faturamento e quantidade vendida em dois eixos no mesmo gráfico, o que dificulta comparar. Prefira mostrar só o faturamento no gráfico e a quantidade na dica de ferramenta, ou fazer dois gráficos menores, um embaixo do outro.
- **Tema escuro:** é o único dashboard claro do curso; no tema do portfólio ele fica igual aos outros.

**Medidas:**
```dax
Faturamento Total = SUM('Base Vendas'[Faturamento])

Custo Total = SUMX('Base Vendas', 'Base Vendas'[Qtd. Vendida] * 'Base Vendas'[Custo Unitário])

Lucro = [Faturamento Total] - [Custo Total]

Margem % = DIVIDE([Lucro], [Faturamento Total])

Faturamento Comparável =
VAR PrimeiraVenda = CALCULATE(MIN('Base Vendas'[Data da Venda]), REMOVEFILTERS())
RETURN CALCULATE([Faturamento Total], KEEPFILTERS('Base Vendas'[Data da Venda] >= EDATE(PrimeiraVenda, 12)))

Faturamento Ano Anterior =
VAR UltimaVenda = CALCULATE(MAX('Base Vendas'[Data da Venda]), REMOVEFILTERS())
RETURN CALCULATE(
    [Faturamento Total],
    SAMEPERIODLASTYEAR('Base Vendas'[Data da Venda].[Date]),
    'Base Vendas'[Data da Venda] <= EDATE(UltimaVenda, -12)
)

Crescimento % = DIVIDE([Faturamento Comparável] - [Faturamento Ano Anterior], [Faturamento Ano Anterior])
```
- `DIVIDE` é como a divisão `/`, mas devolve vazio em vez de erro quando o divisor é zero. O `.[Date]` usa a hierarquia de datas automática do Power BI.
- **Por que não usar só `SAMEPERIODLASTYEAR`:** a base começa em jun/2017 e termina em ago/2019, então os anos estão incompletos. A versão simples compara 12 meses de 2018 com 7 meses de 2017 (+97,6%) e 8 meses de 2019 com 12 meses de 2018 (−37,8%), números que enganam. As medidas acima comparam só os meses que existem nos dois anos.

**Valores esperados:** faturamento R$ 64.172.843, custo R$ 26.714.667, lucro R$ 37.458.176, margem 58,4%. Crescimento: 2018 = +2,5% (jun–dez/2018 contra jun–dez/2017) e 2019 = −12,9% (jan–ago/2019 contra jan–ago/2018).

## 2. Dashboard de Produção

**Melhorias:**
- **Principais motivos de parada:** a coluna `Ocorrência` tem 12 motivos. Um gráfico de barras com as horas paradas por motivo, em ordem decrescente, mostra onde agir primeiro.
- **Taxa de rejeição** e **produção por hora produtiva**, em cartões.
- **Ranking de operadores:** são 31 operadores. Uma tabela com quantidade aprovada, % de rejeição e disponibilidade por operador, com barras de dados (formatação condicional), mostra quem se destaca.

**Medidas** (as do curso se chamam `Quant. Aprovada`, `Quant. Rejeitada`, `Horas Produtivas`, `Horas Paradas`, `Disponibilidade` e `Qualidade`):
```dax
% Rejeição = DIVIDE([Quant. Rejeitada], [Quant. Aprovada] + [Quant. Rejeitada])

Produção por Hora = DIVIDE([Quant. Aprovada], [Horas Produtivas])

Horas Paradas por Motivo = CALCULATE(SUM('BaseProdução'[Total Horas]), KEEPFILTERS('BaseProdução'[Ocorrência] <> BLANK()))

Qtd Ocorrências = CALCULATE(COUNTROWS('BaseProdução'), KEEPFILTERS('BaseProdução'[Ocorrência] <> BLANK()))
```
- **Por que uma medida nova para os motivos:** a `Horas Paradas` do curso funciona no total, por mês e por operador, mas num gráfico por `Ocorrência` mostra o mesmo valor (8.890 h) em todas as barras. O filtro `Ocorrência <> BLANK()` dentro do `CALCULATE` **substitui** o filtro do motivo de cada barra. Com `KEEPFILTERS`, os dois filtros valem juntos.

**Valores esperados:** % de rejeição 0,68%; 99,6 peças aprovadas por hora produtiva; 8.823 ocorrências. Preparação de Máquina (3.736 h) e Controle de Qualidade (3.137 h) somam 77% das horas paradas. No ranking, Thays Castro lidera com 463.138 peças aprovadas.

## 3. Dashboard de RH

**Melhorias:**
- **Avaliação dos funcionários:** a coluna `Avaliação do Funcionário` (notas de 7 a 10) não é usada no gabarito. Mostre a avaliação média geral num cartão e por área num gráfico de barras.
- **Salário médio por cargo e por gênero:** uma análise de equidade salarial é um tema forte para portfólio. Nesta base, as mulheres têm salário médio maior que os homens em todos os cargos. Atenção: o cargo Diretor tem uma pessoa só, então a média dele é o salário dessa pessoa; considere deixá-lo de fora ou avisar no gráfico.
- **Tempo médio de casa** dos funcionários ativos.

**Medidas:**
```dax
Avaliação Média = AVERAGE(BaseFuncionarios[Avaliação do Funcionário])

Salário Médio = AVERAGE(BaseFuncionarios[Salario])

Tempo Médio de Casa (anos) =
AVERAGEX(
    FILTER(BaseFuncionarios, ISBLANK(BaseFuncionarios[Data de Demissao])),
    DATEDIFF(BaseFuncionarios[Data de Contratacao], TODAY(), DAY) / 365.25
)
```
O tempo de casa é calculado até a data de hoje, então o valor cresce com o passar do tempo.

**Valores esperados:** avaliação média 8,19 (Comercial é a área mais bem avaliada, com 8,40); salário médio R$ 6.708; tempo médio de casa de 12,5 anos (em 08/10/2026); 217 funcionários ativos.

## 4. Dashboard Financeiro

**Melhorias:**
- **Receita por forma de pagamento:** a base tem 4 formas (Pix, Cartão, Boleto e MercadoPago), mas o gabarito só mostra o % de PIX no texto. Um gráfico de barras com a receita por forma de pagamento completa essa informação.
- **Comparação entre anos:** os dados cobrem 2020 e 2021, e o gráfico de cascata soma os dois anos em cada mês. Uma segmentação por ano e um cartão com o crescimento da receita deixam a análise mais correta.
- **Despesas por banco:** um gráfico de barras com a medida `Despesas` por `Banco`.
- **Ticket médio** dos recebimentos.

**Medidas** (usam as medidas que o curso já cria: `Receita`, `Transações`):
```dax
Receita Ano Anterior = CALCULATE([Receita], SAMEPERIODLASTYEAR('Movimentações'[Data da Movimentacao].[Date]))

Crescimento Receita % = DIVIDE([Receita] - [Receita Ano Anterior], [Receita Ano Anterior])

Ticket Médio = DIVIDE([Receita], CALCULATE([Transações], 'Movimentações'[Tipo] = "Recebimento"))
```
Aqui a versão simples do crescimento funciona, porque 2020 e 2021 estão completos.

**Valores esperados:** receita de R$ 53,4 Mi em 2020 e R$ 41,2 Mi em 2021, crescimento de −22,8%; ticket médio de R$ 63.929 (2020) e R$ 47.988 (2021). O PIX responde por R$ 47,6 Mi da receita; o Nubank tem as maiores despesas (R$ 20,4 Mi).

## Depois de terminar

- **Imagens:** salve as suas versões em [imagens/](../imagens/), como no passo 5.
- **Link interativo (opcional):** quem tem acesso ao Power BI Service (exige conta de trabalho ou de estudante) pode usar a opção "Publicar na Web" e colocar no portfólio um link para o dashboard funcionando.
- **README:** acrescente nas seções dos projetos o que você fez a mais. O formato (Objetivo, Indicadores, Visuais, Técnicas, Arquivos) é o mesmo que vai para o portfólio.
