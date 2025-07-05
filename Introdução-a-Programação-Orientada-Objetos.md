
Abordo aqui os conceitos fundamentais e iniciais da Programação Orientada a Objetos (POO).

---

## 1. O que é Programação Orientada a Objetos?

A Programação Orientada a Objetos (POO) é um paradigma de programação que se baseia na ideia de "objetos" para representar entidades do mundo real ou abstratas. Cada objeto possui suas próprias características (dados) e comportamentos (ações).

O objetivo principal da POO é aproximar o mundo digital do mundo real, tornando o código mais intuitivo, organizado, seguro e reutilizável.

---

## 2. Como era antes da POO?

Antes da POO, o paradigma dominante era a Programação Procedural. Nela, o foco estava nas funções (procedimentos) e no fluxo sequencial de execução do programa. Os dados e as funções que operavam sobre esses dados eram entidades separadas, o que poderia levar a um código complexo e de difícil manutenção, especialmente em sistemas grandes.

### Exemplo de Código Procedural:

```java
// Dados e funções estão separados
int idade;
String nome;

void imprimirDados() {
    System.out.println(nome + " tem " + idade + " anos.");
}
```

---

## 3. Conceitos Essenciais: Classes e Objetos

### Classe

Uma Classe é um molde ou um projeto para criar objetos. Ela define um conjunto de atributos e métodos que os objetos criados a partir dela terão. Pense na classe como a planta de uma casa: ela descreve todos os detalhes, mas não é a casa em si.

### Objeto

Um Objeto é uma instância de uma classe. É a materialização do molde. Se a classe é a planta da casa, o objeto é a casa construída. A partir de uma única classe, podemos criar múltiplos objetos, cada um com suas próprias características.

### Exemplo Prático: Classe Carro e seus Objetos

![](https://miro.medium.com/v2/resize:fit:720/format:webp/1*KrG9NAWZ7JastNUeNpOAGg.png)

---

Vamos imaginar uma classe Carro.

- Classe: Carro  
- Propriedades (Atributos): Cor, Modelo  
- Métodos (Ações): parar(), andar()  

Objetos criados:

- Objeto 1: Um Carro com Cor "Vermelho" e Modelo "X".  
- Objeto 2: Um Carro com Cor "Azul" e Modelo "Z".  
- Objeto 3: Um Carro com Cor "Amarelo" e Modelo "W".  

Todos os objetos (Carro 1, Carro 2, Carro 3) foram criados a partir da mesma classe Carro e, portanto, compartilham os mesmos métodos (parar() e andar()), mas cada um possui valores diferentes para seus atributos (cor e modelo).

---

## 4. Atributos e Métodos

### Atributos

Atributos (ou propriedades) são as variáveis que armazenam as características ou os dados de um objeto. Eles representam o estado de um objeto.

Exemplos para um objeto Pessoa: nome, idade, cpf, corDoCabelo.

### Métodos

Métodos são as ações ou comportamentos que um objeto pode realizar. Eles definem o que o objeto pode fazer.

Exemplos para um objeto Pessoa: andar(), falar(), estudar(), dormir().

### Exemplo em Código Java:

```java
// A classe Pessoa define o molde
public class Pessoa {
    // Atributos
    String nome;
    int idade;

    // Método
    void falar() {
        System.out.println("Olá, meu nome é " + nome);
    }
}
```

---

## 5. Os Pilares da POO

A POO é sustentada por quatro conceitos fundamentais, conhecidos como os Pilares da POO.

---

### 1. Abstração

Abstração é a capacidade de focar nos aspectos essenciais de um objeto, ignorando os detalhes irrelevantes para um determinado contexto. Ao modelar um Aluno para um sistema escolar, nos concentramos em atributos como nome, matrícula e notas, e em métodos como estudar() e apresentar(). Características como corDosOlhos ou altura seriam irrelevantes e, portanto, abstraídas.

#### Exemplo de Abstração em Código:

```java
// Focamos apenas no que é essencial para um Aluno no sistema
public class Aluno {
    // Atributos essenciais
    String nome;
    int idade;
    String matricula;

    // Métodos essenciais
    void apresentar() {
        System.out.println("Olá, meu nome é " + nome);
    }

    void estudar() {
        System.out.println("[Aluno]: Estou estudando...");
    }
}
```

---

### 2. Encapsulamento

Encapsulamento é o ato de proteger os dados (atributos) de um objeto, expondo apenas os métodos necessários para interagir com eles. Isso garante a integridade dos dados e permite que o objeto controle como suas propriedades são acessadas ou modificadas.

---

### 3. Herança

Herança permite que uma classe (subclasse) herde atributos e métodos de outra classe (superclasse), promovendo a reutilização de código. Isso permite a criação de hierarquias e facilita a manutenção do sistema.

---

### 4. Polimorfismo

Polimorfismo permite que objetos de diferentes classes respondam à mesma mensagem (chamada de método) de maneiras específicas. A palavra significa "muitas formas".


---

### 📥 Faça o download da apresentação 

PDF: 

[Baixe a apresentação de slides (PDF)](https://github.com/user-attachments/files/21078283/IntroducaoPOO.pdf)




