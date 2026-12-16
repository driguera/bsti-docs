---
title: "Buscar itens e o catálogo (F2)"
sidebar_position: 8
---

# Buscar itens e o catálogo (F2)

No PDV, na Nova Venda, no Orçamento, na Nova Compra e na Nova Devolução
os produtos entram pelo mesmo campo de busca. Quando você não lembra o
nome, o **catálogo (F2)** mostra todos os itens por categoria. Nesta
página você também vê como funciona a quantidade fracionada e o aviso
**Para finalizar**, que lista o que falta antes de concluir.

---

## Buscando pelo campo

Digite pelo menos **2 caracteres** da descrição ou o código do item. A
busca funciona por palavras: `bat 60` encontra *BATERIA HELIAR 60AH*.

- **↓** e **↑** andam pela lista
- **Enter** adiciona o item destacado
- **Esc** fecha a lista

O Enter só adiciona quando a lista já mostra o resultado do que está
escrito no campo. Se você digitar rápido e teclar Enter antes da lista
atualizar, nada é adicionado por engano.

Se o item não existir, a lista oferece **Cadastrar item rápido** (no PDV,
na Nova Venda, no Orçamento e na Nova Compra). Ele pede só descrição,
preço de venda e unidade. Complete o cadastro depois, em
**Cadastros → Itens**.

---

## Catálogo de itens (F2)

Abra o catálogo de três jeitos:

- tecle **F2**
- clique no botão **📋 Catálogo**, ao lado do campo de busca
- clique em **Não achou? Ver catálogo (F2)** no rodapé da lista

No catálogo você encontra:

| Recurso | Para que serve |
|---|---|
| **Campo de busca** | Descrição ou código de barras |
| **Botões de categoria** | Mostram só os itens de uma categoria ativa (**Todas** volta ao normal) |
| **Estoque** | Fica em vermelho quando está zerado ou negativo |
| **Preço** | Preço de venda do item |
| **Paginação** | 50 itens por página |

Para adicionar, clique em **Adicionar**, dê um duplo clique na linha ou
destaque com **↓ ↑** e tecle **Enter**. O catálogo fecha e o item entra
na tela. Para o próximo item, tecle **F2** de novo.

:::tip O F2 não funciona?

O F2 só abre o catálogo quando a tela ainda pode ser editada e não há
outra janela aberta. Em uma venda ou compra já finalizada ele não faz
nada.

:::

---

## Na compra: o último custo

Na **Nova Compra**, o sistema sugere o custo que você pagou da última vez,
nunca o preço de venda.

- **No catálogo**, a coluna **Preço** vira **Último custo**. Item que
  nunca foi comprado aparece com **—**.
- **Ao adicionar o item**, o custo já vem preenchido com o último valor
  pago, e logo abaixo da descrição aparece, por exemplo:
  *Último custo: R$ 42,50 em 03/12/2026 (compra #0012)*.
- **Item sem compra anterior** entra com custo **R$ 0,00**, o campo fica
  com borda amarela e aparece o aviso *Sem compra anterior, informe o
  custo*.

:::warning Confira o custo da nota

O último custo é só uma sugestão. Se o fornecedor mudou o preço, corrija
o valor antes de finalizar. A compra não finaliza enquanto houver item com
custo zero.

:::

O último custo considera apenas **compras finalizadas**. Rascunhos e
compras canceladas não contam.

---

## Quantidade inteira ou fracionada

Cada item tem no cadastro a opção **Vende fracionado (kg, litro,
metro…)**. Ela define o que o campo **Qtd.** aceita:

| Tipo de item | O que o campo aceita |
|---|---|
| **Não fracionado** (unidade, caixa, peça) | Só números inteiros, a partir de 1 |
| **Fracionado** (KG, L, M e outras medidas) | Até 3 casas decimais, a partir de 0,001 |
| **Item avulso** (digitado sem cadastro) | Até 3 casas decimais |

Você pode digitar a vírgula ou o ponto. Num item que não é fracionado, um
valor quebrado é arredondado para o inteiro mais próximo.

:::info Como o sistema decide

Ao escolher a unidade no cadastro do item, as unidades de peso, volume e
medida (KG, G, L, ML, M, CM, M2, M3 e outras) já marcam **Vende
fracionado** automaticamente. Você pode desmarcar ou marcar à mão.

:::

---

## "Para finalizar": o que ainda falta

Na **Nova Venda**, na **Nova Compra** e ao **converter um orçamento em
venda**, o botão **Finalizar** só fica disponível quando está tudo
certo. Enquanto falta algo, aparece logo acima dos botões o bloco
**Para finalizar:** com a lista do que resolver. Passe o mouse sobre o
botão Finalizar para ver a mesma lista.

| Tela | Mensagens que podem aparecer |
|---|---|
| **Nova Venda** | Selecione um cliente · Adicione ao menos um item · Complete o pagamento (total pago ≠ total da venda) · Há itens com estoque insuficiente |
| **Converter orçamento em venda** | As mesmas da Nova Venda, mais: Informe a validade do orçamento · A data de validade não pode ser retroativa |
| **Nova Compra** | Selecione um fornecedor · Adicione ao menos um item · Informe o custo de todos os itens · Informe o número de parcelas · Informe a data da 1ª parcela · Escolha a conta bancária |

Conforme você resolve cada pendência, ela some da lista. Quando a lista
fica vazia, o bloco desaparece e o **Finalizar** é liberado.

:::info Estoque insuficiente

A mensagem *Há itens com estoque insuficiente* só aparece quando o
parâmetro **Permite Estoque Negativo** está desligado. Veja em
[Parâmetros do sistema](../configuracoes/parametros-do-sistema).

:::

---

## Próximo passo

➡️ [Buscar e cadastrar clientes na hora da venda](../cadastros/buscando-e-cadastrando-pessoas)

➡️ [Pedidos de compra](../estoque-e-compras/pedidos-de-compra)
