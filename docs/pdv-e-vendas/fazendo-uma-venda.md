---
title: "Fazendo uma venda"
sidebar_position: 1
---

# Fazendo uma venda

O BSTI tem duas telas de venda: o **PDV**, feito para o balcão, e a
**Nova Venda**, para pedidos que você monta com calma ou deixa salvos
para terminar depois. As duas aceitam as mesmas formas de pagamento,
inclusive a prazo.

---

## PDV ou Nova Venda?

| Situação | PDV | Nova Venda |
|---|---|---|
| Venda rápida no balcão | ✅ | |
| Começa com o cliente consumidor já escolhido | ✅ | |
| Leitor de código de barras | ✅ | |
| Venda a prazo, com parcelas | ✅ | ✅ |
| Pagamento dividido em várias formas | ✅ | ✅ |
| Guardar a venda como rascunho para terminar depois | | ✅ |
| Observações no pedido | | ✅ |

---

## Vendendo pelo PDV

No menu superior, clique em **PDV**. O cursor já fica no campo de busca
de produtos.

### 1. Adicione os itens

- **Busca:** digite parte da descrição ou o código e escolha na lista
  (**↓ ↑** e **Enter** funcionam).
- **Catálogo:** tecle **F2** ou clique em **📋 Catálogo** para ver todos
  os itens por categoria.
- **Código de barras:** se o parâmetro de leitura de GTIN estiver ligado,
  clique em **📷 GTIN** e passe o leitor. Cada leitura adiciona o item.
- **Item novo:** se o item não existir, use **Cadastrar item rápido** na
  lista de busca.

Veja os detalhes em [Buscar itens e o catálogo (F2)](./buscando-itens-e-catalogo).

No carrinho, ajuste a **Qtd.** e o desconto do item (**Disc.%**). Para remover, clique em **✕**. Logo abaixo ficam o
**Desc. total %** (ou em R$), o **Subtotal** e o **Total**.

### 2. Confira o cliente

O PDV começa com o **cliente consumidor** configurado nos parâmetros.
Para identificar o cliente, clique em **Trocar** ou tecle **F3**. Veja em
[Buscar e cadastrar clientes na hora da venda](../cadastros/buscando-e-cadastrando-pessoas).

Com o cliente escolhido, o PDV aplica a **tabela de preços** dele, mostra
o saldo de **crédito na loja** e, se o programa de fidelidade estiver
ativo, a opção **Usar pontos nesta compra**.

### 3. Informe o pagamento

No painel **Pagamento**:

1. Escolha a **Forma**
2. Confira o **Valor** (vem com o que falta pagar)
3. Preencha o que a forma pedir: **Recebido (R$)** no dinheiro (para o
   troco), **Conta de destino** no PIX, cartão e cheque, **Parcelas** e
   **1º Vencimento** na venda a prazo
4. Clique em **+ Adicionar**

Repita para dividir o pagamento. O painel mostra **Restante** até o total
ser coberto e **✓ Completo** quando fecha. Veja
[Formas de pagamento](./formas-de-pagamento).

### 4. Finalize

Clique em **Finalizar · R$ total**. O botão só libera com pelo menos um
item e o pagamento completo.

Ao finalizar, o sistema grava tudo de uma vez:

- registra a venda com data, hora e usuário;
- tira as quantidades do estoque;
- lança o dinheiro no **Caixa** e o PIX, cartão e cheque na **conta
  bancária** escolhida;
- gera as **contas a receber**, se houver parcela a prazo;
- desconta o crédito na loja usado e movimenta os pontos de fidelidade.

Venda, estoque, financeiro e parcelas são gravados juntos: se der erro,
nada disso fica pela metade.

Em seguida abre a janela **Venda #X finalizada**, para imprimir o cupom,
enviar pelo WhatsApp ou começar a próxima venda com **Enter**. Veja
[Depois de finalizar a venda](./depois-de-finalizar-a-venda).

---

## Vendendo pela Nova Venda

No menu superior, clique em **Vendas** e depois em **+ Nova Venda**. A
tela é dividida em blocos numerados:

1. **Cliente:** busque pelo nome, CPF/CNPJ ou telefone, use **F3** para
   o Localizar ou cadastre na hora. A tabela de preços do cliente é
   aplicada sozinha
2. **Itens:** busca, catálogo (**F2**) e cadastro rápido, como no PDV
3. **Desconto:** em % ou em R$ sobre o total
4. **Resumo:** subtotal, descontos e total
5. **Pagamento:** igual ao PDV (Forma, Valor, Recebido, Conta de destino,
   Parcelas e 1º Vencimento)

E ainda um campo de **Observações**.

Enquanto falta algo, o bloco **Para finalizar:** mostra o que resolver,
como *Selecione um cliente* ou *Complete o pagamento*. Veja em
[Buscar itens e o catálogo (F2)](./buscando-itens-e-catalogo).

### Salvando como rascunho

Clique em **Salvar Rascunho** para guardar o pedido e terminar depois. Ele
fica na lista de Vendas com o status **Rascunho**.

:::warning Rascunho não movimenta nada

Um rascunho não tira estoque nem lança nada no financeiro. Isso só
acontece quando a venda é **finalizada**.

:::

Depois de finalizada, a venda não pode mais ser editada. Na tela da venda
aparecem **🖨 Imprimir Cupom**, **Enviar no WhatsApp** e **Cancelar
venda**.

---

## Cancelando uma venda

Use o cancelamento para desfazer uma venda **finalizada** que não deveria
existir: venda lançada por engano, cliente desistiu antes de pagar, PIX que
não caiu.

1. Em **Vendas**, clique em **Cancelar** na linha da venda (ou em
   **Cancelar venda** dentro dela)
2. Informe o **Motivo** (de 3 a 200 caracteres)
3. Clique em **Cancelar venda**

O cancelamento desfaz tudo o que a venda fez:

- devolve os itens ao estoque;
- tira do caixa e da conta bancária o que tinha entrado;
- devolve ao cliente o crédito na loja que ele usou;
- cancela as parcelas a prazo em aberto;
- estorna os pontos de fidelidade.

:::warning Quando o cancelamento é bloqueado

O sistema **não deixa cancelar** quando:

- **alguma parcela já foi recebida.** Nesse caso, use a
  [Devolução](../trocas-e-devolucoes/como-fazer-uma-devolucao) para
  reembolsar o cliente;
- **a venda já tem uma devolução registrada.** Cancele a devolução antes
  ou resolva tudo pela Devolução.

:::

O cancelamento não pode ser desfeito. Para corrigir uma venda finalizada,
cancele e faça outra com os dados certos.

:::info Pontos já gastos

Se o cliente já usou em outra compra os pontos que ganhou nessa venda, o
saldo dele não fica negativo: o sistema estorna só o que ainda está
disponível.

:::

---

## Acompanhando as vendas

Na lista de **Vendas** você vê número, data, cliente, total, forma de
pagamento e status. Use os filtros:

- **Busca:** por cliente ou número
- **Status:** Rascunho, Finalizado ou Cancelado
- **Período:** data inicial e final

Na linha de cada venda finalizada ficam os botões **Devolver** (abre uma
devolução já ligada à venda) e **Cancelar**.
