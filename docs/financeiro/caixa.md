---
title: "Caixa"
sidebar_position: 3
---

# Caixa

O **Caixa** mostra o dinheiro em espécie que entrou e saiu do seu negócio
num período, com o saldo dia a dia. Os lançamentos são feitos sozinhos
pelo sistema, a partir das vendas, compras, recebimentos e pagamentos em
dinheiro. A tela é de consulta: não há lançamento manual no caixa.

---

## Acessando o caixa

No menu, clique em **Financeiro → Caixa**.

1. Escolha a **data inicial** e a **data final** (o padrão é do dia 1º do
   mês até hoje)
2. Clique em **Consultar**

---

## O que entra e o que sai do caixa

Só movimentos em **dinheiro** passam pelo caixa. PIX, cartão e cheque vão
para a conta bancária escolhida e aparecem no
[Extrato Bancário](./contas-bancarias).

| Crédito (entra) | Débito (sai) |
|---|---|
| Venda finalizada com pagamento em dinheiro (já descontado o troco) | Compra finalizada paga em dinheiro |
| Baixa de conta a receber com tipo **Dinheiro** | Baixa de conta a pagar com tipo **Dinheiro** |
| Cancelamento de compra paga em dinheiro (o valor volta) | Cancelamento de venda paga em dinheiro (o valor sai) |
| | Devolução reembolsada em dinheiro |

---

## Entendendo a tela

| Coluna | O que mostra |
|---|---|
| **Data** | Dia do lançamento |
| **Descrição** | O que gerou o lançamento, como o número da venda ou da parcela |
| **Origem** | De onde veio, por exemplo **Rec. CR** (recebimento de conta a receber) ou **Pag. CP** (pagamento de conta a pagar) |
| **Crédito** | Valor que entrou |
| **Débito** | Valor que saiu |
| **Saldo** | Saldo acumulado depois do lançamento |

A primeira linha, **Saldo Anterior**, é o saldo acumulado até o dia
anterior à data inicial. A última, **Totais do Período**, soma créditos e
débitos e mostra o saldo final. Saldos negativos aparecem em vermelho.

Clique em **🖨 Imprimir** para imprimir o período consultado.

---

## Fechamento do dia

O BSTI não tem abertura e fechamento formal de caixa. Para conferir o dia:

1. Consulte o caixa com data inicial e final iguais a hoje
2. Compare o saldo final com o dinheiro na gaveta
3. Se houver diferença, revise as vendas e baixas do dia

:::info Sangria, suprimento e depósito
Ainda não há como lançar à mão retiradas, reforços de troco ou depósitos
do caixa no banco. Anote essas movimentações por fora para não se perder
na conferência.
:::

---

## Caixa x Contas bancárias

| | Caixa | Conta bancária |
|---|---|---|
| **Representa** | Dinheiro em espécie | Dinheiro no banco |
| **Recebe** | Vendas, compras e baixas em **dinheiro** | Vendas, compras e baixas em **PIX, cartão, cheque** ou tipo **Banco/Cartão** |
| **Onde consultar** | **Financeiro → Caixa** | **Financeiro → Extrato Bancário** |

---

## Caixa no DRE

No **regime de caixa**, o DRE considera receitas e despesas pela data do
recebimento e do pagamento. Veja [DRE Gerencial](../relatorios/dre-gerencial).

---

## Boas práticas

**Confira o caixa todo dia.** Diferença pequena encontrada no mesmo dia é
fácil de explicar.

**Dê baixa com o tipo certo.** Recebeu em dinheiro, escolha **Dinheiro**
na baixa. Recebeu no banco, escolha **Banco**. É isso que coloca o valor
no lugar certo.

---

## Próximo passo

➡️ [Contas bancárias](./contas-bancarias)
