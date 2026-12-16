---
title: "Clientes"
sidebar_position: 2
---

# Clientes

O cadastro de clientes permite identificar quem compra, vender a prazo,
acompanhar contas a receber e saber quais clientes trazem mais resultado.
Mesmo que boa parte das vendas no balcão seja sem identificação, ter os
principais compradores cadastrados faz diferença nos relatórios e no
controle financeiro.

---

## Onde ficam os clientes

No BSTI, clientes, fornecedores e agentes ficam no mesmo cadastro, o de
**Pessoas**. No menu superior, clique em **Cadastros** e depois em
**Pessoas**.

Para cadastrar, clique em **+ Nova Pessoa**. Para editar, clique na
linha da pessoa.

:::tip Cadastrando na hora da venda

No PDV, na Nova Venda e no Orçamento você pode cadastrar um cliente sem
sair da tela, só com nome, CPF/CNPJ e WhatsApp. Veja em
[Buscar e cadastrar clientes na hora da venda](./buscando-e-cadastrando-pessoas).

:::

---

## Campos do cadastro

### Classificação e tipo

| Campo | Opções |
|---|---|
| **Classificação** | **Pessoa Física** (CPF) ou **Pessoa Jurídica** (CNPJ). Muda os rótulos dos campos abaixo |
| **Tipo** | **CLIENTE**, **AGENTE** ou **FORNECEDOR**. Cada cadastro tem um tipo só |

Use **CLIENTE** para quem compra de você. **AGENTE** aparece junto com os
clientes nas buscas do PDV, da Nova Venda e do Orçamento, com uma
etiqueta azul. **FORNECEDOR** é quem vende para você e aparece só na
Compra. Veja em [Fornecedores](./fornecedores).

### Dados principais

| Campo | O que colocar | Obrigatório |
|---|---|---|
| **Nome** (PF) ou **Razão Social** (PJ) | Nome completo ou razão social, até 150 caracteres | ✅ Sim |
| **Apelido / Nome Social** (PF) ou **Nome Fantasia** (PJ) | Como a pessoa é conhecida. Também é encontrado na busca | Não |
| **CPF** ou **CNPJ** | Documento. Recomendado para quem compra a prazo | Não |

### Dados fiscais

**Situação IE** (Não Contribuinte, Contribuinte ou Isento), **Inscrição
Estadual**, **Inscrição Municipal**, **SUFRAMA** e **Regime Tributário**
(Simples Nacional, Simples Nacional – MEI, Lucro Presumido, Lucro Real,
Isento/Imune ou Outro). Preencha quando o cliente for empresa e você
precisar desses dados.

### Contato

| Campo | Para que serve |
|---|---|
| **WhatsApp** | Usado para enviar o resumo da venda depois de finalizar. Se estiver vazio, o sistema usa o telefone |
| **Telefone** | Contato e cobrança |
| **E-mail** | Destinatário do e-mail de orçamento |

### Comercial

| Campo | Para que serve |
|---|---|
| **Ramo de Atividade** | Agrupa clientes por segmento e serve de filtro na lista |
| **Tabela de preços** | Aplica preços diferenciados a esse cliente automaticamente. Veja em [Vinculando tabelas a clientes](../tabelas-de-preco/vinculando-a-clientes) |

### Endereço

Digite o **CEP** e clique no botão **🔍** ao lado. O sistema preenche rua,
bairro, cidade, UF e complemento. Confira e informe o **número**.

---

## A lista de pessoas

| Recurso | O que faz |
|---|---|
| **Busca** | Nome, CPF/CNPJ ou cidade |
| **Filtros** | PF e PJ, Ramo de atividade e Tipo (Cliente, Agente, Fornecedor) |
| **CR aberto** | Etiqueta ao lado do nome quando a pessoa tem contas a receber em aberto |
| **CP aberto** | Etiqueta quando você tem contas a pagar para essa pessoa |

As etiquetas somem sozinhas assim que as contas são quitadas.

:::tip Verifique antes de vender a prazo

Antes de uma nova venda a prazo, veja se aparece **CR aberto** ao lado do
nome. Se aparecer, o cliente tem parcelas em aberto. Avalie antes de
conceder mais crédito.

:::

---

## Cliente consumidor (venda de balcão)

Para vendas no balcão sem identificar o comprador, o sistema usa um
**cliente consumidor**: um cadastro genérico, como "Consumidor Final". O
PDV já começa com ele selecionado.

Crie esse cliente aqui em **Cadastros → Pessoas** e escolha-o em
**Admin → Parâmetros**, no campo **Cliente Consumidor (venda balcão)**.
Veja em [Parâmetros do sistema](../configuracoes/parametros-do-sistema).

---

## Saldo de crédito e pontos

O **crédito na loja** e os **pontos de fidelidade** do cliente aparecem
quando você o escolhe numa venda. O extrato de pontos fica em
**Relatórios → Fidelidade**. Veja em [Crédito na loja](../trocas-e-devolucoes/credito-na-loja)
e [Relatório de Fidelidade](../relatorios/relatorio-de-fidelidade).

---

## Clientes na curva ABC

A **Curva ABC de Clientes** mostra quem responde pela maior parte do seu
faturamento. Vendas feitas para o cliente consumidor entram como um
cliente só. Por isso, identifique o cliente pelo menos nas vendas de
maior valor. Veja em [Curva ABC de Clientes](../relatorios/curva-abc-clientes).

---

## Boas práticas

**Sempre identifique quem compra a prazo.** Sem o cliente, você não sabe a
quem cobrar.

**Não crie cadastros duplicados.** Antes de cadastrar, busque pelo nome,
CPF/CNPJ ou telefone. Cadastros duplicados espalham o histórico e
atrapalham a cobrança. O cadastro rápido da venda já bloqueia CPF/CNPJ
repetido.

**Mantenha o WhatsApp atualizado.** É por ele que o cliente recebe o
resumo da compra e é o principal canal de cobrança.

---

## Próximo passo

➡️ [Fornecedores](./fornecedores)
