---
title: "Buscar e cadastrar clientes na hora da venda"
sidebar_position: 5
---

# Buscar e cadastrar clientes na hora da venda

No PDV, na Nova Venda, no Orçamento, na Nova Compra e na Nova Devolução
você escolhe o cliente (ou o fornecedor) sem sair da tela. Dá para
achar a pessoa pelo nome, pelo CPF/CNPJ ou pelo telefone, abrir uma
busca completa com **F3** e, se ela ainda não existir, cadastrá-la em
poucos segundos.

---

## Buscando pelo campo

Digite no campo de busca de cliente (ou de fornecedor, na compra). A
partir de **2 caracteres** aparece uma lista com até 10 resultados.

Você pode digitar:

| O que digitar | Exemplo |
|---|---|
| Parte do nome ou da razão social | `maria`, `distribuidora norte` |
| Nome fantasia ou apelido | `distnorte` |
| CPF ou CNPJ, com ou sem pontos | `12345678900` ou `123.456.789-00` |
| Telefone ou WhatsApp | `43999990000` |

Cada resultado mostra o nome, o nome fantasia (quando é diferente) e os
detalhes da pessoa, como documento, telefone e cidade. Cadastros do tipo
**Agente** aparecem com a etiqueta azul *Agente*.

### Usando só o teclado

- **↓** e **↑** andam pela lista
- **Enter** escolhe a pessoa destacada
- **Esc** fecha a lista

:::info Digitou rápido e deu Enter?

O Enter só escolhe uma pessoa quando a lista já mostra o resultado do que
está escrito no campo. Assim você nunca leva a pessoa da busca anterior
por engano. Se nada acontecer, espere a lista atualizar e tecle Enter de
novo.

:::

No rodapé da lista aparecem dois atalhos:

- **Não achou? Localizar (F3)**: abre a busca completa. Quando há mais de
  10 resultados, o texto muda para *Mostrando 10 de N, localizar (F3)*
- **+ Cadastrar novo**: abre o cadastro rápido com o que você digitou

---

## Localizar (F3): a busca completa

Use o **Localizar** quando não lembrar o nome exato ou quando a lista
trouxer gente demais. Abra de três jeitos:

- tecle **F3**
- clique no botão **🔎 Localizar**, ao lado do campo
- clique em **Localizar (F3)** no rodapé da lista

A janela já abre com o que você tinha digitado. Nela você encontra:

| Recurso | Para que serve |
|---|---|
| **Campo de busca** | Nome, fantasia, CPF/CNPJ ou telefone |
| **Todos / PF / PJ** | Mostra só pessoas físicas ou só jurídicas |
| **Cidade** | Filtra pelas primeiras letras da cidade |
| **Todos / Clientes / Agentes** | Aparece nas vendas, onde agentes também podem ser escolhidos |
| **Tabela** | Nome, CPF/CNPJ, WhatsApp ou telefone e Cidade/UF |
| **Paginação** | 50 pessoas por página |

Clique na linha da pessoa (ou use **↓ ↑** e **Enter**) para escolhê-la. A
janela fecha e a pessoa já entra na venda. Se ela não estiver na lista,
clique em **+ Novo cliente** (ou **+ Novo fornecedor**, na compra).

:::tip O F3 não funciona?

O F3 só abre o Localizar quando a tela ainda pode ser editada e não há
outra janela aberta. Em uma venda já finalizada, por exemplo, ele não faz
nada.

:::

---

## Cadastro rápido

O cadastro rápido serve para não perder a venda: você cadastra o mínimo
agora e completa o resto depois, em **Cadastros → Pessoas**.

Abra pelo **+ Cadastrar novo** da lista ou pelo **+ Novo** do Localizar. A
janela vem preenchida com o que você digitou: se foi um nome, ele vai
para o campo Nome; se foi um número com 11 dígitos, vira CPF; com 14
dígitos, vira CNPJ.

| Campo | Observação |
|---|---|
| **Nome** (ou **Razão Social**, para PJ) | Obrigatório, de 2 a 150 caracteres |
| **Classificação** | Pessoa Física ou Pessoa Jurídica. Na compra já vem como PJ |
| **CPF** ou **CNPJ** | Opcional, mas, se preenchido, precisa ser válido |
| **WhatsApp** | Opcional. É o número usado para enviar o cupom depois da venda |

Clique em **Salvar**. A pessoa é cadastrada e já fica escolhida na venda
ou na compra.

:::warning CPF/CNPJ já cadastrado

O sistema não deixa criar duas pessoas com o mesmo CPF ou CNPJ. Se o
documento já existir, aparece o aviso *"Já existe cadastro com este
CPF/CNPJ"* com o nome de quem já está cadastrado. Quando o cadastro
existente serve para a tela em que você está, aparece o botão **Usar este
cadastro**: clique nele e siga com a venda.

:::

:::info Complete o cadastro depois

O cadastro rápido grava só nome, classificação, documento e WhatsApp.
Endereço, e-mail, inscrição estadual, ramo de atividade e tabela de
preços você completa depois, em **Cadastros → Pessoas**.

:::

---

## Quem aparece em cada tela

| Tela | Quem você pode escolher | Cadastro rápido |
|---|---|---|
| **PDV** | Clientes e agentes | ✅ Sim |
| **Nova Venda** | Clientes e agentes | ✅ Sim |
| **Orçamento** | Clientes e agentes | ✅ Sim |
| **Nova Compra** | Somente fornecedores | ✅ Sim (cadastra como fornecedor) |
| **Nova Devolução avulsa** | Clientes e agentes | ❌ Não. Devolução é só de quem já é cliente |

No **PDV**, a venda começa com o cliente consumidor configurado nos
parâmetros. Para trocar, clique em **Trocar** no painel do cliente ou
tecle **F3** para abrir direto o Localizar.

---

## Próximo passo

➡️ [Clientes](./clientes): todos os campos do cadastro completo

➡️ [Buscar itens e o catálogo (F2)](../pdv-e-vendas/buscando-itens-e-catalogo): a mesma
busca, agora para produtos
