---
title: "Ajuste manual de estoque"
sidebar_position: 3
---

# Ajuste manual de estoque

O ajuste manual corrige o saldo de um item sem passar por venda ou compra.
Use para registrar perdas, quebras, vencimentos, sobras e faltas de
inventário, ou para lançar o estoque inicial.

---

## Quando usar

| Situação | Tipo |
|---|---|
| Estoque inicial de um item recém-cadastrado | Entrada |
| Sobra encontrada no inventário | Entrada |
| Falta encontrada no inventário | Saída |
| Item quebrado, danificado ou vencido | Saída |
| Furto ou perda | Saída |
| Amostra ou brinde retirado do estoque | Saída |

:::info O estoque não é editado no cadastro
No cadastro do item, o campo **Estoque Atual** é só leitura e começa em
zero. O saldo muda pelas vendas, compras e devoluções, ou pelo ajuste
manual, que registra quem fez, quando e por quê.
:::

:::tip Devolução de cliente
Se um cliente devolveu um item, use **Devoluções** em vez do ajuste. Assim
o estoque volta e o reembolso ao cliente também fica registrado. Veja
[Como fazer uma devolução](../trocas-e-devolucoes/como-fazer-uma-devolucao).
:::

---

## Como fazer

1. Acesse **Cadastros → Itens**
2. Na linha do item, clique em **Ajustar**
3. Escolha o **Tipo**: **Entrada** ou **Saída**
4. Informe a **Quantidade** (aceita até três casas decimais, como 0,250)
5. Escreva a **Observação** com o motivo
6. Confira a prévia **Saldo atual → Novo saldo**
7. Clique em **Salvar**

O saldo é atualizado na hora e aparece a mensagem **"Estoque ajustado!"**

A quantidade é sempre o quanto entra ou sai, não o saldo final.

**Exemplo de entrada:** o sistema mostra 5 unidades, mas na prateleira há
8. Faça uma **Entrada** de 3.

**Exemplo de saída:** o sistema mostra 20 unidades e você contou 17. Faça
uma **Saída** de 3.

:::warning Saída pode deixar o saldo negativo
O ajuste de saída não é bloqueado pelo parâmetro de estoque negativo. Se
o **Novo saldo** aparecer negativo na prévia, confira a quantidade antes
de salvar.
:::

---

## Escrevendo a observação

A observação é obrigatória e fica gravada junto com o ajuste. Escreva algo
que faça sentido daqui a alguns meses.

✅ Bom:
- "Inventário de 15/12 — falta na contagem"
- "Quebra no transporte — pedido do fornecedor X"
- "Produto vencido descartado em 10/12"
- "Estoque inicial — implantação"

❌ Evite:
- "Ajuste"
- "Correção"
- "Erro"

---

## Ajuste e custo

O ajuste mexe só na quantidade. Ele não informa custo e não altera o custo
médio nem o último custo do item, que vêm apenas das compras finalizadas.

---

## Vários itens de uma vez (inventário)

Não há ajuste em lote. Depois de contar, ajuste item por item. Para
organizar:

1. Imprima o **Relatório de Estoque** (veja
   [Acompanhando o estoque](./acompanhando-o-estoque))
2. Conte e anote as diferenças
3. Faça o ajuste de cada item com diferença
4. Use a mesma observação em todos, como "Inventário 15/12", para
   identificar o lote de ajustes depois

---

## Quem pode ajustar

Hoje, qualquer usuário ativo da empresa consegue fazer ajuste de estoque.
Mantenha no sistema só as pessoas que precisam acessar. Veja
[Usuários e permissões](../configuracoes/usuarios-e-permissoes).

---

## Boas práticas

**Registre na hora.** Quebrou, venceu, sumiu: ajuste no mesmo dia.

**Seja específico na observação.** É ela que explica a diferença no
futuro.

**Investigue diferenças que se repetem.** Se o mesmo item sempre falta no
inventário, há um problema de processo ou de cadastro a resolver.

---

## Próximo passo

➡️ [Pedidos de compra](./pedidos-de-compra)
