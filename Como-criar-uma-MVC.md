# 📚 Model-View-Controller (MVC) em Java

Este guia tem como objetivo explicar o padrão de arquitetura **MVC (Model-View-Controller)** aplicado em projetos Java, com exemplos práticos e organização de código.

---

## 🎯 O que é o MVC?

**MVC** é um padrão de projeto que separa uma aplicação em três camadas principais:

| Camada      | Função Principal                                        |
|-------------|---------------------------------------------------------|
| **Model**   | Representa os dados e a lógica de negócios              |
| **View**    | Responsável pela interface e entrada de dados do usuário|
| **Controller** | Controla o fluxo da aplicação e a comunicação entre Model e View |

---

## 🔄 Diagrama de Fluxo (Texto)

```
Usuário ⇄ View ⇄ Controller ⇄ Model ⇄ DAO ⇄ Banco de Dados
                              ↑
                           Lógica
```
![image](https://github.com/user-attachments/assets/862a8e0d-2407-44f3-85ff-46d04acf3c64)

### 🚦 Funcionamento do Fluxo MVC (Conforme o quadro)
1. O usuário interage com a View (entrada de dados, clique, texto).

2. A View envia essa ação para o Controller.

3. O Controller processa o que foi enviado e, se necessário, faz requisições ao Model (como salvar, buscar ou atualizar dados).

4. O Model acessa o banco de dados (através de um DAO - Data Access Object).

5. O resultado retorna do Model para o Controller, que então atualiza a View.
---

## 🗂 Estrutura de Diretórios

```
src/
├── view/
│   └── PessoaScan.java          -> Classe que interage com o usuário (entrada/saída)
├── controller/
│   └── PessoaController.java    -> Classe que faz o meio de campo View <-> Model
├── model/
│   └── Pessoa.java              -> Classe que representa os dados (nome, etc.)
├── dao/
│   └── PessoaDAO.java           -> Classe que salva, busca, edita e remove do banco
└── db.txt (simulação de banco)
```

---

## 💡 Exemplo Prático: Cadastro de Pessoa


### 🔹 1. Model (Pessoa.java)

```java
package model;

import dao.PessoaDAO;

public class Pessoa {
    private String nome;

    public Pessoa() {}

    public Pessoa(String nome) {
        this.nome = nome;
    }

    public String getNome() {
        return nome;
    }

    public void setNome(String nome) {
        this.nome = nome;
    }

    public void salvar() {
        PessoaDAO dao = new PessoaDAO();
        dao.salvar(this);
    }
}
```

### 🔸 2. DAO (PessoaDAO.java)

```java
package dao;

import model.Pessoa;

public class PessoaDAO {
    public void salvar(Pessoa p) {
        // Simulação de persistência
        System.out.println("Salvando '" + p.getNome() + "' no banco de dados...");
        // Aqui entraria lógica real com SQL ou arquivos
    }
}
```

### 🔹 3. Controller (PessoaController.java)

```java
package controller;

import model.Pessoa;

public class PessoaController {
    public void salvarPessoa(String nome) {
        Pessoa p = new Pessoa();
        p.setNome(nome);
        p.salvar();
    }
}
```

### 🔸 4. View (PessoaScan.java)

```java
package view;

import controller.PessoaController;
import java.util.Scanner;

public class PessoaScan {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.print("Digite o nome da pessoa: ");
        String nome = sc.nextLine();

        PessoaController pc = new PessoaController();
        pc.salvarPessoa(nome);
    }
}
```

---

## ✅ Boas Práticas

- Nunca acesse diretamente o `Model` ou `DAO` na `View`.
- Sempre use o `Controller` para orquestrar as ações.
- Separe as responsabilidades para facilitar a manutenção e testes.
- Use o padrão DAO para isolar o acesso a dados (SQL, arquivos, APIs).

---

## ❌ Má Prática (Evite)

```java
// ERRADO! A View acessando diretamente o Model e DAO
Pessoa p = new Pessoa();
p.setNome("João");
PessoaDAO dao = new PessoaDAO();
dao.salvar(p);
```

---

## 📌 Conclusão

O padrão MVC torna o sistema mais organizado, flexível e fácil de manter. Em Java, ele pode ser implementado mesmo sem frameworks, sendo ideal para projetos didáticos, testes e desenvolvimento de lógica.



