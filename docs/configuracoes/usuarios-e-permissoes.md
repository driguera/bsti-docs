---
title: "Usuários e permissões"
sidebar_position: 1
---

# Usuários e permissões

Você pode dar acesso ao BSTI para as pessoas que trabalham com você. Cada
uma entra com o próprio e-mail e senha, e o sistema guarda quem fez cada
venda, ajuste e baixa.

Só quem tem o papel **Administrador** vê o menu **Admin** e gerencia os
membros.

---

## Papéis

| Papel | O que pode fazer |
|---|---|
| **Administrador** | Tudo: operação, menu **Admin** (Minha Empresa, Convites Pendentes, Parâmetros) e gestão dos membros |
| **Membro** | Toda a operação do dia a dia (PDV, vendas, compras, financeiro, estoque, cadastros, relatórios), sem o menu **Admin** |
| **Visualizador** | Pensado para consulta. Hoje ele tem o mesmo acesso de um **Membro**: ainda não há bloqueio de alterações para esse papel |

:::warning Visualizador ainda não é somente leitura
Enquanto o bloqueio não estiver pronto, não use o papel **Visualizador**
para quem não deve alterar dados. Este artigo será atualizado quando isso
mudar.
:::

---

## Adicionando um membro

1. Acesse **Admin → Minha Empresa**
2. Na parte de membros, clique em **+ Adicionar Membro**
3. Informe o **E-mail do Usuário**
4. Escolha o **Papel**
5. Clique em **Adicionar**

O que acontece depois depende de a pessoa já ter conta no BSTI:

- **Já tem conta:** ela entra na sua empresa na hora. Aparece **"Usuário
  vinculado com sucesso."**
- **Ainda não tem conta:** o sistema cria um convite e mostra
  **"Usuário não encontrado. Convite criado — quando ele se registrar será
  vinculado automaticamente."** Peça à pessoa para criar a conta no BSTI
  usando **exatamente esse e-mail**, em até 7 dias

:::info O sistema não envia e-mail de convite
Avise a pessoa você mesmo, por WhatsApp ou e-mail, e passe o endereço do
sistema. Quando ela se cadastrar com o e-mail convidado, entra direto na
sua empresa.
:::

### Limite do plano

O topo da lista mostra **Membros: X de Y**, conforme o seu plano. Convites
pendentes também contam. Quando o limite é atingido, o botão **+ Adicionar
Membro** fica desabilitado e aparece **"Limite do plano atingido. Faça
upgrade para convidar mais pessoas."**

---

## Convites pendentes

Em **Admin → Convites Pendentes** você vê os e-mails convidados que ainda
não criaram conta, com o papel e a data em que o convite expira. Para
desistir de um convite, clique em **✕ Cancelar**. Para convidar alguém
por aqui, use **+ Novo Convite**.

Convite vencido some da lista. Se precisar, adicione o membro de novo.

---

## A lista de membros

Em **Admin → Minha Empresa** você vê cada membro com **Usuário**,
**Papel**, **Situação** e **Membro desde**.

### Alterando o papel

Clique em **✎ Papel**, escolha o **Novo Papel** e clique em **Salvar**.

### Tirando o acesso

Clique em **Inativar** na linha do membro e confirme. A pessoa perde o
acesso à empresa, e tudo o que ela fez continua registrado. Para devolver
o acesso, clique em **Reativar** (conta de novo no limite do plano).

:::warning Faça isso no dia em que a pessoa sair
Inativar o acesso de quem deixou a empresa no mesmo dia é uma medida
básica de segurança.
:::

---

## Dados da empresa

Em **Admin → Minha Empresa** também ficam os dados da sua empresa e o
plano. Clique em **✎ Editar Dados da Empresa** para alterar nome, CPF/CNPJ,
telefone, e-mail e endereço.

---

## Boas práticas

**Cada pessoa com o próprio login.** Senha compartilhada acaba com o
registro de quem fez o quê.

**Poucos administradores.** Deixe o papel **Administrador** para você e,
no máximo, alguém de muita confiança.

**Revise a lista de membros de tempos em tempos.** Inative quem não
precisa mais de acesso.

---

## Próximo passo

➡️ [Parâmetros do sistema](./parametros-do-sistema)
