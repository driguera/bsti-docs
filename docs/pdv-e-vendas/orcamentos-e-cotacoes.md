---
title: "Orçamentos e cotações"
sidebar_position: 5
---

# Orçamentos e cotações

O orçamento é uma proposta para o cliente. Você monta os itens, define a
validade, imprime ou envia por e-mail e, quando o cliente aprovar,
converte em venda sem redigitar nada.

---

## Quando usar orçamentos

- O cliente quer pesquisar preços antes de decidir
- Venda de valor maior que precisa de aprovação
- Serviço ou produto sob encomenda
- Proposta formal para pessoa jurídica

---

## Criando um orçamento

1. No menu superior, clique em **Orçamentos**
2. Clique em **+ Novo Orçamento**
3. Busque o **cliente** pelo nome, CPF/CNPJ ou telefone, ou aperte **F3**
   para abrir a tela **Localizar**. Se ele ainda não tiver cadastro, use o
   cadastro rápido. Veja [Buscar e cadastrar clientes na hora da venda](../cadastros/buscando-e-cadastrando-pessoas)
4. Confira a **Tabela de preços** (vem do cadastro do cliente, mas pode ser
   trocada)
5. Informe a **Validade do orçamento**
6. Adicione os itens pela busca ou pelo catálogo (**F2**). Veja
   [Buscar itens e o catálogo (F2)](./buscando-itens-e-catalogo)
7. Se quiser, aplique um desconto sobre o total
8. Escreva as **Observações**, se precisar
9. Clique em **Salvar Orçamento**

O cliente e a validade são obrigatórios. Sem eles, o sistema avisa
**"Selecione um cliente."** ou **"Informe a validade do orçamento."**

---

## Campos do orçamento

| Campo | Como funciona |
|---|---|
| **Cliente** | Obrigatório. Nome, CPF/CNPJ e e-mail aparecem no documento impresso |
| **Tabela de preços** | Preenchida com a tabela do cadastro do cliente. Se escolher **Preço padrão do catálogo**, vale o preço de venda do item. Ao trocar a tabela, os preços dos itens são recalculados |
| **Validade do orçamento** | Obrigatória. Não pode ser uma data no passado |
| **Itens** | Descrição, unidade, quantidade, preço unitário e total de cada linha. Quantidade e preço unitário podem ser ajustados na linha |
| **Desconto % / Desconto R$** | Desconto sobre o total do orçamento. Preencha um dos dois; o outro é calculado |
| **Observações** | Texto livre que sai no documento impresso. Use para prazo de entrega, garantia ou condições comerciais |

---

## A lista de orçamentos

Em **Orçamentos** você vê número, data, cliente, total, validade e status.
Dá para buscar por cliente ou número, filtrar por status e por período.

| Status | Significado |
|---|---|
| **Orçamento** | Proposta em aberto, aguardando o cliente |
| **Convertido** | O cliente aprovou e o orçamento virou venda |
| **Cancelado** | Orçamento descartado |

Quando a validade de um orçamento em aberto passa, a coluna **Validade**
mostra a data em vermelho com o aviso **Vencido**. O status continua
**Orçamento**. Para converter, edite antes e informe uma nova validade.

Nos orçamentos em aberto aparecem os botões **Editar**, **Converter em
Venda**, **Imprimir**, **E-mail** e **Cancelar**. Nos convertidos, **Ver**
e **Imprimir**.

---

## Imprimindo o orçamento

Clique em **Imprimir** na linha do orçamento. O documento traz:

- Dados da sua empresa
- Cliente, CPF/CNPJ e e-mail
- Itens com descrição, quantidade, preço unitário e total
- Desconto e total geral
- Validade
- Observações
- Espaço para **assinatura / aprovação do cliente**

Pela janela de impressão do navegador você também pode salvar em PDF.

---

## Enviando por e-mail

Clique em **E-mail** na linha do orçamento. O sistema abre o programa de
e-mail do seu computador com:

- O e-mail do cliente como destinatário
- Um assunto com o número do orçamento e o nome da sua empresa
- Um texto com o total e a validade da proposta

:::info O documento não vai anexado
O e-mail é aberto só com o texto. Se quiser mandar o documento completo,
clique em **Imprimir**, salve em PDF e anexe à mensagem antes de enviar.
Se o cliente não tiver e-mail no cadastro, o destinatário vem em branco.
:::

---

## Convertendo orçamento em venda

Quando o cliente aprovar:

1. Na lista de **Orçamentos**, clique em **Converter em Venda**
2. O orçamento abre com cliente e itens travados. Só a parte de
   **pagamento** fica liberada
3. Informe as formas de pagamento, com as mesmas opções do PDV (inclusive a
   prazo, crédito na loja e pontos de fidelidade, quando houver)
4. Se faltar algo, o bloco **Para finalizar:** mostra o que precisa
   ser feito
5. Clique em **Finalizar Venda** e confirme

O orçamento passa a **Convertido** e a venda aparece em **Vendas**, já com
a baixa de estoque e os lançamentos financeiros feitos.

:::tip Precisa mudar um item antes de converter?
Na conversão os itens ficam travados. Use **Editar**, ajuste, salve e
depois clique em **Converter em Venda**.
:::

---

## Dúvidas frequentes

**Posso editar um orçamento já enviado ao cliente?**
Sim, enquanto ele estiver com status **Orçamento**. Depois de alterar,
envie de novo para o cliente ter a versão certa.

**O orçamento baixa o estoque?**
Não. O orçamento não reserva nem baixa estoque. A baixa acontece só quando
ele é convertido em venda.

**Posso criar um orçamento sem cliente?**
Não. Se o cliente for novo, cadastre na hora pelo cadastro rápido, sem sair
do orçamento.

**Posso converter um orçamento vencido?**
Não direto. Na conversão a validade fica travada e o sistema mostra
**"A data de validade não pode ser retroativa."** Clique em **Editar**,
informe uma nova validade, salve e depois converta.

**Dá para desfazer um orçamento convertido?**
O orçamento convertido é a própria venda. Se precisar desfazer, cancele a
venda em **Vendas**, seguindo as regras de
[cancelamento](./fazendo-uma-venda).
