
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
# Aula 03 — Clean Architecture e injeção de dependência

## Organização interna
Microsserviços podem usar arquiteturas internas diferentes. Para um serviço com regras relevantes, Clean Architecture ajuda a manter o domínio independente de detalhes de infraestrutura.

Exemplo de organização:
```text
ProductService/
  src/
    ProductService.Api/
    ProductService.Application/
    ProductService.Domain/
    ProductService.Infrastructure/
  tests/
    ProductService.UnitTests/
```

## Responsabilidades
- **Domain:** entidades, objetos de valor e regras centrais.
- **Application:** casos de uso e orquestração.
- **Infrastructure:** banco de dados, mensageria e integrações externas.
- **Api:** endpoints HTTP, autenticação e composição das dependências.

## Injeção de dependência
A camada de aplicação depende de abstrações, e a infraestrutura fornece implementações.

```csharp
public interface IProductRepository
{
    Task<Product?> GetByIdAsync(
        int id,
        CancellationToken cancellationToken);
}
```

Registro ilustrativo:
```csharp
builder.Services.AddScoped<IProductRepository, ProductRepository>();
```

## Cuidados
Não crie camadas e interfaces sem necessidade. A arquitetura deve tornar regras e testes mais claros, não apenas aumentar a quantidade de projetos.

## Exercício
Implemente um caso de uso `GetProductById`, injete um repositório e escreva um teste unitário usando uma implementação simulada.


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
