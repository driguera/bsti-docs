---
title: "Formas de ressarcimento"
sidebar_position: 2
---

# Formas de ressarcimento

Ao registrar uma devolução, você define como o cliente será ressarcido
pelo valor dos produtos devolvidos. O BSTI oferece quatro formas, cada uma
com um efeito diferente no financeiro. Cada devolução usa uma forma só.

:::info Valor reembolsado
Hoje o reembolso é o **valor dos itens devolvidos** (quantidade × valor
unitário), mostrado em **Total da Devolução**. Este artigo será atualizado
se essa regra mudar.
:::

---

## Formas disponíveis

### Dinheiro

O valor é devolvido em espécie ao cliente no ato da devolução.

**Efeito no sistema:**
- Lançamento de **saída no Caixa** no valor do ressarcimento

**Quando usar:** cliente quer o dinheiro de volta e você tem saldo
disponível no caixa para devolver.

---

### Transferência Bancária

O valor é devolvido ao cliente por PIX, TED ou depósito. Escolha a **Conta
bancária de destino**, de onde o dinheiro sai.

**Efeito no sistema:**
- Lançamento de **saída** no Extrato Bancário da conta escolhida

**Quando usar:** devolução de compras pagas por transferência ou PIX,
ou quando o valor é alto demais para devolver em dinheiro físico.

---

### Crédito na Loja

O valor fica registrado como **saldo de crédito** na conta do cliente
no sistema. Ele pode usar esse crédito como forma de pagamento em
compras futuras: no PDV, na Nova Venda ou na conversão de orçamento.

**Efeito no sistema:**
- Nenhuma saída financeira imediata
- O saldo de crédito do cliente é incrementado pelo valor da devolução
- O crédito fica disponível para uso na próxima compra

**Quando usar:** cliente prefere trocar por outro produto, vai voltar
para comprar, ou quando você quer evitar saída de caixa.

Saiba mais em [Crédito na loja](./credito-na-loja).

---

### Estorno de CR

Cancela parcelas em aberto da venda original em vez de devolver dinheiro.
Só aparece habilitado na devolução **vinculada a uma venda**.

O valor da devolução precisa bater **exatamente** com a soma de uma ou
mais parcelas em aberto daquela venda. Quando bate, o sistema mostra
**"Serão canceladas N parcela(s) em aberto totalizando R$ X."**

**Efeito no sistema:**
- As parcelas indicadas são canceladas em Contas a Receber
- Nenhum dinheiro sai: o cliente simplesmente deixa de dever

**Quando usar:** a venda foi a prazo e o cliente ainda tem parcelas a
pagar.

:::warning O valor precisa fechar com as parcelas
O sistema não divide parcela. Se o valor não corresponde a um conjunto de
parcelas em aberto, aparece **"O valor da devolução não corresponde
exatamente a um conjunto de parcelas em aberto. Escolha outra forma de
reembolso."** Nesse caso, use **Crédito na Loja**, por exemplo.
:::

---

## Comparativo rápido

| Forma | Sai dinheiro do caixa? | Sai da conta bancária? | Gera crédito para o cliente? | Cancela parcelas? |
|---|---|---|---|---|
| **Dinheiro** | ✅ Sim | | | |
| **Transferência Bancária** | | ✅ Sim | | |
| **Crédito na Loja** | | | ✅ Sim | |
| **Estorno de CR** | | | | ✅ Sim |

---

## Como escolher a forma correta

**O cliente quer o dinheiro de volta e pagou à vista em dinheiro ou PIX:**
use Dinheiro ou Transferência Bancária, conforme o cliente pagou.

**O cliente vai trocar por outro produto ou voltar para comprar:**
use Crédito na Loja: você preserva o caixa e o cliente tem incentivo
para voltar.

**A venda foi parcelada a prazo e há parcelas em aberto:**
use Estorno de CR, se o valor fechar com as parcelas. Se não fechar, use
Crédito na Loja.

**O valor é alto e você não tem caixa suficiente:**
use Crédito na Loja ou Transferência Bancária para preservar o caixa.

---

## Próximo passo

Entenda como o crédito na loja funciona e como o cliente pode usá-lo
nas próximas compras.

➡️ [Crédito na loja](./credito-na-loja)
