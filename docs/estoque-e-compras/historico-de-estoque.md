---
title: "Histórico de estoque"
sidebar_position: 2
---

# Histórico de estoque

O histórico de estoque (também chamado de kardex) mostra, item por item,
cada entrada e saída: quando aconteceu, o que causou, quanto mudou, o
saldo que ficou e quem fez. Use para entender por que o saldo de um item
está como está.

---

## Abrindo o histórico de um item

1. No menu, acesse **Cadastros → Itens**
2. Na linha do item, clique em **Histórico**

O botão não aparece em serviços, porque serviço não tem estoque.

---

## O que a tela mostra

No topo ficam cinco quadros com o resumo do período:

| Quadro | O que é |
|---|---|
| **Saldo anterior** | Quanto havia no começo do período |
| **Entradas no período** | Soma do que entrou |
| **Saídas no período** | Soma do que saiu |
| **Saldo no fim do período** | Quanto havia no fim do período |
| **Saldo atual do cadastro** | O estoque que aparece hoje na lista de Itens |

Abaixo, a lista de movimentações, da mais antiga para a mais nova:

| Coluna | O que mostra |
|---|---|
| **Data/hora** | Quando a movimentação foi gravada |
| **Origem** | **Venda**, **Compra**, **Devolução**, **Ajuste manual** ou **Cancelamento**. Verde para entrada, amarelo para saída |
| **Documento / Observação** | A venda, compra ou devolução que gerou o movimento, ou o motivo do ajuste. Em vendas e compras, é um link que abre o documento |
| **Entrada** / **Saída** | A quantidade que entrou ou saiu |
| **Saldo** | O estoque logo depois do movimento. Saldo negativo aparece em vermelho |
| **Usuário** | Quem fez a operação |

A lista mostra 50 movimentações por página.

---

## Filtrando

- **Período:** **Últimos 30 dias** (o padrão), **Últimos 90 dias**, **Mês
  atual**, **Mês anterior** ou **Personalizado**, em que você informa
  **De** e **Até** (a data **Até** não pode ser depois de hoje)
- **Origem:** só vendas, só compras, só devoluções, só ajustes ou só
  cancelamentos
- **Tipo:** só entradas ou só saídas

Os filtros de origem e tipo mudam a lista e os quadros de entradas e
saídas. Para voltar a ver tudo, clique em **✕ Limpar filtros**.

:::tip Período muito grande
Se o período tiver mais de 1.000 movimentações, o sistema carrega só as
primeiras e avisa. Reduza o período para ver tudo.
:::

---

## Avisos de diferença

O histórico confere se os saldos batem entre si e com o cadastro:

- **⚠ ao lado do saldo:** o saldo antes de uma movimentação não bate com
  o saldo depois da anterior. Houve alguma mudança de estoque que não foi
  registrada entre as duas. Passe o mouse no ⚠ para ver os números
- **Aviso amarelo no topo:** quando o período termina hoje e o **Saldo
  atual do cadastro** é diferente do último saldo registrado no
  histórico. Existem alterações de estoque sem registro de movimentação

Diferenças assim costumam vir de movimentos antigos, feitos antes de o
sistema passar a registrar cada entrada e saída. Para acertar, confira o
item fisicamente e faça um [Ajuste manual](./ajuste-manual): a partir
dele o histórico volta a bater.

---

## Imprimindo

Clique em **🖨 Imprimir**. A impressão sai com o nome do item, o período,
os filtros usados, a data de emissão, os quadros de resumo e a lista
completa (sem dividir em páginas).

---

## Próximo passo

➡️ [Ajuste manual de estoque](./ajuste-manual)
