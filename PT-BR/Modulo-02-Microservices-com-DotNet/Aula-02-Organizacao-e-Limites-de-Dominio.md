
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
# Aula 02 — Organização e limites de domínio

## Por que os limites importam?
Um serviço deve agrupar regras que mudam juntas e pertencem ao mesmo contexto de negócio. Dividir por entidade técnica (por exemplo, uma API para cada tabela) costuma produzir serviços excessivamente fragmentados.

## DDD e Bounded Context
Um Bounded Context delimita onde um modelo de domínio e sua linguagem têm significado consistente. O conceito ajuda a identificar fronteiras candidatas para serviços.

Exemplo:
- Catálogo: produto comercial, descrição e preço anunciado.
- Pedidos: item solicitado, quantidade e preço registrado no momento da compra.
- Pagamentos: transação, autorização e status financeiro.

O mesmo conceito de produto pode ter representações diferentes em contextos diferentes.

## Contratos entre serviços
Prefira DTOs e contratos explícitos. Não compartilhe entidades do Entity Framework entre serviços.

```csharp
public sealed record ProductResponse(
    int Id,
    string Name,
    decimal Price);
```

## Exercício
Defina os limites de Product Service e Order Service. Liste o que pertence a cada um e quais informações precisam atravessar a fronteira.

## Checklist
- [ ] Cada serviço tem responsabilidade de negócio clara.
- [ ] Os modelos internos não são compartilhados diretamente.
- [ ] Os contratos externos são explícitos e versionáveis.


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
