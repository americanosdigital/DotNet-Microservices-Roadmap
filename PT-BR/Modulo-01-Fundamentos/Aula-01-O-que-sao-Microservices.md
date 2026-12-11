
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

# Módulo 01 — Fundamentos de Microservices
# Aula 01 — O que são Microservices

## Objetivos
- Entender o conceito de arquitetura de microsserviços.
- Identificar autonomia, responsabilidade de negócio e implantação independente.
- Reconhecer quando microsserviços são uma boa escolha — e quando não são.

## Conceito
Microservices (microsserviços) são uma abordagem arquitetural na qual uma aplicação é composta por serviços pequenos e autônomos, organizados em torno de capacidades de negócio. Cada serviço pode ser desenvolvido, testado, implantado e escalado independentemente, expondo contratos bem definidos para os demais componentes.

Um microsserviço não é simplesmente uma API pequena. Ele precisa ter uma responsabilidade de negócio clara, baixo acoplamento com outros serviços e controle sobre seus dados.

## Exemplo: comércio eletrônico
- **Product Service:** catálogo, descrição e preço dos produtos.
- **Order Service:** criação e acompanhamento de pedidos.
- **Payment Service:** processamento ou simulação de pagamentos.
- **Identity Service:** identidade e autenticação.

Cada serviço é responsável por suas regras e dados. O Order Service não deve alterar diretamente as tabelas internas do Product Service.

## Monólito versus microsserviços

| Critério | Monólito | Microsserviços |
|---|---|---|
| Implantação | Aplicação como unidade | Serviços independentes |
| Comunicação interna | Chamadas no mesmo processo | Rede e mensagens |
| Dados | Frequentemente compartilhados | Propriedade por serviço |
| Complexidade operacional | Geralmente menor | Geralmente maior |
| Escalabilidade | Escala da aplicação | Escala por serviço |

## Quando considerar
Considere microsserviços quando existirem domínios bem delimitados, equipes capazes de operar serviços independentes, necessidades distintas de escala ou ciclos de entrega separados.

Evite adotá-los apenas por tendência. Um monólito modular bem estruturado costuma ser uma opção mais simples para produtos pequenos ou equipes reduzidas.

## Atividade prática
1. Escolha um sistema conhecido (loja virtual, banco ou streaming).
2. Liste cinco capacidades de negócio.
3. Proponha serviços candidatos.
4. Explique quais dados cada serviço deveria controlar.

## Checklist
- [ ] Consigo explicar o que caracteriza um microsserviço.
- [ ] Sei diferenciar serviço autônomo de uma API apenas separada.
- [ ] Entendo os custos de comunicação e operação distribuídas.

## Referências
- [Microsoft — Microservices with .NET](https://dotnet.microsoft.com/en-us/apps/aspnet/microservices)
- [Microsoft Learn — .NET Microservices Architecture](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/)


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
