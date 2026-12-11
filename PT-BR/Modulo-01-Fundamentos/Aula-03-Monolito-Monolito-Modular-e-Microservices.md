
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
# Aula 03 — Monólito, monólito modular e microsserviços

## Três estilos

### Monólito tradicional
Interface, regras de negócio e acesso a dados são entregues como uma unidade. Isso pode ser simples de desenvolver e operar, mas módulos mal separados tendem a criar dependências difíceis de alterar.

### Monólito modular
A aplicação continua sendo implantada como uma unidade, mas o código é dividido em módulos com limites explícitos, contratos internos e propriedade clara das responsabilidades. É uma boa etapa para descobrir limites de domínio antes de distribuir processos.

### Microsserviços
Os módulos tornam-se serviços implantáveis separadamente. A comunicação passa a envolver rede, contratos, autenticação entre serviços, observabilidade e consistência distribuída.

## Caminho de evolução recomendado
1. Comece entendendo o domínio.
2. Organize módulos e dependências.
3. Defina limites e contratos.
4. Meça gargalos e necessidades reais.
5. Extraia um serviço quando houver justificativa concreta.
6. Automatize deploy, monitoramento e operação.

## Exemplo de estrutura de monólito modular
```text
src/
  Store.Api/
  Modules/
    Catalog/
    Orders/
    Payments/
  BuildingBlocks/
```

A estrutura acima é ilustrativa. O objetivo é separar responsabilidades sem introduzir comunicação remota prematuramente.

## Exercício
Desenhe a mesma aplicação nos três estilos. Compare complexidade de deploy, testes, escalabilidade e impacto de uma falha.

## Checklist
- [ ] Diferencio monólito de monólito modular.
- [ ] Entendo que microsserviços têm custo operacional.
- [ ] Sei justificar uma extração de serviço por necessidade do domínio.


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
