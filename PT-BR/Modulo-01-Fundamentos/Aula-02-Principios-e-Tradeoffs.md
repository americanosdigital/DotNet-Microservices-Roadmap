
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
# Aula 02 — Princípios, benefícios e trade-offs

## Princípios importantes
1. **Autonomia:** o serviço pode executar e evoluir sem depender de implantação coordenada de todos os outros.
2. **Responsabilidade de negócio:** cada serviço representa uma capacidade coesa.
3. **Baixo acoplamento:** detalhes internos não devem ser compartilhados.
4. **Contratos explícitos:** APIs e eventos definem como os serviços interagem.
5. **Resiliência:** falhas parciais devem ser esperadas e tratadas.
6. **Observabilidade:** logs, métricas e traces ajudam a entender o comportamento distribuído.

## Benefícios possíveis
- Implantação independente.
- Escala direcionada aos serviços mais exigidos.
- Autonomia de equipes.
- Evolução tecnológica por domínio, quando justificada.

## Custos e riscos
- Falhas de rede e latência.
- Consistência de dados mais complexa.
- Monitoramento e troubleshooting distribuídos.
- Versionamento de contratos.
- Segurança entre serviços.
- Mais infraestrutura e automação.

## Exemplo de falha parcial
Se o Product Service estiver indisponível, o Order Service não deve ficar preso indefinidamente esperando uma resposta. Defina timeout, política de retry limitada e comportamento alternativo adequado ao negócio.

## Exercício
Para cada benefício listado, escreva um custo associado. Depois avalie se o benefício é relevante para o cenário escolhido na Aula 01.

## Checklist
- [ ] Sei explicar por que microsserviços não são automaticamente melhores.
- [ ] Identifico falhas parciais como parte normal de sistemas distribuídos.
- [ ] Consigo relacionar autonomia a responsabilidade operacional.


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
