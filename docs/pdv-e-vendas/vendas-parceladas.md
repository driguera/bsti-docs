---
title: "Vendas parceladas"
sidebar_position: 4
---

# Vendas parceladas

A forma **A prazo (crediário)** registra vendas em que o cliente paga
depois. O sistema divide o valor, gera uma conta a receber para cada
parcela e controla os vencimentos.

---

## Quando usar

- O cliente vai pagar depois (fiado, carnê, boleto combinado)
- A venda é dividida em parcelas com datas definidas
- Você quer controlar quanto cada cliente te deve

:::info Cartão parcelado na maquininha não é "a prazo"

O parcelamento na maquininha é entre o cliente e a operadora. Registre
como **Cartão Crédito** pelo total da venda.

:::

---

## Registrando uma venda a prazo

Dá para vender a prazo no **PDV**, na **Nova Venda** e ao **converter um
orçamento**.

1. Escolha o **cliente**. No PDV, troque o cliente consumidor pelo
   cliente de verdade: sem ele, você não sabe a quem cobrar
2. Adicione os itens
3. No pagamento, escolha **A prazo (crediário)**
4. Confira o **Valor** (pode ser só uma parte da venda, combinada com
   outra forma, como uma entrada em dinheiro)
5. Informe o número de **Parcelas** e a data do **1º Vencimento**
6. Clique em **+ Adicionar** e depois em **Finalizar**

---

## Como as parcelas são calculadas

O valor a prazo é dividido igualmente pelo número de parcelas. Se a
divisão não for exata, a **última parcela** absorve a diferença de
centavos. Os vencimentos são mensais, a partir do 1º vencimento.

**Exemplo:**
- Valor a prazo: R$ 100,00 em 3x, 1º vencimento em 15/01/2027
- Parcela 1: R$ 33,33, vence 15/01/2027
- Parcela 2: R$ 33,33, vence 15/02/2027
- Parcela 3: R$ 33,34, vence 15/03/2027

Cada parcela aparece em Contas a Receber com a descrição
*Pedido #0042 - Parcela 1/3*.

---

## Acompanhando as parcelas

As parcelas ficam em **Financeiro → Contas a Receber**. Lá você busca pelo
cliente e filtra pelo status (Em aberto, Vencido, Pago, Cancelado).

:::tip Identifique quem já deve antes de vender

Em **Cadastros → Pessoas**, a etiqueta **CR aberto** aparece ao lado de
quem tem parcelas em aberto. Confira antes de vender a prazo de novo para
o mesmo cliente.

:::

---

## Recebendo uma parcela

1. Em **Financeiro → Contas a Receber**, localize a parcela
2. Clique em **Dar Baixa**
3. Informe a **Data de Pagamento** e o **Tipo de Baixa** (Dinheiro, Banco
   ou Cartão). Para Banco e Cartão, escolha a **Conta**
4. Clique em **Confirmar Baixa**

A parcela passa para **Pago** e o valor entra no Caixa (dinheiro) ou na
conta bancária escolhida. Para cobrar por PIX, use o botão **PIX** na
linha da parcela, que mostra um QR Code com o valor exato. Veja
[Contas a receber](../financeiro/contas-a-receber).

Cada parcela é baixada separadamente. Se o cliente quiser quitar várias
de uma vez, dê baixa em cada uma.

---

## Parcelas vencidas

Parcelas com vencimento passado e ainda não pagas aparecem com o status
**Vencido**. O sistema não cobra o cliente sozinho: a cobrança é com
você.

---

## Cancelando ou desfazendo uma venda parcelada

- **Nenhuma parcela paga:** cancele a venda em **Vendas**. As parcelas em
  aberto são canceladas e os itens voltam ao estoque. Veja em
  [Fazendo uma venda](./fazendo-uma-venda).
- **Alguma parcela já paga:** o sistema não deixa cancelar. Use a
  [Devolução](../trocas-e-devolucoes/como-fazer-uma-devolucao). Nela, o
  valor devolvido abate primeiro as parcelas em aberto (da última para a
  primeira), e só o que passar da dívida é devolvido ao cliente.

A parcela de venda não pode ser cancelada direto em **Contas a
Receber**: use um dos caminhos acima.
