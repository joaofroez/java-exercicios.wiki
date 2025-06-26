- [Sobre](#sobre)
- [Pré-requisitos](#pré-requisitos)
- [O que significa “contribuir”?](#o-que-significa-contribuir)
- [Etapas para contribuir](#etapas-para-contribuir)
  - [1. Faça um Fork do repositório](#1-faça-um-fork-do-repositório)
  - [2. Clone o repositório forkado](#2-clone-o-repositório-forkado)
  - [3. Crie uma nova branch](#3-crie-uma-nova-branch)
  - [4. Faça suas alterações e adicione os arquivos](#4-faça-suas-alterações-e-adicione-os-arquivos)
  - [5. Crie um commit com uma mensagem clara](#5-crie-um-commit-com-uma-mensagem-clara)
  - [6. Envie sua branch para o GitHub (push)](#6-envie-sua-branch-para-o-github-push)
  - [7. Crie um Pull Request](#7-crie-um-pull-request)
- [🛠️ Dicas úteis](#🛠️-dicas-úteis)
- [🧭 Em caso de dúvida...](#-em-caso-de-dúvida)

# Como Contribuir

Esta página foi criada especialmente para te ajudar a contribuir com o repositório da disciplina, mesmo que você **nunca tenha usado Git ou GitHub antes**. O passo a passo abaixo explica tudo com calma e exemplos.

---

## Pré-requisitos

Antes de começar, é importante:

- Ter uma conta no [GitHub](https://github.com/).
- Ter o **Git instalado** no seu computador (se não tiver, baixe em: https://git-scm.com).
- Ter um editor ou IDE para programar (recomendado: **VS Code**).

---

## O que significa “contribuir”?

Contribuir é **adicionar seus exercícios resolvidos, melhorar códigos existentes ou colaborar com a organização do repositório**. Tudo isso de forma controlada e organizada, através do Git e do GitHub.

---

## Etapas para contribuir

### 1. **Faça um Fork do repositório**

Um "fork" cria uma cópia do repositório do professor na sua conta do GitHub.

1. Acesse o repositório do professor:  
   👉 https://github.com/profpantoja/java-exercicios

2. No canto superior direito, clique em **Fork**.

3. Escolha a sua conta para copiar o projeto.

---

### 2. **Clone o repositório forkado**

Depois que você tiver o repositório na sua conta:

Abra o terminal (Git Bash, PowerShell ou VS Code) e digite:
> Comando para clonar o repositório e para entrar na pasta do repositório:
```bash
git clone https://github.com/seu-usuario/java-exercicios.git
cd java-exercicios
```
---

### 3. Crie uma nova branch
Branches são "linhas de trabalho" separadas para você mexer sem afetar as outras.

A disciplina usa uma convenção de nomes para branches:

| Categoria      | Significado                                                                 |
|----------------|------------------------------------------------------------------------------|
| `wip`          | para algo que ainda está em desenvolvimento (work in progress)              |
| `feature`      | para adicionar, remover ou modificar uma funcionalidade                     |
| `experimental` | para testar algo novo que não é necessariamente um problema                 |
| `hotfix`       | para corrigir rapidamente problemas críticos, geralmente com solução temporária |
| `bugfix`       | para corrigir um erro (bug)                                                  |


🔧 Exemplo prático:

Se você vai resolver os exercícios de 14 a 20:

> git checkout -b: cria uma nova branch e já muda para ela automaticamente:
```bash
git checkout -b wip-seunome-exercicios-14-ao-20
```
---

### 4. Faça suas alterações e adicione os arquivos
Depois de escrever o código, volte ao terminal e execute:

> git add: adiciona arquivos ao staging area, ou seja, prepara os arquivos para serem incluídos no próximo commit:
```bash
git add .
```
Isso adiciona todos os arquivos modificados para serem preparados para envio.

---

### 5. Crie um commit com uma mensagem clara

> git commit -m: cria um commit, que é um ponto de salvamento no histórico do Git, também permite que você passe uma mensagem de commit diretamente na linha de comando:
```bash
git commit -m "Adicionando exercícios da lista 14 a 20"
```
O comando serve para registrar (ou salvar) as mudanças que você fez no código no repositório local do Git, junto com uma mensagem explicando o que foi alterado.

---

### 6. Envie sua branch para o GitHub (push)
Se for a primeira vez que envia essa branch:

```bash
git push --set-upstream origin wip-seunome-exercicios-14-ao-20
```
Se já tiver enviado antes:

```bash
git push
```
---

### 7. Crie um Pull Request
1. Vá até o seu repositório no GitHub.

2. Clique na aba Pull Requests.

3. Clique em "New Pull Request".

4. Compare sua branch com a main do repositório original.

5. Escreva um título e uma descrição clara:

- **Título**: `Adicionar Exercícios das Listas 14 a 20`
- **Descrição**:  
  > Adicionando branch que satisfaz a solicitação da Issue `[número da issue]` - `[descrição da issue]`.  
  > A branch implementa os arquivos na pasta `[adicionar o caminho da pasta que foi modificada, em caso de código, como testes unitários, por exemplo]`.

6. Clique em "Create Pull Request".

Agora o professor poderá revisar e aceitar sua contribuição.


***


## 🛠️ Dicas úteis

* Verifique se seu fork está atualizado com a main do repositório original. Importante para quem já realizou pull request e deseja realizar uma nova contribuição.
Para atualizar o repositório original para sua cópia (fork) e IDE, realize os seguintes comandos:

1. Abra o terminal na pasta do projeto e digite:
```bash
git remote -v
```
Caso veja algo assim:
```perl
origin  https://github.com/seu-usuario/java-exercicios.git (fetch)
origin  https://github.com/seu-usuario/java-exercicios.git (push)
```
Faça os passos 2 e 3. Isso significa que o Git não conhece o repositório original (upstream) ainda.

2. Adicione o repositório original como upstream (só precisa fazer 1 vez)
```bash
git remote add upstream https://github.com/profpantoja/java-exercicios.git
```
3. Verifique se adicionou corretamente
```bash
git remote -v
```
Agora deve aparecer:
```perl
origin    https://github.com/seu-usuario/java-exercicios.git (fetch)
upstream  https://github.com/profpantoja/java-exercicios.git (fetch)
```
4. Buscar as atualizações do repositório original
```bash
git fetch upstream
```
Isso traz os dados mais recentes do repositório original, mas ainda não atualiza sua branch main.

5. Comparar e/ou sincronizar sua main com a main original.

Para ver se sua main está desatualizada:
```bash
git status
```
Agora, para atualizar sua main com a original:
```bash
git checkout main
```
E então rode:
```bash
git merge upstream/main
```
* Sempre use nomes descritivos para suas branches.

* Commits pequenos e bem descritos ajudam a manter o repositório organizado.

### 📥 Criar uma branch a partir de outra
Se quiser criar uma nova branch baseada em outra já existente:

```bash
git checkout -b wip-nova-branch
```

***

### 🧭 Em caso de dúvida...
* Se algo der errado:

   * Pergunte ao professor ou monitores.

   * Consulte os tutoriais da wiki.

   * Use o comando git status para ver o que está acontecendo.

