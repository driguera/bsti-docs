---
title: "DRE Gerencial"
sidebar_position: 1
---

# DRE Gerencial

O DRE Gerencial (Demonstração do Resultado do Exercício) mostra se o seu
negócio está dando lucro ou prejuízo em um determinado período. Ele reúne
todas as receitas e despesas registradas no sistema e apresenta o resultado
de forma estruturada, do faturamento bruto até o resultado operacional.

---

## Acessando o DRE

No menu, clique em **Relatórios → Financeiro / DRE**.

---

## Escolhendo o período

Escolha **Este mês** (padrão), **Mês anterior**, **Últimos 3 meses**,
**Este ano** ou **Personalizado**, com data inicial e final.

---

## Regime de competência vs regime de caixa

O BSTI oferece dois modos de apuração do DRE:

### Regime de Competência

Considera receitas e despesas no momento em que foram **geradas** —
independente de quando o dinheiro entrou ou saiu.

- Uma venda a prazo é contabilizada como receita na data da venda,
  mesmo que o cliente ainda não tenha pago
- Uma compra a prazo é contabilizada como despesa na data da compra,
  mesmo que o fornecedor ainda não tenha sido pago

Use esse regime para entender o resultado econômico real do período —
quanto você faturou e quanto custou, independente do fluxo de caixa.

### Regime de Caixa

Considera receitas e despesas apenas quando o dinheiro **efetivamente
entrou ou saiu**.

- Uma venda a prazo só aparece como receita quando a parcela é paga
  e a baixa é registrada
- Uma compra a prazo só aparece como despesa quando a parcela é paga

Use esse regime para entender a saúde financeira real — quanto dinheiro
de fato entrou e saiu no período.

:::tip Qual regime usar?

Use os dois e compare. O regime de competência mostra o resultado do
negócio. O regime de caixa mostra a liquidez. Uma empresa pode ter
lucro no competência e estar com caixa negativo (vendeu muito a prazo
mas ainda não recebeu) — ou ter caixa positivo e resultado negativo
(recebeu adiantamentos mas ainda não entregou os produtos).

:::

---

## Estrutura do DRE

Escolha o regime nos botões **Competência** e **Caixa**. Abaixo deles, a
tela lembra de onde vem cada número.

| Linha | Competência | Caixa |
|---|---|---|
| **Receita Bruta de Vendas** / **Receita Recebida** | Vendas finalizadas, pela data da venda, antes dos descontos | Dinheiro recebido de vendas à vista e de baixas de contas a receber |
| **(-) Descontos concedidos** | Descontos dados nas vendas | Não aparece |
| **(-) Devoluções de vendas** | Devoluções confirmadas, pela data da devolução | Mostrado para informação |
| **Receita Líquida** | Receita menos descontos e devoluções | Igual à receita recebida |
| **(-) Custo das Mercadorias Vendidas (CMV)** | Compras finalizadas, pela data da compra | Parcelas de compras pagas no período |
| **Lucro Bruto** | Receita Líquida − CMV | Receita Líquida − CMV |
| **(-) Despesas Operacionais** | Contas a pagar lançadas à mão, pelo vencimento, separadas pela **categoria da despesa** | As mesmas, pela data de pagamento |
| **Resultado Operacional** | Lucro Bruto − Despesas | Lucro Bruto − Despesas |
| **Margem Operacional** | Resultado ÷ Receita Líquida | Resultado ÷ Receita Líquida |

:::info O CMV aqui é o total comprado
O BSTI usa como CMV o valor das **compras** do período, e não o custo de
cada item vendido. Num mês em que você comprou muito para estoque, o CMV
sobe e o lucro bruto cai, mesmo que as vendas não tenham mudado. Olhe
períodos mais longos para essa diferença se equilibrar.
:::

As despesas aparecem separadas por categoria (aluguel, salários,
utilidades, marketing, impostos, manutenção e outras). Despesa sem
categoria entra em **Outras despesas**. Veja
[Contas a pagar](../financeiro/contas-a-pagar).

---

## Lendo o DRE na prática

**Margem Bruta**
```
Margem Bruta (%) = Lucro Bruto ÷ Receita Líquida × 100
```
Indica quanto por cento do faturamento sobra após pagar o custo das
mercadorias. Uma margem bruta de 40% significa que de cada R$ 100
vendidos, R$ 40 sobram para pagar as despesas e gerar lucro.

**Margem Operacional** (mostrada na tela)
```
Margem Operacional (%) = Resultado Operacional ÷ Receita Líquida × 100
```
Indica quanto sobra depois das compras e das despesas. Uma margem de 10%
significa que de cada R$ 100 vendidos, R$ 10 ficam como resultado.

---

## Para o DRE ser preciso

O DRE só reflete a realidade se os dados do sistema estiverem corretos.
Verifique:

**Vendas:** todas as vendas do período foram registradas e finalizadas?

**Compras:** as compras do período foram finalizadas com os custos
corretos?

**Despesas:** todas as despesas do período foram lançadas em Contas a
Pagar, com a categoria certa? Aluguel, energia, salários, impostos?

**Baixas:** os recebimentos e pagamentos foram baixados na data correta?
(especialmente importante no regime de caixa)

:::warning DRE distorcido

Se o DRE mostrar um lucro muito acima do esperado, verifique se há
despesas não lançadas. Se mostrar prejuízo inesperado, verifique se
há vendas não finalizadas ou custos incorretos. O DRE é um espelho —
se o reflexo parecer errado, o problema está nos dados de entrada.

:::

---

## Imprimindo o DRE

Clique em **🖨 Imprimir** para imprimir ou salvar em PDF pela janela de
impressão do navegador. O documento traz o período e o regime escolhidos.

---

## Boas práticas

**Analise o DRE mensalmente.** O DRE mensal é o principal termômetro
do negócio. Reserve um momento no início de cada mês para analisar
o resultado do mês anterior.

**Compare períodos.** Analise o DRE de meses consecutivos para
identificar tendências — faturamento crescendo ou caindo, despesas
aumentando, margem diminuindo.

**Lance todas as despesas.** Um DRE sem todas as despesas registradas
mostra lucro fictício. Despesas esquecidas não somem — elas aparecem
no extrato bancário e no caixa, criando inconsistências.
