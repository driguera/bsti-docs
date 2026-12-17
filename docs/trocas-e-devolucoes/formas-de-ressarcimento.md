---
title: "Formas de ressarcimento"
sidebar_position: 2
---

# Formas de ressarcimento

Ao registrar uma devolução, você define como o cliente recebe de volta o
valor dos produtos devolvidos. O BSTI oferece quatro formas, cada uma com
um efeito diferente no financeiro.

:::info Quanto o cliente recebe
Na devolução vinculada a uma venda, o valor é o que o cliente **pagou**
pelos itens, com o desconto da venda já rateado. Se a venda ainda tem
parcelas em aberto, esse valor **abate primeiro a dívida** e só o que
sobrar sai pela forma escolhida. Veja
[Como fazer uma devolução](./como-fazer-uma-devolucao).
:::

---

## Formas disponíveis

### Dinheiro

O valor é devolvido em espécie ao cliente no ato da devolução.

**Efeito no sistema:**
- Lançamento de **saída no Caixa** no valor do reembolso

**Quando usar:** cliente quer o dinheiro de volta e você tem saldo no
caixa para devolver.

---

### Transferência Bancária

O valor é devolvido ao cliente por PIX, TED ou depósito. Escolha a **Conta
bancária de saída**, de onde o dinheiro sai.

**Efeito no sistema:**
- Lançamento de **saída** no Extrato Bancário da conta escolhida

**Quando usar:** devolução de compras pagas por transferência ou PIX,
ou quando o valor é alto demais para devolver em dinheiro físico.

---

### Crédito na Loja

O valor fica registrado como **saldo de crédito** do cliente. Ele usa esse
crédito como forma de pagamento em compras futuras: no PDV, na Nova Venda
ou na conversão de orçamento.

**Efeito no sistema:**
- Nenhuma saída financeira imediata
- O saldo de crédito do cliente aumenta pelo valor do reembolso

**Quando usar:** cliente prefere trocar por outro produto, vai voltar
para comprar, ou quando você quer evitar saída de caixa.

:::warning Não vale para o cliente consumidor
Para o **cliente consumidor** (o cliente de balcão definido em **Admin →
Parâmetros**), o botão **Crédito na Loja** fica bloqueado. Um crédito
nesse cadastro poderia ser usado por qualquer pessoa no balcão. Devolva em
dinheiro ou transferência.
:::

Saiba mais em [Crédito na loja](./credito-na-loja).

---

### Estorno de CR

Abate as parcelas em aberto da venda original em vez de devolver
dinheiro: o cliente simplesmente passa a dever menos. Só existe na
devolução **vinculada a uma venda** que ainda tem parcelas em aberto
(**Em Aberto** ou **Vencido**).

O abatimento começa pela **última parcela** e vai para a primeira. A
parcela coberta por inteiro é cancelada; a coberta só em parte tem o valor
reduzido. Qualquer valor funciona: não precisa fechar com parcelas
inteiras.

**Efeito no sistema:**
- As parcelas abatidas são canceladas ou reduzidas em Contas a Receber
- Nenhum dinheiro sai do caixa ou do banco

**Quando é escolhida:** o sistema escolhe sozinho.

- **A devolução cabe inteira na dívida:** a forma fica travada em
  **Estorno de CR**, e as outras ficam bloqueadas.
- **A devolução passa da dívida:** as parcelas em aberto são abatidas do
  mesmo jeito, e você escolhe **Dinheiro**, **Transferência Bancária** ou
  **Crédito na Loja** para devolver o restante. A tela mostra **"4. Forma
  de Reembolso — como devolver R$ X"**, e na lista a devolução aparece
  como, por exemplo, **"Dinheiro + abatimento"**.
- **A venda não tem parcelas em aberto:** **Estorno de CR** fica
  bloqueado.

---

## Comparativo rápido

| Forma | Sai dinheiro do caixa? | Sai da conta bancária? | Gera crédito para o cliente? | Abate parcelas? |
|---|---|---|---|---|
| **Dinheiro** | ✅ Sim | | | |
| **Transferência Bancária** | | ✅ Sim | | |
| **Crédito na Loja** | | | ✅ Sim | |
| **Estorno de CR** | | | | ✅ Sim |

Em venda a prazo com parcelas em aberto, o abatimento acontece **sempre
antes**, qualquer que seja a forma do restante.

---

## Como escolher a forma correta

**O cliente pagou à vista e quer o dinheiro de volta:** use Dinheiro ou
Transferência Bancária, conforme ele pagou.

**O cliente vai trocar por outro produto ou voltar para comprar:** use
Crédito na Loja (se ele estiver identificado, e não como cliente
consumidor). Você preserva o caixa e ele tem motivo para voltar.

**A venda foi a prazo e ainda há parcelas em aberto:** não precisa
escolher nada para a dívida: o sistema abate as parcelas. Escolha a forma
só para o que passar dela, se passar.

**O valor é alto e você não tem caixa suficiente:** use Crédito na Loja ou
Transferência Bancária.

---

## Próximo passo

Entenda como o crédito na loja funciona e como o cliente pode usá-lo nas
próximas compras.

➡️ [Crédito na loja](./credito-na-loja)
