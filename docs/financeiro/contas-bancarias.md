---
title: "Contas bancárias"
sidebar_position: 4
---

# Contas bancárias

Cadastre as contas do banco que o seu negócio usa. Elas são o destino dos
pagamentos em PIX, cartão e cheque, e das baixas feitas pelo banco. O
**Extrato Bancário** mostra tudo o que entrou e saiu de cada conta, com
saldo.

---

## Cadastrando uma conta

1. No menu, clique em **Financeiro → Contas Bancárias**
2. Clique em **+ Nova Conta**
3. Preencha os campos e clique em **Salvar**

| Campo | Observação |
|---|---|
| **Banco** * | Ex: Banco do Brasil, Nubank, Inter |
| **Agência** * e **Conta** * | Número da agência e da conta |
| **Dígito** | Dígito da conta, se houver |
| **Tipo de Conta** * | **Corrente**, **Poupança** ou **Pagamento** |
| **Titular** * e **CPF/CNPJ** * | Dono da conta |
| **Chave PIX** e **Tipo da Chave** | Opcional. Se informar a chave, escolha o tipo (CPF, CNPJ, E-mail, Celular ou Aleatória) |
| **Ativo** | Só contas ativas aparecem para escolha nas vendas, compras e baixas |

Cadastre uma conta para cada banco que você usa no negócio.

:::info A chave PIX do QR Code fica em Parâmetros
A chave informada aqui é só para registro. A chave usada para gerar o QR
Code do PIX no PDV e em Contas a Receber é a de **Admin → Parâmetros**.
Veja [Pagamento com PIX](../pdv-e-vendas/pagamento-com-pix).
:::

:::info Não há saldo inicial
A conta começa sem saldo. O Extrato Bancário soma só o que foi lançado
pelo sistema a partir do cadastro. Ele não substitui o extrato do banco.
:::

Na lista de contas você busca por banco ou titular e filtra por
**Ativo**. Clique na linha para editar. Para tirar uma conta de uso,
desmarque **Ativo**.

---

## O que é lançado na conta

Você não faz lançamentos à mão na conta. Eles são gerados pelo sistema:

| Crédito (entra) | Débito (sai) |
|---|---|
| Venda paga com **PIX, cartão ou cheque** (na **Conta de destino** escolhida) | Compra paga com **PIX, cartão ou cheque** |
| Baixa de conta a receber com tipo **Banco** ou **Cartão** | Baixa de conta a pagar com tipo **Banco** ou **Cartão** |
| Cancelamento de compra paga pelo banco (o valor volta) | Cancelamento de venda paga pelo banco (o valor sai) |
| | Devolução reembolsada pelo banco |

---

## Consultando o Extrato Bancário

1. No menu, clique em **Financeiro → Extrato Bancário**
2. Escolha a **conta**
3. Ajuste o período (o padrão é do dia 1º do mês até hoje)
4. Clique em **Consultar**

O extrato tem as mesmas colunas do Caixa: **Data**, **Descrição**,
**Origem**, **Crédito**, **Débito** e **Saldo**, com a linha **Saldo
Anterior** no início e **Totais do Período** no fim. Clique em
**🖨 Imprimir** para imprimir.

---

## Conferindo com o banco

Compare o Extrato Bancário do sistema com o extrato do seu banco no mesmo
período. Diferenças costumam ser:

- Tarifas e taxas do banco, que o sistema não conhece
- PIX ou cartão lançado na conta errada na hora da venda
- Baixa feita com o tipo **Dinheiro** quando o valor caiu no banco

:::tip Escolha a conta certa na venda
Quando a venda tem PIX, cartão ou cheque, o sistema pede a **Conta de
destino**. Escolher a conta onde o dinheiro realmente cai é o que deixa o
extrato do sistema parecido com o do banco.
:::

---

## Boas práticas

**Cadastre todas as contas do negócio.** Conta fora do sistema é ponto
cego no controle.

**Não misture contas pessoais.** Cadastre só as contas usadas pelo
negócio.

**Confira o extrato todo mês.** Com o hábito, leva poucos minutos.

---

## Resumo da seção Financeiro

Com contas a receber, contas a pagar, caixa e contas bancárias, você
acompanha o dinheiro que entra e sai do negócio.

➡️ [DRE Gerencial](../relatorios/dre-gerencial)
➡️ [Curva ABC de Clientes](../relatorios/curva-abc-clientes)
