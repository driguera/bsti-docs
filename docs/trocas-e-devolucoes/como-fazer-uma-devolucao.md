---
title: "Como fazer uma devolução"
sidebar_position: 1
---

# Como fazer uma devolução

A devolução registra os itens que o cliente trouxe de volta, total ou
parcialmente, ligada a uma venda do sistema ou avulsa. Ao salvar, os itens
voltam ao estoque e o cliente é reembolsado na forma que você escolher.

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
   que **Já devolvido** e o **Disponível**. Informe a **Qtd. a devolver**
   dos itens que estão voltando
5. Em **3. Motivo**, escolha **Defeito**, **Arrependimento**, **Troca de
   tamanho** ou **Outro** (e especifique), e escreva **Observações** se
   quiser
6. Em **4. Forma de Reembolso**, escolha como devolver o valor (veja
   abaixo)
7. Confira o **Total da Devolução** e clique em **Salvar Devolução**

Você não consegue devolver mais do que foi vendido: o sistema desconta o
que já voltou em devoluções anteriores.

---

## Registrando uma devolução avulsa

1. No menu, clique em **Devoluções**
2. Clique em **+ Nova Devolução**
3. Em **1. Cliente**, busque pelo nome, CPF/CNPJ ou telefone, ou aperte
   **F3** para abrir a tela **Localizar**. Aqui não há cadastro rápido: o
   cliente precisa estar cadastrado
4. Em **2. Itens**, adicione os itens pela busca ou pelo catálogo (**F2**)
   e informe a **Qtd.** e o **Valor unit.** de cada um
5. Preencha **3. Motivo** e **4. Forma de Reembolso**
6. Clique em **Salvar Devolução**

---

## Formas de reembolso

Cada devolução usa uma forma de reembolso:

| Forma | O que acontece |
|---|---|
| **Dinheiro** | Saída no **Caixa** |
| **Transferência Bancária** | Saída na **Conta bancária de destino** escolhida |
| **Crédito na Loja** | O valor vira saldo de crédito do cliente |
| **Estorno de CR** | Cancela parcelas em aberto da venda (só na vinculada) |

Detalhes e quando usar cada uma em
[Formas de ressarcimento](./formas-de-ressarcimento).

:::info Valor reembolsado
Hoje o reembolso é o **valor dos itens devolvidos** (quantidade × valor
unitário), que aparece em **Total da Devolução**. Este artigo será
atualizado se essa regra mudar.
:::

---

## O que acontece ao salvar

- **Estoque:** os itens devolvidos voltam ao estoque
- **Financeiro:** o reembolso é lançado conforme a forma escolhida
- **Pontos de fidelidade:** se a venda gerou pontos, o sistema retira a
  parte proporcional aos itens devolvidos. Se o cliente já usou parte dos
  pontos, nada é retirado
- **DRE:** no regime de competência, o valor das devoluções é descontado
  da receita pela data da devolução. No regime de caixa, o efeito entra
  pelos lançamentos de reembolso

---

## A lista de devoluções

Em **Devoluções** você vê número, data, cliente, **Pedido origem**, valor,
**Forma de Reembolso** e status. Dá para buscar por cliente ou número,
filtrar por status (**Confirmada** ou **Cancelada**) e por período.
Clique em **Ver** para conferir os itens devolvidos.

---

## Cancelando uma devolução

Na linha da devolução confirmada, clique em **Cancelar** e confirme em
**Cancelar Devolução**.

:::warning O cancelamento é só administrativo
Cancelar a devolução **não desfaz** nada: os itens continuam no estoque e
o reembolso continua lançado (caixa, banco, crédito na loja ou parcelas
canceladas). Se precisar corrigir, faça um ajuste manual de estoque e
acerte o financeiro com o cliente.
:::

Uma venda que tem devolução confirmada não pode mais ser cancelada.

---

## Próximo passo

➡️ [Formas de ressarcimento](./formas-de-ressarcimento)
