---
title: "Parâmetros do sistema"
sidebar_position: 2
---

# Parâmetros do sistema

Os parâmetros definem regras que valem para toda a empresa: o cliente de
balcão, o estoque negativo, a leitura de código de barras, o PIX e o
programa de fidelidade. A maioria é configurada uma vez e quase não muda.

---

## Acessando os parâmetros

No menu, clique em **Admin → Parâmetros**. O menu **Admin** só aparece
para usuários com o papel **Administrador**.

Depois de alterar, clique em **Salvar**. Aparece **"Parâmetros salvos!"** e
as próximas operações já usam a nova configuração, para todos os
usuários.

---

## Cliente Consumidor (venda balcão)

É o cliente usado nas vendas de balcão, quando o comprador não se
identifica.

1. Cadastre um cliente chamado, por exemplo, **Consumidor Final**, em
   **Cadastros → Pessoas**, com o tipo **Cliente**
2. Em **Admin → Parâmetros**, escolha esse cliente no campo **Cliente
   Consumidor (venda balcão)**
3. Salve

:::warning Sem esse parâmetro, a venda de balcão não finaliza
Enquanto o campo estiver como **— não configurado —**, o sistema impede
finalizar vendas sem cliente identificado.
:::

A venda para o cliente consumidor não gera pontos de fidelidade.

---

## Permite Estoque Negativo

- **SIM:** a venda é finalizada mesmo que o item fique com saldo negativo
- **NÃO:** a finalização é bloqueada quando algum item ficaria negativo

:::tip Recomendação
Deixe em **SIM** nos primeiros dias, enquanto lança o estoque inicial.
Quando os saldos estiverem certos, mude para **NÃO**.
:::

Veja [Acompanhando o estoque](../estoque-e-compras/acompanhando-o-estoque).

---

## Usar leitura de código de barras (GTIN) no PDV

Ligado, o PDV mostra o botão **📷 GTIN**, que ativa o modo de leitura por
código de barras. Use se você tem leitor de código de barras ou cadastra o
GTIN dos itens.

---

## PIX

| Campo | Como preencher |
|---|---|
| **Chave PIX** * | CPF, CNPJ, e-mail, telefone (no formato +5511...) ou chave aleatória, exatamente como está no seu banco |
| **Nome do recebedor** | Se ficar vazio, usa o nome da empresa. Escreva sem acentos |
| **Cidade** | Aparece no QR Code. Escreva sem acentos |

Essa chave é a usada para gerar o QR Code no PDV e em Contas a Receber.
Veja [Pagamento com PIX](../pdv-e-vendas/pagamento-com-pix).

---

## Programa de Fidelidade

Com **Ativo: SIM**, aparecem os campos **Nome do programa**, **Pontos por
R$ 1,00 gasto**, **R$ de desconto por ponto**, **Mínimo para resgatar
(pontos)** e **Pontos expiram após (dias sem movimentação)**.

Veja como funciona em
[Programa de Fidelidade](../programa-de-fidelidade/programa-de-fidelidade.md).

---

## Checklist de implantação

Antes de começar a vender, confira:

- [ ] Dados da empresa preenchidos em **Admin → Minha Empresa**
- [ ] Cliente consumidor cadastrado e escolhido nos parâmetros
- [ ] Estoque negativo definido
- [ ] Chave PIX, nome do recebedor e cidade preenchidos
- [ ] Contas bancárias cadastradas em **Financeiro → Contas Bancárias**
- [ ] Membros da equipe adicionados, se houver (veja
      [Usuários e permissões](./usuarios-e-permissoes))

Com isso, o sistema está pronto para o dia a dia.
