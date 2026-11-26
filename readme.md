# CalculadoraDesconto

Aplicação de console desenvolvida em C# para calcular o preço final de um produto após a aplicação de um desconto percentual.

## Objetivo

O projeto permite calcular o valor final com desconto a partir de um preço inicial e um percentual informado, garantindo também a validação de entradas inválidas (como valores negativos ou percentuais acima de 100%).

## Como executar

### Pré-requisito

- Ter o SDK do .NET instalado.

### Executar a aplicação

Abra o terminal na pasta principal do projeto (`CalculadoraDesconto`) e execute:

```bash
dotnet run --project .\CalculadoraDesconto.App\CalculadoraDesconto.App.csproj
```

Informe o preço e o percentual de desconto quando solicitado. O programa apresentará o valor total formatado em moeda.

## Testes automatizados

O projeto utiliza testes unitários com xUnit para verificar o comportamento do cálculo em diferentes cenários:

- Aplicação de descontos com valores válidos (incluindo 0% e 100%).
- Lançamento de exceção (`ArgumentOutOfRangeException`) para preços negativos ou percentuais fora do intervalo de 0 a 100.

Para executar os testes, use:

```bash
dotnet test .\CalculadoraDesconto.sln
```

Para verificar a compilação da solução:

```bash
dotnet build .\CalculadoraDesconto.sln
```

## Estrutura do projeto

```text
CalculadoraDesconto/
├── CalculadoraDesconto.sln
├── CalculadoraDesconto.App/
│   ├── Program.cs
│   └── CalculadoraDesconto.cs
└── CalculadoraDesconto.Tests/
    └── CalculadoraDescontoTests.cs
```

## Resultado esperado

A aplicação deve apresentar o valor final após o desconto sem erros de compilação. Os testes automatizados devem validar tanto os cálculos corretos quanto o tratamento de exceções para entradas inválidas, sendo executados sem falhas.