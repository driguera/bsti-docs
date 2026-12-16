---
title: "Itens (produtos e serviços)"
sidebar_position: 1
---

# Itens (produtos e serviços)

No BSTI, tudo o que você vende ou compra é um **item**: um produto de
prateleira, uma peça, um serviço. O cadastro de itens é a base do
sistema. Sem ele não dá para vender, comprar nem controlar estoque.

---

## Acessando o cadastro

No menu superior, clique em **Cadastros** e depois em **Itens**. A lista
mostra todos os itens da empresa. Para cadastrar, clique em
**+ Novo Item**. Para editar, clique na linha do item.

---

## Campos do cadastro

### Identificação

| Campo | O que colocar | Obrigatório |
|---|---|---|
| **Tipo** | A natureza do item: *00 – Mercadoria para Revenda* para o que você compra e revende, *09 – Serviços* para mão de obra, e outros | ✅ Sim |
| **Descrição** | Nome do item como vai aparecer na venda, no cupom e nos relatórios (até 200 caracteres) | ✅ Sim |
| **Categoria** e **Subcategoria** | Grupo do item. A subcategoria só libera depois de escolher a categoria | Recomendado |
| **Unidade (UN)** | Como o item é vendido: UN, KG, L, M, CX… | Recomendado |
| **Vende fracionado (kg, litro, metro…)** | Marque se o item pode ser vendido em quantidade quebrada, como 1,250 kg | Não |
| **Peso (Kg)** | Peso do item | Não |

:::tip Vende fracionado

Ao escolher uma unidade de peso, volume ou medida (KG, G, L, ML, M, CM,
M2, M3 e outras), o sistema já marca **Vende fracionado** sozinho. Você
pode desmarcar. Item não fracionado só aceita quantidade inteira nas
vendas e compras. Veja em
[Buscar itens e o catálogo (F2)](../pdv-e-vendas/buscando-itens-e-catalogo).

:::

### Dados fiscais

| Campo | O que colocar |
|---|---|
| **GTIN** | O código de barras do produto. Vem preenchido com *SEM GTIN* até você informar |
| **NCM** | Código fiscal do produto. Clique no botão ao lado do campo para pesquisar na tabela de NCM |
| **CEST** | Código especificador da substituição tributária, quando houver |

Os campos NCM, CEST e Estoque Mínimo ficam desabilitados para itens do
tipo **09 – Serviços**.

:::tip Código de barras

Com o GTIN cadastrado e o parâmetro **Usar leitura de código de barras
(GTIN) no PDV** ligado, basta passar o leitor no produto para ele entrar
na venda. Veja em [Parâmetros do sistema](../configuracoes/parametros-do-sistema).

:::

### Custo e preço

| Campo | O que é |
|---|---|
| **Custo médio ponderado** | Calculado pelo sistema com base em **todas as compras finalizadas** do item. Só leitura |
| **Último custo** | O valor pago na compra finalizada mais recente. Só leitura |
| **Markup desejado (%)** | Quanto você quer ganhar sobre o custo médio |
| **Margem real** | Quanto do preço de venda sobra depois de tirar o custo médio. Só leitura |
| **Preço de Venda** | O preço que vai para o PDV, as vendas e os orçamentos |

O custo **não é digitado**: ele vem das compras que você registra em
**Compras**. Enquanto o item não tiver nenhuma compra finalizada, os
campos de custo ficam vazios e você informa só o preço de venda.

Quando já existe custo médio, o markup e o preço andam juntos:

- digite o **markup** e o sistema calcula o preço de venda;
- digite o **preço de venda** e o sistema recalcula o markup.

**Exemplo:** custo médio de R$ 50,00 e markup de 60% dão preço de venda de
R$ 80,00. A margem real, nesse caso, é de 37,5% (os R$ 30,00 de lucro
divididos pelos R$ 80,00 do preço).

:::warning Preço abaixo do custo

Se o preço de venda ficar menor que o custo médio, o cadastro mostra o
aviso *"Preço de venda abaixo do custo médio"*. Revise o preço antes de
salvar.

:::

### Estoque

| Campo | O que é |
|---|---|
| **Estoque Mínimo** | Quantidade abaixo da qual o sistema avisa que está na hora de repor |
| **Estoque Atual** | Saldo atual do item. Só leitura no cadastro |

Todo item novo começa com estoque **0**. O saldo muda sozinho com as
vendas, compras, devoluções e cancelamentos. Para lançar o estoque
inicial ou corrigir uma diferença, use o botão **Ajustar** na lista de
itens. Veja em [Ajuste manual de estoque](../estoque-e-compras/ajuste-manual).

### Outros

**Observações** (até 255 caracteres) para anotações internas e **Ativo**
para tirar o item de uso sem apagar o histórico.

---

## A lista de itens

| Recurso | O que faz |
|---|---|
| **Busca** | Procura pela descrição |
| **Filtros** | Tipo, Ativo (Sim/Não), Categoria e Subcategoria |
| **Abaixo do mínimo** | Mostra só os itens abaixo do estoque mínimo. O número ao lado diz quantos são |
| **Etiqueta "Mín"** | Aparece na coluna Estoque dos itens abaixo do mínimo |
| **Ajustar** | Abre o ajuste de estoque daquele item |

---

## Inativando um item

Item que você parou de vender não deve ser apagado, porque isso afetaria
o histórico. Abra o item, mude **Ativo** para **Não** e salve. Itens
inativos não aparecem na busca de itens das vendas e compras, mas
continuam nas vendas antigas e nos relatórios. Para reativar, faça o
caminho inverso.

---

## Cadastro rápido de item

Durante uma venda, orçamento ou compra, se o item não existir, use
**Cadastrar item rápido** na lista de busca. Ele pede só descrição, preço
de venda e unidade. Depois complete o cadastro aqui em
**Cadastros → Itens**.

---

## Boas práticas

**Padronize as descrições.** Escolha um padrão, como
`MARCA + DESCRIÇÃO + ESPECIFICAÇÃO` (`BOSCH BATERIA 60AH`), e siga
sempre. Isso evita itens duplicados e buscas confusas.

**Cadastre o código de barras.** É o que mais agiliza o balcão.

**Registre as compras.** É delas que vêm o custo médio, o último custo e
a margem real. Sem compras registradas, o sistema não sabe quanto você
ganha em cada item.

**Defina o estoque mínimo desde o início.** Com ele, o Dashboard avisa
antes de o item acabar.

---

## Próximo passo

➡️ [Clientes](./clientes)
