---
title: "Pagamento com PIX"
sidebar_position: 3
---

# Pagamento com PIX

O BSTI gera o QR Code PIX no padrão do Banco Central, com o valor já
preenchido, no PDV e nas Contas a Receber. O cliente
escaneia com o aplicativo do banco e paga sem digitar nada.

---

## Como o PIX funciona no BSTI

O QR Code é gerado pelo próprio sistema a partir da chave PIX da sua
empresa, sem integração com o banco. Por isso funciona com qualquer
banco, mas **a confirmação do pagamento não é automática**: você confere
no aplicativo do seu banco.

---

## Configurando sua chave PIX

1. No menu superior, acesse **Admin → Parâmetros**
2. Na área **PIX**, preencha:
   - **Chave PIX** (obrigatória): CPF, CNPJ, e-mail, telefone ou chave
     aleatória, exatamente como está no banco
   - **Nome do recebedor** e **Cidade**: aparecem para o cliente no
     aplicativo do banco
3. Clique em **Salvar**

:::warning Sem chave PIX

Se a chave não estiver configurada, a janela **Cobrança PIX** mostra o
aviso *"Configure sua chave PIX em Parâmetros > PIX"* no lugar do QR Code.
A venda é registrada mesmo assim.

:::

---

## Recebendo PIX no PDV

1. Adicione os itens normalmente
2. Em **Forma**, escolha **PIX**, confira o **Valor**, escolha a **Conta
   de destino** e clique em **+ Adicionar**
3. Clique em **Finalizar**
4. A janela **Cobrança PIX** abre com o QR Code e o valor
5. Mostre o QR Code para o cliente. Se ele preferir, clique em **Copiar**
   para mandar o **PIX Copia e Cola** por mensagem
6. Confira o recebimento no **seu** aplicativo bancário
7. Clique em **Fechar**
8. A janela **Venda finalizada** abre para você imprimir o cupom, enviar
   no WhatsApp ou começar a próxima venda. Veja
   [Depois de finalizar a venda](./depois-de-finalizar-a-venda)

O valor do PIX entra na conta bancária escolhida em **Conta de destino**.

:::info Na Nova Venda

A Nova Venda aceita PIX como forma de pagamento, mas não mostra o QR Code.
Para cobrar com QR Code, use o PDV ou gere o PIX pela parcela em Contas a
Receber.

:::

:::warning A venda é registrada antes do pagamento

A venda é gravada quando você clica em **Finalizar**, antes de o cliente
pagar. Se o PIX não cair, cancele a venda em **Vendas**: os itens voltam
ao estoque e o valor sai da conta bancária. Veja em
[Fazendo uma venda](./fazendo-uma-venda).

:::

---

## Recebendo PIX nas Contas a Receber

Para cobrar uma parcela por PIX:

1. Acesse **Financeiro → Contas a Receber**
2. Localize a parcela
3. Clique em **PIX** na linha dela
4. O QR Code é gerado com o valor exato da parcela
5. Mostre, copie o código ou clique em **Imprimir**
6. Depois de conferir o recebimento no banco, clique em **Dar Baixa**,
   escolha o tipo **Banco** e a conta onde o PIX caiu

---

## O que fazer se o cliente diz que pagou e não caiu

1. Peça para ver o comprovante no celular dele
2. Confira se a chave e o nome do recebedor no comprovante são os seus
3. Aguarde alguns instantes: o PIX é quase imediato, mas pode variar
4. Se continuar sem cair, fale com o seu banco

---

## Dúvidas frequentes

**O sistema confirma o PIX sozinho?**
Não. A conferência é sempre no aplicativo do seu banco.

**Posso dividir o pagamento entre PIX e outra forma?**
Sim. Adicione o PIX com uma parte do valor e o restante em outra forma.
O QR Code sai só com o valor em PIX. Veja em
[Formas de pagamento](./formas-de-pagamento).

**E se o cliente pagar um valor diferente?**
O sistema registra o valor da venda. A diferença é acertada diretamente
com o cliente.
