## Query Example
### Query
```csharp
public class GetCustomerByIdQuery : IQuery<Customer>
{
  public int Id { get; set; }
}
```

### Query Handler
```csharp
public class GetCustomerByIdQueryHandler : IQueryHandler<GetCustomerByIdQuery, Customer>
{
    private readonly ICustomerQueryRepository repository;

    public Handler(ICustomerQueryRepository repository)
    {
        this.repository = repository;
    }

    public async Task<Customer> Handle(GetCustomerByIdQuery query, CancellationToken cancellationToken = default(CancellationToken))
    {
        return await this.repository.GetByIdAsync(query.Id, cancellationToken);
    }
}
```

### Query Invocation
```csharp
var query = new new GetCustomerByIdQuery { Id = 3 };
```
```csharp
var customer = await Mediator.Send(query);
```