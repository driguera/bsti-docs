---
title: "Crédito na loja"
sidebar_position: 3
---

# Crédito na loja

O crédito na loja é um saldo em reais guardado no cadastro do cliente, que
ele usa como forma de pagamento nas próximas compras. Ele nasce de uma
devolução reembolsada com **Crédito na Loja**: o cliente fica com o valor
e nada sai do seu caixa.

---

## Como o crédito é gerado

Ao salvar uma devolução com a forma de reembolso **Crédito na Loja**, o
valor reembolsado é somado ao saldo de crédito do cliente.

Exemplo: o cliente devolveu R$ 80,00 em produtos de uma venda à vista. O
saldo de crédito dele passa a ter R$ 80,00 a mais.

Se a venda foi a prazo e ainda tem parcelas em aberto, a devolução abate
essas parcelas primeiro, e só o que sobrar vira crédito.

:::warning Cliente consumidor não recebe crédito
O **cliente consumidor** (de balcão) não pode receber crédito na loja: o
saldo ficaria disponível para qualquer pessoa no balcão. Para dar crédito,
a devolução precisa ser de um cliente identificado.
:::

Veja [Como fazer uma devolução](./como-fazer-uma-devolucao).

---

## Vendo o saldo do cliente

Ao escolher o cliente no **PDV**, na **Nova Venda** ou num **orçamento**,
o sistema mostra **💰 Crédito disponível: R$ X**, se ele tiver saldo.

:::info Onde o saldo não aparece
O saldo não aparece no cadastro do cliente em **Cadastros → Pessoas**, e
ainda não há uma tela com o histórico de uso do crédito. Para consultar,
comece uma venda e selecione o cliente.
:::

---

## Usando o crédito numa compra

O crédito funciona como uma forma de pagamento. A opção **Crédito na Loja
(saldo: R$ X)** só aparece na lista de formas quando o cliente
selecionado tem saldo.

1. Selecione o cliente
2. Adicione os itens normalmente
3. Na parte de pagamento, escolha **Crédito na Loja**
4. Informe quanto do crédito será usado (até o saldo disponível)
5. Se o crédito não cobrir tudo, adicione outra forma para o restante
6. Finalize a venda

Funciona igual no **PDV**, na **Nova Venda** e na **conversão de
orçamento em venda**. Se você tentar usar mais do que o saldo, o sistema
avisa **"Saldo de crédito insuficiente."**

Ao finalizar, o valor usado é descontado do saldo do cliente.

---

## Pagamento combinado

Se o saldo é de R$ 50,00 e a compra é de R$ 120,00, use os R$ 50,00 em
**Crédito na Loja** e os R$ 70,00 restantes em dinheiro, cartão ou PIX.

Se a compra for menor que o saldo, use só o necessário. O que sobra fica
para a próxima compra. O crédito não expira.

---

## Cancelamento de venda paga com crédito

Se você cancelar uma venda em que o cliente usou crédito na loja, o valor
usado volta para o saldo dele.

## Cancelamento da devolução que gerou o crédito

Se você cancelar uma devolução reembolsada em crédito na loja, o crédito
que ela gerou sai do saldo do cliente. Se ele já usou esse crédito, no
todo ou em parte, o sistema **não deixa cancelar** a devolução.

---

## Crédito e pontos de fidelidade

Compras pagas com crédito na loja geram pontos de fidelidade normalmente:
os pontos são calculados sobre o valor total da venda, qualquer que seja a
forma de pagamento.

---

## Boas práticas

**Ofereça o crédito como primeira opção de reembolso.** O caixa não é
afetado e o cliente tem motivo para voltar.

**Avise o cliente do saldo.** Ao salvar a devolução, diga o valor que ficou
de crédito. Cliente que não sabe que tem crédito não volta para usar.
