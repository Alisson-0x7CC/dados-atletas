# Projeto: Cadastro e Análise de Atletas

Este projeto foi desenvolvido como parte da segunda Certificação do curso **DEVstart**. O objetivo principal é aplicar os conceitos de **Programação Orientada a Objetos (POO)** em JavaScript, criando uma classe `Atleta` capaz de armazenar dados e realizar cálculos específicos.

## 🎯 Funcionalidades Principais

A classe `Atleta` encapsula todos os dados e lógicas relacionadas a um atleta, oferecendo as seguintes funcionalidades:

* **Armazenamento de Dados:** Guarda informações como nome, idade, peso, altura e um array de notas.
* **Cálculo de Categoria:** Determina a categoria do atleta com base em sua idade (Infantil, Juvenil, Adulto, etc.).
* **Cálculo de IMC:** Calcula o Índice de Massa Corporal (IMC) do atleta.
* **Cálculo de Média Válida:** Processa as notas, descarta o maior e o menor valor, e calcula a média dos valores restantes.
* **Exibição de Dados:** Apresenta um resumo completo com todas as informações e cálculos do atleta no console.

## 🚀 Tecnologias Utilizadas

* **JavaScript** (com foco em Classes e POO)
* **Node.js** (para execução do ambiente de script)

## ⚙️ Como Executar o Projeto

1.  **Clone o repositório:**
    (Lembre-se de substituir `seu-usuario` pelo seu nome de usuário no GitHub)
    ```bash
    git clone [https://github.com/seu-usuario/dados-atletas.git](https://github.com/seu-usuario/dados-atletas.git)
    ```

2.  **Navegue até o diretório do projeto:**
    ```bash
    cd dados-atletas
    ```

3.  **Execute o script:**
    ```bash
    node dados-atletas.js
    ```

## 🖥️ Exemplo de Saída no Console

A execução do script com os dados de exemplo produzirá a seguinte saída:

```
Nome: Cesar Abascal
Idade: 30
Peso: 80
Altura: 1.7
Notas: 10, 9.34, 8.42, 10, 7.88
Categoria: Adulto
IMC: 27.68166089965398
Média válida: 9.253333333333334
```

## 🧠 Desafios e Aprendizados

Este projeto foi uma excelente oportunidade para solidificar conceitos de Programação Orientada a Objetos:

* **Classes e `constructor`**: Aprofundei o entendimento sobre como estruturar um "molde" para objetos, utilizando o `constructor` para inicializar as propriedades de cada instância.
* **Encapsulamento com `this`**: O uso da palavra-chave `this` foi fundamental para acessar as propriedades do objeto dentro de seus próprios métodos.
* **Separação de Responsabilidades**: A prática de criar métodos específicos para calcular (`calcula...`) e outros para apenas obter (`obtem...`) os dados reforçou a importância de manter o código organizado e coeso.
* **Reutilização de Código**: A lógica para calcular a média válida, desenvolvida no projeto anterior, foi adaptada e integrada como um método de classe, demonstrando a modularidade do código.
