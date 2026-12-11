# Aula 02 — Mensageria com RabbitMQ

## Comunicação assíncrona
Com mensagens, o produtor publica uma informação e o consumidor a processa no seu próprio ritmo. Isso reduz dependência temporal, mas introduz entrega repetida, ordenação e consistência eventual.

## Conceitos
- **Producer:** publica mensagens.
- **Exchange:** recebe e roteia publicações.
- **Queue:** armazena mensagens até o consumo.
- **Binding:** associa exchange e fila.
- **Consumer:** processa mensagens.
- **Acknowledgement:** confirma o processamento.

## Exemplo de evento
```csharp
public sealed record OrderCreated(
    Guid OrderId,
    DateTimeOffset OccurredAt);
```

O evento descreve algo que aconteceu. Evite publicar entidades completas do banco ou dados sensíveis desnecessários.

## Fluxo
1. Order Service publica `OrderCreated`.
2. RabbitMQ roteia a mensagem para a fila configurada.
3. Inventory Service consome a mensagem.
4. O consumidor valida, processa e confirma a mensagem.

## Cuidados de produção
- Mensagens podem ser entregues mais de uma vez.
- O consumidor deve ser idempotente.
- Configure durable queues e persistent messages conforme a necessidade.
- Planeje retry e Dead Letter Exchange/Queue.
- Monitore tamanho de filas e mensagens não confirmadas.

## Exercício
Suba RabbitMQ localmente, publique um evento e implemente um consumidor que registre o `OrderId`.
