# 💰 Sistema de Saque Bancário em Java

Este projeto é uma aplicação simples em Java que simula um sistema de saque bancário, com validações de saldo e limite de saque, utilizando tratamento de exceções personalizadas.
## 📌 Funcionalidades

* Entrada de dados via terminal:

  * Saldo inicial
  * Limite de saque
  * Valor do saque
* Validação de regras:

  * Não permite saque acima do limite
  * Não permite saque maior que o saldo disponível
* Tratamento de erros com exceção personalizada
* Exibição do novo saldo após saque bem-sucedido

---

## 🧱 Estrutura do Projeto

O projeto é composto por três classes principais:

### 1. `Principal`

Classe responsável pela execução do programa.

* Captura os dados do usuário
* Cria uma conta
* Executa a operação de saque
* Trata possíveis erros

---

### 2. `Conta`

Classe que representa uma conta bancária.

**Atributos:**

* `saldo`: valor disponível na conta
* `limiteSaque`: valor máximo permitido por saque

**Métodos:**

* `getSaldo()`: retorna o saldo atual
* `sacar(double valor)`: realiza o saque com validações

---

### 3. `ContaException`

Classe de exceção personalizada.

* Herda de `RuntimeException`
* Utilizada para lançar erros específicos do sistema bancário

---

## ⚙️ Regras de Negócio

O sistema segue duas regras principais:

1. ❌ Não é permitido sacar um valor maior que o limite de saque
2. ❌ Não é permitido sacar um valor maior que o saldo disponível

Caso alguma dessas regras seja violada, uma exceção será lançada com uma mensagem apropriada.

---

## ▶️ Como Executar

1. Compile os arquivos:

```bash
javac projeto/*.java
```

2. Execute o programa:

```bash
java projeto.Principal
```

---

## 🖥️ Exemplo de Execução

```text
Digite o saldo inicial: 1000
Digite o limite de saque: 500
Digite o valor para saque: 300

Saque realizado com sucesso
Novo saldo: 700.0
```

### Exemplo com erro:

```text
Digite o saldo inicial: 1000
Digite o limite de saque: 500
Digite o valor para saque: 600

Erro: valor excede o limite de saque.
```

---

## 📚 Conceitos Utilizados

* Programação Orientada a Objetos (POO)
* Encapsulamento
* Tratamento de Exceções
* Exceções personalizadas
* Entrada de dados com `Scanner`

---

## 👨‍💻 Autor

Projeto desenvolvido por João Pedro Altini Schmitz para fins de estudo em Java.

---

## 📄 Licença

Este projeto é livre para uso educacional.
