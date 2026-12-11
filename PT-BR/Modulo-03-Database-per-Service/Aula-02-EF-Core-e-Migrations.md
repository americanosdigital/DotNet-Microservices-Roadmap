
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

# Módulo 03 — Database per Service
# Aula 02 — Entity Framework Core e migrations

## Objetivos
Configurar persistência relacional no serviço proprietário dos dados.

## Entidade simples
```csharp
public sealed class Product
{
    public int Id { get; private set; }
    public string Name { get; private set; } = string.Empty;
    public decimal Price { get; private set; }

    private Product() { }

    public Product(string name, decimal price)
    {
        if (string.IsNullOrWhiteSpace(name))
            throw new ArgumentException("Name is required.");

        if (price < 0)
            throw new ArgumentOutOfRangeException(nameof(price));

        Name = name;
        Price = price;
    }
}
```

## Configuração
Instale os pacotes compatíveis com a versão do EF Core utilizada:
```bash
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
dotnet add package Microsoft.EntityFrameworkCore.Design
```

Configure o contexto:
```csharp
builder.Services.AddDbContext<ProductDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("ProductDatabase")));
```

Crie e aplique migrations:
```bash
dotnet ef migrations add InitialCreate
dotnet ef database update
```

## Boas práticas
- Migrations pertencem ao serviço que controla o banco.
- Valide dados na aplicação e no banco.
- Use transações locais para operações dentro do mesmo banco.
- Não exponha entidades de persistência como contrato público automaticamente.

## Exercício
Implemente CRUD de produtos, migrations e testes de integração com banco de teste.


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
