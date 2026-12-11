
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
# Aula 03 — Consistência e transações distribuídas

## O problema
Uma operação de negócio pode envolver mais de um serviço. Uma transação SQL local não coordena automaticamente commits em bancos independentes.

Exemplo: criar pedido e reservar estoque. Se o pedido for salvo e a reserva falhar, o sistema precisa de uma estratégia de recuperação.

## Consistência eventual
Em fluxos assíncronos, serviços podem ficar temporariamente com visões diferentes do estado. Eventos e processos de compensação permitem convergir para um estado válido.

## Padrões relacionados
- **Saga:** coordena etapas locais e ações compensatórias.
- **Outbox:** persiste a alteração de negócio e o evento na mesma transação local.
- **Idempotência:** permite processar novamente uma mensagem sem repetir indevidamente o efeito.
- **Process Manager:** mantém o estado de um fluxo de negócio mais longo.

## Exemplo de fluxo
1. Order Service cria pedido como Pending.
2. Publica `OrderCreated`.
3. Inventory Service tenta reservar itens.
4. Publica `InventoryReserved` ou `InventoryReservationFailed`.
5. Order Service confirma ou cancela o pedido.

## Exercício
Desenhe o fluxo e descreva o que acontece se cada etapa falhar. Não use uma transação distribuída como solução automática; avalie primeiro o processo de negócio.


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
