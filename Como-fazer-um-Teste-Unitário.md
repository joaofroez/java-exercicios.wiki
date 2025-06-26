# 🧪 Como Fazer um Teste Unitário com JUnit

Testes unitários são fundamentais para garantir a qualidade e a estabilidade do seu código. Eles verificam as menores partes de uma aplicação (as "unidades", geralmente métodos) de forma isolada, garantindo que cada uma funcione como esperado.

Neste tutorial, vamos usar o **JUnit**, o framework de testes mais popular para **Java**.

---

## 1. O que é um Teste Unitário?

Imagine que você tem uma classe `Calculadora` com um método `somar(a, b)`. Um teste unitário para esse método seria um código que executa o método com valores conhecidos (por exemplo, 2 e 3) e verifica se o resultado é o esperado (neste caso, 5).

### ✅ Vantagens:

- **Encontrar bugs mais cedo:** É mais fácil e barato corrigir um bug na fase de desenvolvimento.
- **Facilitar a manutenção:** Você pode alterar o código com mais segurança, sabendo que os testes vão detectar erros.
- **Servir como documentação:** Os testes mostram como o seu código deve ser utilizado.

---

## 2. Configurando o JUnit no seu Projeto

Para usar o JUnit, adicione-o como dependência no seu projeto usando Maven ou Gradle.

### 🔧 Projetos com Maven

Adicione as seguintes dependências no seu `pom.xml`:

```xml
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter-api</artifactId>
    <version>5.10.2</version>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter-engine</artifactId>
    <version>5.10.2</version>
    <scope>test</scope>
</dependency>
```

### 🔧 Projetos com Gradle

Adicione as seguintes linhas no seu `build.gradle`:

```groovy
dependencies {
    testImplementation 'org.junit.jupiter:junit-jupiter-api:5.10.2'
    testRuntimeOnly 'org.junit.jupiter:junit-jupiter-engine:5.10.2'
}
```

---

## 3. Criando seu Primeiro Teste

### 📄 Passo 1: A Classe a ser Testada

```java
// src/main/java/com/example/Calculadora.java
package com.example;

public class Calculadora {

    public int somar(int a, int b) {
        return a + b;
    }

    public int subtrair(int a, int b) {
        return a - b;
    }

    public int multiplicar(int a, int b) {
        return a * b;
    }

    public double dividir(double a, double b) {
        if (b == 0) {
            throw new IllegalArgumentException("Divisor não pode ser zero");
        }
        return a / b;
    }
}
```

### 🧪 Passo 2: A Classe de Teste

```java
// src/test/java/com/example/CalculadoraTest.java
package com.example;

import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class CalculadoraTest {

    @Test
    void deveSomarDoisNumerosCorretamente() {
        Calculadora calc = new Calculadora();
        int resultado = calc.somar(5, 3);
        assertEquals(8, resultado, "A soma de 5 + 3 deveria ser 8");
    }

    @Test
    void deveLancarExcecaoAoDividirPorZero() {
        Calculadora calc = new Calculadora();
        assertThrows(IllegalArgumentException.class, () -> calc.dividir(10, 0));
    }
}
```

---

## 4. Entendendo as Anotações e Asserções

- `@Test`: Marca um método como um teste.
- `assertEquals(esperado, real)`: Verifica se dois valores são iguais.
- `assertThrows(tipoDeExcecao.class, ação)`: Verifica se a exceção esperada é lançada.
- `assertTrue(condição)` / `assertFalse(condição)`: Verifica condições booleanas.
- `assertNotNull(objeto)`: Verifica se um objeto não é nulo.

---

## 5. Executando os Testes

A maioria das IDEs (IntelliJ, Eclipse, VS Code) possui integração com JUnit. Basta clicar com o botão direito sobre a classe ou método de teste e escolher **Run Tests**.

Os resultados são exibidos com ícones:
- ✅ Verde: Testes que passaram.
- ❌ Vermelho: Testes que falharam.

---

## 🚀 Próximos Passos

- Explore outras anotações do JUnit:
  - `@BeforeEach`, `@AfterEach`, `@BeforeAll`, `@AfterAll`
- Use bibliotecas como **Mockito** para criar mocks e isolar testes de dependências externas.

---

🧠 *Testes bem escritos são seu escudo contra bugs futuros!*
