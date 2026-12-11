
--------------------------------------------------------------------------------------------------------------------------------------------------
<div>

<hr />

<h2>☕ Apoie o meu trabalho</h2>

<p>Se você acha este projeto útil e gostaria de apoiar meu aprendizado contínuo e minhas contribuições para projetos de código aberto (open source), considere me pagar um café!</p>

<h2>☕ Support my work</h2>

<p>If you find this project useful and would like to support my ongoing learning and my contributions to open-source projects, please consider buying me a coffee!</p>

<p align="center">
  <a href="https://www.paypal.com/donate/?hosted_button_id=YUM9WDEBUMNXL">
    <img src="https://img.shields.io/badge/PayPal-Donate-0070BA?style=for-the-badge&logo=paypal&logoColor=white" alt="Doar pelo PayPal">
  </a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://www.buymeacoffee.com/americanosdigital" target="_blank">
    <img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=&slug=americanosdigital&button_colour=5F7FFF&font_colour=ffffff&font_family=Cookie&outline_colour=000000&coffee_colour=FFDD00" alt="Buy me a coffee">
  </a>
</p>

<p>Obrigado pelo seu apoio! ❤️</p>
<p>Thank you for your support! ❤️</p>

<hr />

</div>
--------------------------------------------------------------------------------------------------------------------------------------------------

# Módulo 02 — Construindo Microservices com .NET
# Aula 01 — Criando o primeiro microservice com ASP.NET Core

## Objetivos
Criar uma API mínima que represente um serviço independente e compreender sua estrutura inicial.

## Pré-requisitos
- C# e ASP.NET Core Web API.
- .NET SDK instalado.
- Terminal ou Visual Studio.
- Noções de HTTP e REST.

> Este roadmap utiliza .NET 10 LTS como linha de referência. Confira o SDK e o ciclo de suporte na documentação oficial antes de iniciar o ambiente.

## Criar o serviço
```bash
dotnet new webapi -n ProductService
cd ProductService
dotnet run
```

Ajuste o projeto para expor um endpoint simples. Exemplo minimalista:

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/health", () => Results.Ok(new
{
    service = "ProductService",
    status = "Healthy"
}));

app.MapGet("/products/{id:int}", (int id) =>
{
    var product = new { Id = id, Name = "Keyboard", Price = 199.90m };
    return Results.Ok(product);
});

app.Run();
```

O exemplo é didático e usa dados em memória. Ainda não representa persistência nem validação de produção.

## Responsabilidade do serviço
ProductService deve controlar operações do catálogo. Outros serviços acessam seu contrato HTTP ou recebem eventos; não devem consultar diretamente suas tabelas internas.

## Teste
```bash
curl http://localhost:5000/health
curl http://localhost:5000/products/1
```

A porta real pode variar conforme o perfil de execução exibido pelo `dotnet run`.

## Exercício
- Crie endpoints para listar e consultar produtos.
- Retorne 404 quando o produto não existir.
- Documente o contrato de resposta.


--------------------------------------------------------------------------------------------------------------------------------------------------
<div>

<hr />

<h2>☕ Apoie o meu trabalho</h2>

<p>Se você acha este projeto útil e gostaria de apoiar meu aprendizado contínuo e minhas contribuições para projetos de código aberto (open source), considere me pagar um café!</p>

<h2>☕ Support my work</h2>

<p>If you find this project useful and would like to support my ongoing learning and my contributions to open-source projects, please consider buying me a coffee!</p>

<p align="center">
  <a href="https://www.paypal.com/donate/?hosted_button_id=YUM9WDEBUMNXL">
    <img src="https://img.shields.io/badge/PayPal-Donate-0070BA?style=for-the-badge&logo=paypal&logoColor=white" alt="Doar pelo PayPal">
  </a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://www.buymeacoffee.com/americanosdigital" target="_blank">
    <img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=&slug=americanosdigital&button_colour=5F7FFF&font_colour=ffffff&font_family=Cookie&outline_colour=000000&coffee_colour=FFDD00" alt="Buy me a coffee">
  </a>
</p>

<p>Obrigado pelo seu apoio! ❤️</p>
<p>Thank you for your support! ❤️</p>

<hr />

</div>
--------------------------------------------------------------------------------------------------------------------------------------------------
