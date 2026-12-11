# Aula 03 — Eventos, contratos e versionamento

## Command versus Event
- **Command:** solicita que algo seja feito (`ReserveInventory`).
- **Event:** informa que algo aconteceu (`InventoryReserved`).

Um evento deve ser nomeado no passado e representar um fato de negócio.

## Contrato de evento
```json
{
  "eventId": "9f3b7e8c-1d9a-4e7c-ae3f-123456789abc",
  "eventType": "OrderCreated",
  "occurredAt": "2026-01-15T10:30:00Z",
  "version": 1,
  "data": {
    "orderId": "d4f6b0d8-8a0a-4e62-b7f5-123456789abc"
  }
}
```

O identificador é ilustrativo. Em sistemas reais, defina convenções consistentes para envelope, schema e rastreabilidade.

## Evolução compatível
- Prefira adicionar campos opcionais quando isso for compatível com consumidores existentes.
- Não altere o significado de um campo silenciosamente.
- Planeje versões incompatíveis.
- Documente quem publica e quem consome cada evento.

## Exercício
Crie um catálogo de eventos para o fluxo de pedidos e identifique produtores, consumidores, versão e política de compatibilidade.
