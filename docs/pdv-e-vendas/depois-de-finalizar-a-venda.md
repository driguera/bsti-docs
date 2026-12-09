---
title: "Depois de finalizar a venda"
sidebar_position: 7
---

# Depois de finalizar a venda

Assim que você finaliza uma venda no PDV, o BSTI abre a janela
**Venda #X finalizada**. Nela você imprime o cupom, manda o resumo da
compra para o WhatsApp do cliente ou já parte para a próxima venda, tudo
sem sair do PDV.

---

## A janela "Venda finalizada"

Depois de clicar em **Finalizar**, a janela mostra o número da venda e o
**total** em destaque. Você tem três opções:

| Botão | O que faz |
|---|---|
| **🖨 Imprimir cupom** | Abre o cupom não fiscal na janela de impressão do navegador |
| **Enviar no WhatsApp** | Abre uma conversa no WhatsApp com o resumo da venda já escrito |
| **Nova venda (Enter)** | Fecha a janela e limpa o PDV para o próximo cliente |

Você pode imprimir o cupom e enviar no WhatsApp na mesma venda: a janela
continua aberta até você escolher **Nova venda**.

:::tip Atalhos de teclado

- **Enter** inicia uma nova venda (o botão já vem selecionado)
- **Esc** também fecha a janela e inicia uma nova venda

Fechar a janela pelo **X**, pelo **Esc** ou pelo **Enter** tem o mesmo
efeito: o PDV é limpo e o cursor volta para a busca de produtos, pronto
para o próximo item.

:::

:::info A venda já está registrada

Quando essa janela aparece, a venda já foi gravada, com baixa no estoque
e lançamentos no financeiro. Imprimir ou enviar o cupom é opcional e não
altera nada na venda.

:::

---

## Enviando o resumo pelo WhatsApp

O campo **WhatsApp do cliente** fica logo abaixo do total.

- **Cliente identificado:** o campo já vem preenchido com o WhatsApp do
  cadastro do cliente. Se o cadastro não tiver WhatsApp, o sistema usa o
  telefone.
- **Consumidor padrão (cliente não identificado):** o campo vem vazio.
  Digite o número do cliente na hora.

Nos dois casos você pode alterar o número antes de enviar. Informe o DDD
e o número, com 10 ou 11 dígitos, por exemplo **(43) 99999-0000**. O
botão **Enviar no WhatsApp** só fica disponível quando o número está
completo.

Ao clicar, o WhatsApp abre (no aplicativo ou no WhatsApp Web) com a
conversa daquele número e a mensagem pronta. Confira e clique em
**enviar** no próprio WhatsApp.

### O que vai na mensagem

- Nome da sua empresa
- Número da venda, data e hora
- Itens com quantidade e valor
- Subtotal, descontos (quando houver) e **total**
- Forma(s) de pagamento, com parcelas e 1º vencimento na venda a prazo
  e troco no pagamento em dinheiro
- O aviso *"Documento sem validade fiscal"*

:::info Por que o WhatsApp não envia sozinho?

O BSTI só prepara a mensagem. Quem envia é você, pelo seu WhatsApp. Por
isso o cliente recebe a mensagem do número da sua loja, e você pode
revisar o texto antes de mandar.

:::

:::warning O número digitado não é salvo

O número que você digita ou altera nessa janela serve só para esse
envio. Para guardar o WhatsApp do cliente, atualize o cadastro dele em
**Cadastros → Pessoas**.

:::

---

## Venda com PIX: primeiro o QR Code, depois a janela

Quando a venda tem pagamento em PIX, o sistema mostra **primeiro** o QR
Code da cobrança. A janela **Venda finalizada** só abre depois que você
fecha o QR Code.

1. Clique em **Finalizar**
2. A janela **Cobrança PIX** abre com o QR Code e o valor em PIX
3. O cliente escaneia e paga pelo aplicativo do banco
4. Confira o recebimento no **seu** aplicativo bancário
5. Clique em **Fechar** no QR Code
6. A janela **Venda finalizada** abre para você imprimir, enviar ou
   iniciar uma nova venda

:::warning Confira o PIX antes de fechar o QR Code

A venda é registrada no momento em que você clica em **Finalizar**, antes
do pagamento. Se o cliente não pagar, cancele a venda em **Vendas** para
devolver os itens ao estoque. Veja como em
[Fazendo uma venda](./fazendo-uma-venda).

:::

---

## Reimprimindo ou reenviando depois

Fechou a janela e o cliente pediu o cupom? Dá para imprimir e enviar
pelo WhatsApp a qualquer momento:

1. No menu superior, clique em **Vendas**
2. Localize a venda na lista e clique nela para abrir
3. Clique em **🖨 Imprimir Cupom** ou em **Enviar no WhatsApp**

O envio pelo WhatsApp funciona do mesmo jeito que no PDV: o campo vem com
o WhatsApp (ou telefone) do cliente e fica vazio para o consumidor
padrão. Os dois botões aparecem apenas em vendas **finalizadas**.

---

## Data e hora no cupom

O cupom e a mensagem do WhatsApp mostram a **data e a hora em que a venda
foi finalizada**, e não o momento da impressão. Se você reimprimir uma
venda de ontem hoje à tarde, o cupom continua com a data e a hora de
ontem.

:::info Vendas antigas

Para vendas finalizadas antes dessa melhoria, a hora mostrada é
aproximada.

:::

---

## Próximo passo

➡️ [Cupom não fiscal](./cupom-nao-fiscal): o que aparece no cupom e como
configurar a impressora

➡️ [Pagamento com PIX](./pagamento-com-pix): como configurar sua chave PIX
