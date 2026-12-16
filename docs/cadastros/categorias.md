---
title: "Categorias"
sidebar_position: 4
---

# Categorias

As categorias organizam seus itens em grupos, o que facilita a busca, os
filtros e a leitura do cadastro. Uma boa estrutura desde o início faz
diferença quando o número de itens cresce.

---

## Como as categorias funcionam no BSTI

O sistema usa dois níveis:

**Categoria** → o grupo principal
**Subcategoria** → divisão dentro de uma categoria

**Exemplo para uma loja de autopeças:**

```
Baterias
├── Automotiva
├── Moto
└── Náutica

Óleos e Lubrificantes
├── Motor
├── Câmbio
└── Diferencial
```

---

## Cadastrando categorias

### Passo 1: crie as categorias principais

No menu superior, clique em **Cadastros** e depois em **Categoria**.
Clique em **+ Nova Categoria**, informe a **Descrição** (até 100
caracteres) e salve.

Mantenha os nomes curtos e claros, porque eles aparecem nos filtros.

✅ Bom: `Baterias`, `Óleos`, `Pneus`, `Acessórios`
❌ Evite: `Produtos de Bateria Automotiva e Afins`

### Passo 2: crie as subcategorias

Em **Cadastros → Subcategoria**, clique em **+ Nova Subcategoria**,
escolha a **Categoria** a que ela pertence, informe a **Descrição** e
salve.

:::tip Comece simples

Crie só o que você já sabe que precisa e acrescente subcategorias quando
o negócio pedir. É mais fácil adicionar do que reorganizar depois.

:::

---

## Vinculando categorias aos itens

No cadastro do item (**Cadastros → Itens**), escolha a **Categoria** e
depois a **Subcategoria**. A subcategoria só libera depois que a categoria
é escolhida.

Com os itens vinculados, você pode:

- filtrar a lista de itens por categoria e subcategoria;
- filtrar o **catálogo (F2)** por categoria na hora de vender ou comprar.
  Veja em [Buscar itens e o catálogo (F2)](../pdv-e-vendas/buscando-itens-e-catalogo).

---

## Inativando uma categoria

Categorias que você não usa mais podem ser inativadas. Elas deixam de
aparecer nos filtros e na escolha do item, e os itens já vinculados
continuam como estão.

Para inativar, clique na linha da categoria, mude **Ativo** para **Não** e
salve.

:::warning As subcategorias vão junto

Se a categoria tiver subcategorias ativas, o sistema avisa e, ao
confirmar, **inativa todas elas também**. Se quiser manter alguma, mude a
subcategoria de categoria antes.

:::

---

## Planejando sua estrutura

**Como você organiza as prateleiras?** Essa lógica física costuma ser um
bom ponto de partida.

**Quantos itens há em cada grupo?** Grupos com menos de 5 itens raramente
precisam de subcategoria. Grupos com mais de 30 costumam ganhar com a
divisão.

---

## Boas práticas

**Crie as categorias antes de cadastrar os itens.** Assim você vincula
cada item no próprio cadastro, sem voltar depois.

**Mantenha poucas categorias principais.** Até umas 10 é fácil de ler. Se
precisar de mais detalhe, use subcategorias.

**Escolha singular ou plural e siga sempre.** `Bateria` ou `Baterias`,
nunca os dois.

---

## Resumo da seção de Cadastros

Com itens, clientes, fornecedores e categorias cadastrados, a base do
sistema está pronta.

- Quer agilizar as vendas no balcão? → [Fazendo uma venda](../pdv-e-vendas/fazendo-uma-venda)
- Quer controlar o que os clientes te devem? → [Contas a Receber](../financeiro/contas-a-receber)
- Quer registrar a entrada de mercadoria? → [Pedidos de Compra](../estoque-e-compras/pedidos-de-compra)
