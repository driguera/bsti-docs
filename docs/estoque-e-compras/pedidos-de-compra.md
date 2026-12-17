---
title: "Pedidos de compra"
sidebar_position: 4
---

# Pedidos de compra

A compra registra a entrada de mercadoria: de quem você comprou, o que
chegou, quanto custou e como pagou. Ao finalizar, o sistema soma as
quantidades no estoque e lança o pagamento no financeiro, tudo de uma vez.

---

## Criando uma compra

No menu, clique em **Compras** e depois em **+ Nova Compra**. A tela tem
estes blocos:

### Fornecedor

Busque pelo nome, CPF/CNPJ ou telefone, ou aperte **F3** para abrir a tela
**Localizar**. Só aparecem cadastros do tipo **Fornecedor**. Se ele ainda
não existir, use o cadastro rápido, sem sair da compra. Veja
[Buscar e cadastrar clientes na hora da venda](../cadastros/buscando-e-cadastrando-pessoas).

### Nota Fiscal

Informe **NF Número** e **NF Série**, se houver. Os dois são opcionais e
aparecem na coluna **NF** da lista de compras.

### Itens

Busque o item pelo nome ou código, ou aperte **F2** para abrir o catálogo.
Em cada linha, informe a **Qtd.** e o **Preço Unit.**, que é o custo
unitário da nota.

Abaixo de cada item o sistema mostra o **Último custo** pago (valor, data e
número da compra). Se o item nunca foi comprado, aparece **"Sem compra
anterior, informe o custo"**. Veja
[Buscar itens e o catálogo (F2)](../pdv-e-vendas/buscando-itens-e-catalogo).

:::tip Frete e outras despesas
Se quiser que o frete entre no custo dos itens, some a parte de cada um ao
preço unitário antes de informar.
:::

### Desconto

Desconto sobre o total da compra, em **Desconto %** ou **Desconto R$**.

### Pagamento

Escolha uma **Forma de Pagamento**:

| Forma | O que acontece ao finalizar |
|---|---|
| **Dinheiro** | Saída no **Caixa** |
| **PIX**, **Cartão Débito**, **Cartão Crédito**, **Cheque** | Saída na **Conta bancária** escolhida (obrigatória) |
| **A Prazo** | Gera as parcelas em **Contas a Pagar** |

Na compra **A Prazo**, informe o **Nº de Parcelas** (até 120) e o
**Vencimento da 1ª Parcela**. As demais vencem no mesmo dia dos meses
seguintes. A compra aceita uma forma de pagamento por vez.

### Observações

Texto livre, para seu controle.

---

## Salvar Rascunho ou Finalizar Compra

**Salvar Rascunho** guarda a compra para terminar depois. O rascunho não
mexe no estoque nem no financeiro e pode ser editado ou cancelado.

**Finalizar Compra** confirma a compra. Se faltar algo, o bloco
**Para finalizar:** mostra o que é preciso, por exemplo:

- **"Selecione um fornecedor."**
- **"Adicione ao menos um item."**
- **"Informe o custo de todos os itens."**
- **"Escolha a conta bancária."**
- **"Informe a data da 1ª parcela."**

Ao finalizar, numa operação só:

- As quantidades **entram no estoque**
- O pagamento é lançado no **Caixa**, na **conta bancária** ou em
  **Contas a Pagar**, conforme a forma escolhida
- A compra passa a **Finalizado** e não pode mais ser editada

Se algo der errado no meio, nada é gravado. Você não fica com estoque
lançado sem o financeiro, nem o contrário.

A data da compra é o dia em que ela é salva ou finalizada. Não dá para
informar outra data.

:::info A compra não muda o custo do cadastro
O custo digitado no cadastro do item não é alterado pela compra. O
cadastro mostra, só para consulta, o **Custo médio ponderado** e o
**Último custo**, calculados a partir das compras finalizadas.
:::

---

## Cancelando uma compra

Na lista de **Compras**, compras finalizadas têm o botão **Cancelar**.
Informe o **Motivo** (obrigatório, até 200 caracteres) e confirme.

O cancelamento:

- **Retira do estoque** o que a compra tinha somado
- **Devolve** ao caixa ou à conta bancária o valor pago à vista
- **Cancela** as parcelas em aberto em Contas a Pagar
- Mantém a compra na lista com status **Cancelado**

:::warning Compra com parcela paga não pode ser cancelada
Se alguma parcela da compra já foi paga em Contas a Pagar, o sistema não
deixa cancelar. Resolva antes com o fornecedor.
:::

:::info Estoque negativo após o cancelamento
Se parte do que entrou já foi vendida, o item pode ficar negativo. O
sistema avisa quantos itens ficaram negativos. Confira e, se preciso,
ajuste o estoque.
:::

Um **rascunho** pode ser cancelado pelo botão **Cancelar rascunho**, dentro
da compra. Ele só muda de status, já que não tinha mexido em nada.

---

## A lista de compras

A lista mostra número, data, fornecedor, NF, total, forma de pagamento e
status. Dá para buscar por fornecedor ou número, filtrar por status
(**Rascunho**, **Finalizado**, **Cancelado**) e por período. Clique na
linha para abrir a compra.

---

## Compras no DRE

O DRE Gerencial usa as compras como **CMV** (custo das mercadorias
vendidas):

- **Regime de competência:** soma as compras finalizadas pela data da
  compra
- **Regime de caixa:** soma o que foi efetivamente pago no período

Veja [DRE Gerencial](../relatorios/dre-gerencial).

---

## Boas práticas

**Finalize quando a mercadoria chegar, não quando pagar.** Na compra a
prazo, as parcelas já ficam com os vencimentos certos.

**Use o custo da nota.** O custo médio e o DRE dependem dele.

**Não deixe rascunhos esquecidos.** Rascunho antigo quer dizer estoque
desatualizado. Finalize ou cancele.

---

## Próximo passo

➡️ [Estoque mínimo e alertas](./estoque-minimo-e-alertas)
