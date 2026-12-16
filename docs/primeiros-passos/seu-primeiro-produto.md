---
title: "Seu primeiro produto"
sidebar_position: 3
---

# Seu primeiro produto

Com a empresa configurada, cadastre o que você vende. No BSTI, produtos e
serviços são chamados de **itens**. Sem itens não dá para vender, comprar
nem controlar estoque.

---

## Onde fica o cadastro

No menu, clique em **Cadastros → Itens** e depois em **+ Novo Item**.

---

## O mínimo para começar

| Campo | O que colocar | Obrigatório |
|---|---|---|
| **Tipo** | *00 – Mercadoria para Revenda* para o que você compra e revende, *09 – Serviços* para mão de obra | ✅ Sim |
| **Descrição** | Nome do item como vai aparecer na venda e no cupom | ✅ Sim |
| **Unidade (UN)** | UN, KG, L, M, CX… | Recomendado |
| **Preço de Venda** | O preço que vai para o PDV | Recomendado |
| **Categoria** | Grupo do item | Recomendado |
| **GTIN** | O código de barras, se o produto tiver | Não |
| **Estoque Mínimo** | Abaixo disso, o sistema avisa para repor | Não |

Clique em **Salvar**. O item já aparece na busca do PDV, das vendas e das
compras.

:::info Custo e estoque não são digitados aqui
O custo vem das **compras** que você registra: o cadastro mostra o
**Custo médio ponderado** e o **Último custo** calculados a partir delas.
O **Estoque Atual** começa em zero e só muda por vendas, compras,
devoluções ou pelo botão **Ajustar** na lista de itens.
:::

Veja todos os campos em [Itens (produtos e serviços)](../cadastros/produtos-e-servicos).

---

## Lançando o estoque inicial

Você tem duas formas de colocar o saldo que já está na prateleira:

- **Pela compra (recomendado):** registre uma compra com os itens e o
  custo. Assim o sistema já fica com o custo médio para calcular a margem.
  Veja [Pedidos de compra](../estoque-e-compras/pedidos-de-compra)
- **Pelo ajuste manual:** na lista de itens, clique em **Ajustar**, escolha
  **Entrada**, informe a quantidade e escreva "Estoque inicial" na
  observação. Veja [Ajuste manual de estoque](../estoque-e-compras/ajuste-manual)

:::tip Enquanto lança o estoque
Deixe **Permite Estoque Negativo** em **SIM** em **Admin → Parâmetros**
para não travar vendas de itens que ainda estão com saldo zero.
:::

---

## Preciso cadastrar tudo antes de começar?

Não. Comece pelos itens que mais vende. Durante uma venda, se o item não
existir, use **Cadastrar item rápido** na lista de busca: ele pede só
descrição, preço de venda e unidade. Depois complete o cadastro em
**Cadastros → Itens**.

---

## Dicas para um bom cadastro

**Padronize os nomes.** "BATERIA 60AH", "Bateria Heliar 60ah" e "BAT 60"
viram três itens diferentes. Escolha um padrão e siga sempre.

**Cadastre o código de barras.** Com o GTIN e o leitor, o item entra na
venda sem digitar nada.

**Defina o estoque mínimo.** O Dashboard avisa antes de o item acabar.

**Crie as categorias antes.** Em **Cadastros → Categoria**. Fica mais fácil
encontrar os itens no catálogo (**F2**) das vendas.

---

## Próximo passo

➡️ [Sua primeira venda](./sua-primeira-venda)
