# Aula 01 — Comunicação síncrona com HTTP

## Quando usar
HTTP/REST é útil quando o chamador precisa de uma resposta imediata, como consultar detalhes de um produto. O custo é criar dependência temporal: o serviço chamado precisa estar disponível para responder.

## HttpClientFactory
Registre clientes tipados ou nomeados para centralizar configuração e gerenciamento de conexões.

```csharp
builder.Services.AddHttpClient<ProductClient>(client =>
{
    client.BaseAddress = new Uri(
        builder.Configuration["Services:ProductService"]!);
});
```

Cliente ilustrativo:
```csharp
public sealed class ProductClient(HttpClient httpClient)
{
    public async Task<ProductDto?> GetAsync(
        int id,
        CancellationToken cancellationToken)
    {
        return await httpClient.GetFromJsonAsync<ProductDto>(
            $"/products/{id}", cancellationToken);
    }
}
```

## Boas práticas
- Defina timeout.
- Propague `CancellationToken`.
- Trate 404, 5xx e indisponibilidade.
- Evite chamadas em cascata desnecessárias.
- Não exponha detalhes internos do serviço remoto ao consumidor.

## Exercício
Faça Order Service consultar Product Service e trate produto inexistente e timeout.
