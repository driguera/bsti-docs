---
title: "Como fazer uma devolução"
sidebar_position: 1
---

# Como fazer uma devolução

A devolução registra os itens que o cliente trouxe de volta, total ou
parcialmente, ligada a uma venda do sistema ou avulsa. Ao salvar, os itens
voltam ao estoque e o cliente recebe de volta o que **pagou** por eles. Se
a venda foi a prazo e ainda tem parcelas em aberto, o valor primeiro
abate essa dívida.

---

## Quando usar

- O cliente devolveu um produto com defeito
- O cliente trocou por outro tamanho ou modelo
- O cliente devolveu só parte do que comprou
- A compra foi feita antes de você usar o BSTI (devolução avulsa)

:::tip Devolução ou cancelamento?
Se a venda foi lançada por engano e nada saiu da loja, **cancele a venda**
em **Vendas**. Use a devolução quando o cliente levou a mercadoria e
trouxe de volta. Venda com parcela já recebida não pode ser cancelada: aí
o caminho é a devolução.
:::

---

## Dois tipos de devolução

| Tipo | Como começa | Quando usar |
|---|---|---|
| **Vinculada à venda** | Botão **Devolver** na linha da venda, em **Vendas** | A venda está registrada no sistema |
| **Avulsa** | **Devoluções → + Nova Devolução** | Não há venda correspondente no sistema |

---

## Registrando uma devolução vinculada

1. No menu, clique em **Vendas**
2. Localize a venda e clique em **Devolver** na linha dela (o botão aparece
   em vendas finalizadas)
3. A tela **Nova Devolução** abre como **"Vinculada à Venda #N"**, com o
   cliente da venda
4. Em **2. Itens**, a tabela mostra para cada item a **Qtd. vendida**, o
   que **Já devolvido**, o **Disponível** e o **Valor unit. pago**.
   Informe a **Qtd. a devolver** dos itens que estão voltando
5. Em **3. Motivo**, escolha **Defeito**, **Arrependimento**, **Troca de
   tamanho** ou **Outro** (e especifique), confira a **Data da devolução**
   e escreva **Observações** se quiser
6. Em **4. Forma de Reembolso**, escolha como devolver o valor (veja
   abaixo)
7. Confira o total e clique em **Salvar Devolução**. O sistema mostra um
   resumo para você confirmar antes de gravar

Você não consegue devolver mais do que foi vendido: o sistema desconta o
que já voltou em devoluções anteriores. Itens avulsos da venda (lançados
sem cadastro de produto) não podem ser devolvidos.

---

## Quanto o cliente recebe

Na devolução vinculada, o valor de cada item é o **valor pago** por ele na
venda, e não o preço de tabela. Se a venda teve desconto, ele já está
descontado proporcionalmente em cada item.

Exemplo: o cliente comprou 2 camisetas de R$ 50,00 com R$ 10,00 de
desconto na venda. Cada camiseta saiu por R$ 45,00. Se ele devolver uma,
o total da devolução é **R$ 45,00**.

Na devolução avulsa, o **Valor unit.** começa com o preço de venda do
item, e você pode ajustar.

---

## Venda a prazo com parcelas em aberto

Se a venda foi parcelada e o cliente ainda não pagou tudo, o valor da
devolução **abate primeiro a dívida** dessa venda. Só o que passar do que
ele ainda deve é devolvido em dinheiro, transferência ou crédito na loja.

O abatimento começa pela **última parcela** e vai para a primeira:

- a parcela coberta por inteiro é **cancelada**;
- a parcela coberta só em parte tem o **valor reduzido** e continua em
  aberto.

Antes de salvar, a tela mostra quanto será abatido e como fica cada
parcela, por exemplo **"Parcela 2/2 (venc. 15/01/2027): R$ 45,00 →
cancelada"**. No fim da tela aparecem o **Total da devolução**, o
**Abatido das parcelas** e o **Reembolso**.

**Exemplo 1: a devolução cabe na dívida.** Venda de R$ 90,00 em 2× de
R$ 45,00, com a 1ª paga. O cliente devolve R$ 30,00. A parcela 2/2 passa
de R$ 45,00 para R$ 15,00 e nada sai do caixa. A forma de reembolso fica
travada em **Estorno de CR**.

**Exemplo 2: a devolução passa da dívida.** Na mesma venda, o cliente
devolve tudo (R$ 90,00). A parcela 2/2 (R$ 45,00) é cancelada e os outros
R$ 45,00, que ele já tinha pago, são devolvidos pela forma que você
escolher. Na lista de devoluções aparece, por exemplo, **"Dinheiro +
abatimento"**.

:::info Por que abater antes de devolver?
Assim você nunca devolve em dinheiro um valor que o cliente ainda não
pagou. Ele só recebe de volta o que de fato saiu do bolso dele.
:::

---

## Registrando uma devolução avulsa

1. No menu, clique em **Devoluções**
2. Clique em **+ Nova Devolução**
3. Em **1. Cliente**, busque pelo nome, CPF/CNPJ ou telefone, ou aperte
   **F3** para abrir a tela **Localizar**. Aqui não há cadastro rápido: o
   cliente precisa estar cadastrado
4. Em **2. Itens**, adicione os itens pela busca ou pelo catálogo (**F2**)
   e informe a **Qtd.** e o **Valor unit.** de cada um
5. Preencha **3. Motivo** (obrigatório na avulsa) e **4. Forma de
   Reembolso**
6. Clique em **Salvar Devolução**

A devolução avulsa não tem parcelas para abater, então o valor todo é
reembolsado pela forma escolhida, e **Estorno de CR** não fica disponível.

---

## Formas de reembolso

| Forma | O que acontece |
|---|---|
| **Dinheiro** | Saída no **Caixa** |
| **Transferência Bancária** | Saída na **Conta bancária de saída** escolhida |
| **Crédito na Loja** | O valor vira saldo de crédito do cliente |
| **Estorno de CR** | Abate parcelas em aberto da venda (só na vinculada, quando a devolução cabe inteira na dívida) |

:::warning Cliente consumidor não recebe crédito na loja
Se a devolução é do **cliente consumidor** (o cliente de balcão definido em
**Admin → Parâmetros**), **Crédito na Loja** fica bloqueado: o saldo
ficaria disponível para qualquer pessoa que comprasse no balcão. Devolva em
dinheiro ou transferência, ou faça a venda no nome do cliente.
:::

Detalhes e quando usar cada uma em
[Formas de ressarcimento](./formas-de-ressarcimento).

---

## O que acontece ao salvar

- **Estoque:** os itens devolvidos voltam ao estoque, e a entrada aparece
  no [Histórico de estoque](../estoque-e-compras/historico-de-estoque) do
  item
- **Parcelas:** se a venda tinha parcelas em aberto, elas são abatidas
  (canceladas ou reduzidas) em **Contas a Receber**
- **Financeiro:** o que passar da dívida é reembolsado pela forma
  escolhida
- **Pontos de fidelidade:** se a venda gerou pontos, o sistema retira a
  parte proporcional ao valor devolvido. Se o cliente já gastou parte dos
  pontos, retira só o que ainda está no saldo dele, sem deixar negativo
- **DRE:** no regime de competência, o valor das devoluções é descontado
  da receita pela data da devolução. No regime de caixa, o efeito entra
  pelos lançamentos de reembolso

Tudo é gravado de uma vez: se algo der errado no meio, nada fica pela
metade.

---

## A lista de devoluções

Em **Devoluções** você vê número, data, cliente, **Pedido origem**, valor,
**Forma de Reembolso** e status. Dá para buscar por cliente ou número,
filtrar por status (**Confirmada** ou **Cancelada**) e por período.
Clique em **Ver** para conferir os itens devolvidos e, quando houve
abatimento, quanto foi abatido das parcelas e quanto foi reembolsado.

---

## Cancelando uma devolução

Use quando a devolução foi registrada por engano.

1. Na linha da devolução **Confirmada**, clique em **Cancelar**
2. Informe o **Motivo** (de 3 a 200 caracteres)
3. Clique em **Cancelar devolução**

O cancelamento **desfaz tudo** o que a devolução fez:

- os itens **saem do estoque** de novo;
- o dinheiro **volta** ao caixa ou à conta bancária de onde saiu;
- o crédito na loja dado ao cliente é **retirado**;
- as parcelas abatidas **voltam** ao valor e à situação de antes (em
  aberto ou vencida);
- os pontos de fidelidade retirados **voltam** ao cliente.

O cancelamento não pode ser desfeito. Se, ao tirar os itens do estoque,
algum ficar com saldo negativo, o sistema avisa.

:::warning Quando o cancelamento é bloqueado
O sistema **não deixa cancelar** a devolução quando:

- **o cliente já usou o crédito na loja** que ela gerou, no todo ou em
  parte;
- **uma parcela abatida por ela já foi paga** depois da devolução.

Nesses casos, acerte a diferença direto com o cliente.
:::

Uma venda que tem devolução confirmada não pode ser cancelada. Se precisar
cancelar a venda, cancele a devolução antes.

---

## Próximo passo

➡️ [Formas de ressarcimento](./formas-de-ressarcimento)
