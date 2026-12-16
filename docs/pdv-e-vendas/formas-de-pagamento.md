---
title: "Formas de pagamento"
sidebar_position: 2
---

# Formas de pagamento

O BSTI aceita várias formas de pagamento na mesma venda, no PDV, na Nova
Venda e na conversão de orçamento. Cada forma tem um destino diferente
no financeiro. Entender isso evita diferença no caixa e no banco.

---

## Formas disponíveis

| Forma | O que pedir na tela | Para onde vai o valor |
|---|---|---|
| **Dinheiro** | **Recebido (R$)**, opcional, para calcular o troco | **Caixa** |
| **PIX** | **Conta de destino** | **Conta bancária** escolhida |
| **Cartão Débito** | **Conta de destino** | **Conta bancária** escolhida |
| **Cartão Crédito** | **Conta de destino** | **Conta bancária** escolhida |
| **Cheque** | **Conta de destino** | **Conta bancária** escolhida |
| **A prazo (crediário)** | **Parcelas** e **1º Vencimento** | **Contas a Receber**, uma conta por parcela |
| **Crédito na Loja** | Nada além do valor | Desconta do saldo de crédito do cliente |

A opção **Crédito na Loja** só aparece quando o cliente escolhido tem
saldo. O valor não pode passar do saldo disponível.

---

## Dinheiro e troco

Informe no **Valor** quanto da venda será pago em dinheiro e, em
**Recebido (R$)**, quanto o cliente entregou. O sistema mostra o
**Troco** na hora.

**Exemplo:**
- Total da venda: R$ 73,50
- Valor: R$ 73,50
- Recebido: R$ 80,00
- Troco: R$ 6,50

O caixa registra só o valor da venda (R$ 73,50), não o que foi recebido.

---

## PIX, cartão e cheque

Essas formas pedem a **Conta de destino**: a conta bancária onde o
dinheiro vai cair. O lançamento aparece no
**Financeiro → Extrato Bancário** dessa conta, e não no Caixa.

Por isso, cadastre antes as suas contas em
**Financeiro → Contas Bancárias**. Veja em
[Contas bancárias](../financeiro/contas-bancarias).

:::info Cartão parcelado na maquininha

O parcelamento feito na maquininha é entre o cliente e a operadora. No
BSTI, registre como **Cartão Crédito** pelo valor total da venda.

:::

No PIX, depois de finalizar, o sistema mostra o QR Code da cobrança. Veja
em [Pagamento com PIX](./pagamento-com-pix).

---

## A prazo (crediário)

O cliente leva agora e paga depois. Informe o número de **Parcelas** e a
data do **1º Vencimento**. Ao finalizar, o sistema cria uma conta a
receber para cada parcela, com vencimentos mensais. Veja em
[Vendas parceladas](./vendas-parceladas).

---

## Dividindo o pagamento

Para combinar formas (parte em dinheiro, parte no cartão, por exemplo):

1. Escolha a primeira forma, ajuste o **Valor** e clique em
   **+ Adicionar**
2. Escolha a próxima forma: o campo **Valor** já vem com o que falta.
   Clique em **+ Adicionar** de novo
3. Repita até aparecer **✓ Completo**

**Exemplo:**
- Total da venda: R$ 200,00
- Dinheiro: R$ 50,00
- Cartão Débito: R$ 150,00
- ✓ Completo

Para tirar uma forma da lista, clique no **✕** dela. O sistema não deixa
adicionar um valor maior do que o que falta pagar.

---

## Corrigindo a forma de pagamento

Depois de finalizada, a venda não pode ser editada. Se a forma de
pagamento ficou errada, cancele a venda e faça de novo. Veja em
[Fazendo uma venda](./fazendo-uma-venda).

:::tip Antes de finalizar, revise

Confira a lista de pagamentos e a conta de destino de cada um antes de
clicar em **Finalizar**.

:::
