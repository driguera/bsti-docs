---
title: "Contas a pagar"
sidebar_position: 2
---

# Contas a pagar

Contas a Pagar reúne o que o seu negócio deve: as parcelas das compras a
prazo e as despesas como aluguel, energia, contador e impostos. Aqui você
vê o que vence e quando, e registra cada pagamento.

---

## Acessando

No menu, clique em **Financeiro → Contas a Pagar**.

---

## De onde vêm os títulos

**Automaticamente, pela compra a prazo.** Ao finalizar uma compra com a
forma **A Prazo**, o sistema cria um título para cada parcela. Veja
[Pedidos de compra](../estoque-e-compras/pedidos-de-compra).

**À mão, pelo lançamento manual.** Para despesas que não vêm de uma
compra, clique em **+ Lançamento Manual**.

---

## Entendendo a lista

| Coluna | O que mostra |
|---|---|
| **Vencimento** | Data em que o valor precisa ser pago |
| **Fornecedor** | Para quem você deve |
| **Descrição** | Origem da despesa |
| **Parcela** | Número da parcela, como 2/4 |
| **Valor** | Valor do título |
| **Status** | Situação do título |
| **Pagamento** | Data em que foi pago |

| Status | Significado |
|---|---|
| **Em Aberto** | Ainda não pago e dentro do prazo |
| **Vencido** | Não pago e com o vencimento já passado |
| **Pago** | Pagamento registrado (baixa feita) |
| **Cancelado** | Título cancelado, à mão ou pelo cancelamento da compra |

### Filtros

- **Buscar por fornecedor**
- **Status:** Em aberto, Vencido, Pago ou Cancelado
- **Vencimento de / até:** use para ver o que vence na semana ou no mês

O Dashboard também mostra as contas a pagar que vencem nos próximos 7
dias.

---

## Registrando um pagamento (dar baixa)

1. Na linha do título, clique em **Dar Baixa**
2. Confira a **Data de Pagamento** (vem com a data de hoje)
3. Escolha o **Tipo de Baixa**:
   - **Dinheiro:** o valor sai do **Caixa**
   - **Banco** ou **Cartão:** escolha a **Conta** bancária de onde o
     valor saiu
4. Clique em **Confirmar Baixa**

O título passa a **Pago** e a saída é lançada no Caixa ou no Extrato
Bancário da conta escolhida, na data do pagamento.

:::info A baixa é sempre do valor total do título
Não há campo para informar outro valor. Se houve desconto ou juros, a
diferença não é registrada. Anote por fora ou ajuste o título antes,
cancelando e lançando de novo com o valor certo.
:::

---

## Criando um lançamento manual

1. Clique em **+ Lançamento Manual**
2. Escolha o **Fornecedor**
3. Informe a **Descrição** (ex: "Aluguel — Janeiro/2027")
4. Informe o **Valor** e o **Vencimento**
5. Se for uma de várias parcelas, preencha **Parcela Nº** e **Total de
   Parcelas**
6. Escolha a **Categoria da despesa**
7. Clique em **Salvar**

:::tip Quem recebe precisa estar cadastrado como fornecedor
A lista mostra só pessoas do tipo **Fornecedor**. Para lançar aluguel,
energia ou honorários, cadastre o locador, a concessionária ou o contador
em **Cadastros → Pessoas** com o tipo **Fornecedor**.
:::

### Categoria da despesa

A categoria organiza as despesas no **DRE Gerencial**:

- Aluguel e locações
- Salários e encargos
- Utilidades (energia, água, internet)
- Marketing e publicidade
- Impostos e taxas
- Manutenção e reparos
- Outras despesas

Se você não escolher, a despesa entra como **Outras despesas**.

---

## Despesas que se repetem

Não há repetição automática. Para aluguel, energia e outras despesas
fixas, lance cada mês à mão. Uma boa prática é lançar todas as despesas
fixas do mês nos primeiros dias, para já ver o que vem pela frente.

---

## Cancelando um título

Na linha do título em aberto, clique em **Cancelar** e confirme em
**Cancelar Título**.

:::warning Título de compra
Não cancele à mão o título de uma compra a prazo. Se a compra não vale
mais, cancele a compra em **Compras**: o sistema cancela os títulos em
aberto e retira os itens do estoque junto.
:::

Um título já **Pago** não pode ser cancelado nem ter a baixa desfeita. E
uma compra com parcela paga não pode mais ser cancelada.

---

## Boas práticas

**Dê baixa no dia do pagamento, com o tipo certo.** Assim o Caixa e o
Extrato Bancário batem com a realidade.

**Olhe os próximos vencimentos toda semana.** Filtre por vencimento e veja
se vai ter saldo para pagar.

**Escolha a categoria da despesa.** É ela que deixa o DRE útil.

---

## Próximo passo

➡️ [Caixa](./caixa)
