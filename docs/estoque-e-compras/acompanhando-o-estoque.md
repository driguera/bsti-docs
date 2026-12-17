---
title: "Acompanhando o estoque"
sidebar_position: 1
---

# Acompanhando o estoque

O estoque do BSTI se movimenta sozinho: a venda finalizada baixa, a compra
finalizada soma e o cancelamento desfaz. Você só mexe no saldo à mão para
corrigir diferenças, pelo ajuste manual.

---

## Onde ver o estoque

### Na lista de Itens

No menu, acesse **Cadastros → Itens**. A coluna **Estoque** mostra o saldo
atual de cada item. Quando o saldo está abaixo do mínimo, aparece ao lado
uma etiqueta amarela com o mínimo, por exemplo **Mín: 10**.

Marque **Abaixo do mínimo** na barra de filtros para ver só os itens que
precisam de reposição. O número ao lado da opção diz quantos são.

Para ver de onde veio o saldo de um item, clique em **Histórico** na linha
dele. Veja [Histórico de estoque](./historico-de-estoque).

### No Dashboard

Quando há itens abaixo do mínimo, o Dashboard mostra um aviso com a
quantidade e os cinco primeiros itens, com saldo e mínimo. Clique em
**Ver todos →** para ir à lista de Itens.

### No Relatório de Estoque

O **Relatório de Estoque** lista todos os itens ativos com categoria,
unidade, estoque mínimo, estoque atual e situação (**Normal** ou
**⚠ Abaixo do mínimo**). Tem o botão **🖨 Imprimir**, útil para o
inventário.

Para abrir: no menu **Relatórios**, entre em qualquer relatório, clique em
**← Voltar** para ver a página com todos os relatórios e escolha
**Estoque**.

---

## Como o estoque é atualizado

| Evento | Efeito no estoque |
|---|---|
| Venda finalizada (PDV, Nova Venda ou orçamento convertido) | **Baixa** a quantidade vendida |
| Cancelamento de venda | **Devolve** ao estoque o que tinha sido vendido |
| Compra finalizada | **Soma** a quantidade comprada |
| Cancelamento de compra | **Retira** o que a compra tinha somado |
| Devolução de cliente | **Devolve** ao estoque os itens devolvidos |
| Cancelamento de devolução | **Retira** de novo os itens que a devolução tinha devolvido |
| Ajuste manual | **Soma ou retira**, conforme o tipo escolhido |

Serviços não têm estoque. Itens com unidade fracionável (kg, metro,
litro) aceitam quantidade com casas decimais, como 1,250 kg.

:::warning Rascunho não mexe no estoque
Venda ou compra em **Rascunho** não altera o saldo. O estoque só muda
quando ela é **finalizada**.
:::

:::info Cada movimento fica registrado
O sistema grava cada entrada e saída de estoque (venda, compra,
cancelamento, devolução e ajuste), com o saldo antes e depois. Para
consultar, veja o [Histórico de estoque](./historico-de-estoque) do item.
:::

---

## Estoque negativo

O parâmetro **Permite Estoque Negativo** define o que acontece quando
você vende mais do que tem:

- **Ligado:** a venda é finalizada e o saldo fica negativo
- **Desligado:** a venda não finaliza. O bloco **Para finalizar:** avisa
  **"Há itens com estoque insuficiente."**

Configure em **Admin → Parâmetros**.

:::tip Quando usar cada opção
Deixe **ligado** enquanto estiver lançando o estoque inicial, para não
travar as vendas. Desligue quando o estoque estiver em dia: a partir daí o
sistema só deixa vender o que existe.
:::

Mesmo com o parâmetro desligado, o cancelamento de uma compra pode deixar
um item negativo (se parte do que entrou já foi vendida). Nesse caso o
sistema avisa quantos itens ficaram negativos.

---

## Inventário físico

O sistema não tem um módulo de inventário com contagem. Para conferir o
estoque:

1. Imprima o **Relatório de Estoque**
2. Conte fisicamente cada item
3. Para cada item com diferença, faça um **ajuste manual** explicando o
   motivo na observação

Veja como em [Ajuste manual de estoque](./ajuste-manual).

---

## Custo dos itens

A compra não altera o custo digitado no cadastro. No cadastro do item, o
sistema mostra dois custos calculados a partir das compras finalizadas:

- **Custo médio ponderado:** média de todas as compras finalizadas do
  item, pesada pela quantidade
- **Último custo:** o custo da compra finalizada mais recente

Os dois são só para consulta. Veja mais em
[Itens (produtos e serviços)](../cadastros/produtos-e-servicos).

---

## Boas práticas

**Finalize a compra quando a mercadoria chegar.** Rascunho não soma no
estoque.

**Preencha o estoque mínimo dos itens que você mais vende.** Sem ele, o
sistema não tem como avisar que está na hora de repor.

**Investigue saldos negativos.** Negativo quase sempre indica uma compra
não lançada ou um erro de contagem.

**Faça inventário periodicamente.** Perdas, quebras e furtos não aparecem
sozinhos no sistema.

---

## Próximo passo

➡️ [Ajuste manual de estoque](./ajuste-manual)
