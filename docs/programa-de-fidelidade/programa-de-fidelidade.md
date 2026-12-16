---
title: "Programa de Fidelidade"
sidebar_position: 1
---

# Programa de Fidelidade

O programa de fidelidade dá pontos ao cliente a cada compra. Depois, ele
usa esses pontos como desconto em compras futuras. Não precisa de cartão
nem de aplicativo: tudo fica no cadastro do cliente.

---

## Como funciona

1. O cliente compra e ganha pontos proporcionais ao valor da venda
2. O saldo fica guardado no cadastro dele
3. Numa próxima compra, ele usa os pontos como desconto
4. Se você definir um prazo, os pontos expiram quando o cliente passa
   muito tempo sem comprar

---

## Configurando o programa

Acesse **Admin → Parâmetros** e, no bloco do programa de fidelidade, marque
**Ativo: SIM**. Preencha:

| Campo | O que define |
|---|---|
| **Nome do programa** | Nome que aparece na venda (padrão: "Programa de Pontos") |
| **Pontos por R$ 1,00 gasto** | Quantos pontos o cliente ganha a cada real |
| **R$ de desconto por ponto** | Quanto vale cada ponto no resgate |
| **Mínimo para resgatar (pontos)** | Menor quantidade de pontos que pode ser usada numa compra |
| **Pontos expiram após (dias sem movimentação)** | Deixe em branco para pontos sem prazo |

Salve as alterações.

**Exemplo:**
- 1 ponto por R$ 1,00
- R$ 0,10 por ponto
- Mínimo para resgatar: 100 pontos

Um cliente que gastou R$ 200,00 tem 200 pontos, que valem R$ 20,00 de
desconto. Como o mínimo é 100, ele já pode usar.

---

## Ganhando pontos

A cada venda finalizada para um cliente identificado, no **PDV**, na
**Nova Venda** ou na conversão de orçamento, o sistema soma os pontos ao
saldo dele. A conta é feita sobre o total da venda, já descontado o valor
pago com pontos, e arredondada para baixo. A forma de pagamento não
importa.

:::info Consumidor de balcão não ganha pontos
A venda para o **Cliente Consumidor** (o cliente de balcão definido em
**Admin → Parâmetros**) não gera pontos. Para o cliente acumular, ele
precisa estar identificado na venda.
:::

---

## Usando pontos numa venda

Quando o cliente selecionado tem pontos, aparece um bloco com o nome do
programa e o saldo, por exemplo **💎 Saldo: 250 pontos = R$ 25,00 em
descontos**.

1. Em **Usar pontos nesta compra**, digite quantos pontos usar, ou clique
   em **Usar todos**
2. O sistema mostra **✓ Desconto aplicado: R$ X** e, logo abaixo, quantos
   pontos o cliente vai ganhar nesta compra
3. Finalize a venda normalmente

Regras do resgate:

- Abaixo do mínimo configurado aparece **"Mínimo para resgate: N
  pontos"**
- Não dá para usar mais do que o saldo
- O desconto não pode passar do total da venda

O cliente pode usar só parte dos pontos e guardar o resto.

---

## Extrato de pontos

**Na venda:** no bloco de fidelidade, clique em **Ver extrato** para ver
as últimas movimentações do cliente (data, tipo, pontos e descrição).

**No relatório:** acesse **Relatórios → Fidelidade**. A tela mostra os
clientes com saldo (pontos e valor equivalente) e permite buscar um
cliente para ver o extrato de um período, com os tipos **Acúmulo**,
**Resgate**, **Expiração**, **Estorno** e **Ajuste Manual**. Tem o botão
**🖨 Imprimir**.

---

## Expiração de pontos

Se o campo **Pontos expiram após (dias sem movimentação)** estiver
preenchido, o prazo conta a partir da **última compra que gerou pontos**.
Passado o prazo sem nova compra, **todo o saldo** do cliente expira.

**Exemplo com 180 dias:** o cliente comprou pela última vez em 10/01. Se
não comprar até 09/07, o saldo inteiro expira. Se comprar antes, o prazo
recomeça.

A expiração é registrada no extrato como **Expiração** quando o cliente é
selecionado numa venda depois do prazo.

:::tip Avise o cliente
Diga ao cliente quanto tempo ele tem para voltar. Ninguém gosta de
descobrir que perdeu os pontos.
:::

---

## Pontos, cancelamento e devolução

**Venda cancelada:** o sistema desfaz os pontos daquela venda. Tira o que
ela gerou e devolve o que foi usado como desconto. Se o cliente já gastou
os pontos ganhos em outra compra, o saldo não fica negativo: o sistema
retira só o que ainda existe.

**Devolução:** se a venda gerou pontos, a devolução retira a parte
proporcional aos itens devolvidos. Se o cliente já usou parte dos pontos,
nada é retirado.

---

## Pausando o programa

Em **Admin → Parâmetros**, marque **Ativo: NÃO** e salve. Com o programa
desligado, as vendas não geram pontos e o bloco de resgate não aparece. O
saldo dos clientes fica guardado e volta a valer quando você reativar.

---

## Boas práticas

**Divulgue o programa.** Na hora da venda, diga quantos pontos o cliente
ganhou e quanto tem de saldo.

**Escolha um prazo razoável.** Prazo curto frustra quem compra pouco.
Prazo muito longo tira a urgência. Entre 90 e 180 dias é comum no varejo.

**Calibre o valor do ponto.** O desconto precisa ser percebido. Se o
cliente tiver que gastar R$ 1.000,00 para ganhar R$ 5,00, o programa não
muda o comportamento dele.
