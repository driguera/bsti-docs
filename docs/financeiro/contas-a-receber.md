---
title: "Contas a receber"
sidebar_position: 1
---

# Contas a receber

Contas a Receber reúne tudo o que seus clientes te devem: as parcelas das
vendas a prazo e as cobranças avulsas. Aqui você vê quanto tem a receber,
de quem e quando vence, e registra cada recebimento.

---

## Acessando

No menu, clique em **Financeiro → Contas a Receber**.

---

## De onde vêm os títulos

**Automaticamente, pela venda a prazo.** Ao finalizar uma venda com a
forma **A Prazo** (no PDV, na Nova Venda ou na conversão de orçamento), o
sistema cria um título para cada parcela, com a descrição
**"Pedido #N - Parcela i/n"**. Veja [Vendas parceladas](../pdv-e-vendas/vendas-parceladas).

**À mão, pelo lançamento manual.** Para cobranças que não vieram de uma
venda no sistema, clique em **+ Lançamento Manual**.

---

## Entendendo a lista

| Coluna | O que mostra |
|---|---|
| **Vencimento** | Data em que o valor deve ser recebido |
| **Cliente** | Quem deve |
| **Descrição** | Origem da cobrança |
| **Parcela** | Número da parcela, como 2/3 |
| **Valor** | Valor do título |
| **Status** | Situação do título |
| **Pagamento** | Data em que foi recebido |

| Status | Significado |
|---|---|
| **Em Aberto** | Ainda não recebido e dentro do prazo |
| **Vencido** | Não recebido e com o vencimento já passado |
| **Pago** | Recebimento registrado (baixa feita) |
| **Cancelado** | Título cancelado, à mão ou pelo cancelamento da venda |

### Filtros

- **Buscar por cliente**
- **Status:** Em aberto, Vencido, Pago ou Cancelado
- **Vencimento de / até:** intervalo de datas de vencimento

---

## Registrando um recebimento (dar baixa)

Quando o cliente pagar:

1. Na linha do título, clique em **Dar Baixa**
2. Confira a **Data de Pagamento** (vem com a data de hoje)
3. Escolha o **Tipo de Baixa**:
   - **Dinheiro:** o valor entra no **Caixa**
   - **Banco** ou **Cartão:** escolha a **Conta** bancária onde o valor
     caiu
4. Clique em **Confirmar Baixa**

O título passa a **Pago** e o valor é lançado no Caixa ou no Extrato
Bancário da conta escolhida, na data do pagamento.

:::info A baixa é sempre do valor total do título
Não há campo para informar outro valor nem baixa parcial. Se o cliente
pagou só uma parte, combine com ele e registre a baixa quando o valor
completo for pago.
:::

---

## Cobrando por PIX

1. Na linha do título, clique em **PIX**
2. O sistema gera o QR Code com o valor do título
3. Mostre na tela ou envie para o cliente
4. Confira o recebimento no aplicativo do seu banco
5. Dê a baixa com o tipo **Banco**, escolhendo a conta que recebeu

Para o botão funcionar, a chave PIX precisa estar em **Admin →
Parâmetros**. Veja [Pagamento com PIX](../pdv-e-vendas/pagamento-com-pix).

---

## Criando um lançamento manual

1. Clique em **+ Lançamento Manual**
2. Escolha o **Cliente**
3. Informe a **Descrição** (ex: "Serviço avulso")
4. Informe o **Valor** e o **Vencimento**
5. Se for uma de várias parcelas, preencha **Parcela Nº** e **Total de
   Parcelas**
6. Clique em **Salvar**

---

## Identificando quem está devendo

- **Em Contas a Receber:** filtre por **Vencido**
- **Em Cadastros → Pessoas:** o selo **CR aberto** aparece no cliente que
  tem títulos em aberto
- **Na Nova Venda e no orçamento:** ao escolher um cliente com títulos em
  aberto, aparece o aviso **"Este cliente possui N título(s) em aberto. A
  venda pode prosseguir normalmente."**
- **No relatório de Inadimplência:** lista os títulos em aberto e
  vencidos, ordenados por atraso. Para abrir, entre em qualquer relatório
  pelo menu **Relatórios**, clique em **← Voltar** e escolha
  **Inadimplência**

---

## Cancelando um título

O botão **Cancelar** só aparece nos títulos de **lançamento manual**.
Na linha do título em aberto, clique em **Cancelar** e confirme em
**Cancelar Título**.

:::info Parcela de venda
A parcela de uma venda a prazo não tem o botão **Cancelar**. No lugar dele
aparece o link **Venda #N**, que abre a venda. A parcela só muda de três
jeitos:

- **Dar Baixa**, quando o cliente paga;
- **cancelando a venda** em **Vendas**: as parcelas em aberto são
  canceladas junto;
- **registrando uma devolução** da venda: o valor devolvido abate as
  parcelas em aberto, da última para a primeira (cancela ou reduz o
  valor). Veja
  [Como fazer uma devolução](../trocas-e-devolucoes/como-fazer-uma-devolucao).

Assim a parcela nunca fica diferente da venda que a gerou.
:::

Um título já **Pago** não pode ser cancelado nem ter a baixa desfeita.

---

## Boas práticas

**Dê baixa no dia em que recebeu, com o tipo certo.** Assim o Caixa e o
Extrato Bancário batem com a realidade.

**Olhe os vencidos toda semana.** Cobrança cedo é cobrança mais fácil.

**Registre as cobranças avulsas.** Mesmo o que não veio de uma venda no
sistema deve entrar aqui, para o histórico ficar completo.

---

## Próximo passo

➡️ [Contas a pagar](./contas-a-pagar)
