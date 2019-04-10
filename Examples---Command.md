## Command Example

### Command
```csharp
public class SetCustomerInactiveCommand : ICommand<Customer>
{
    public Customer Customer { get; set; }
}
```

### Command Handler
```csharp
public class SetCustomerInactiveCommandHandler : ICommandHandler<SetCustomerInactiveCommand, Customer>
{
    private readonly ICustomerCommandRepository repository;

    public Handler(ICustomerCommandRepository repository)
    {
        this.repository = repository;
    }

    public async Task<Customer> Handle(SetCustomerInactiveCommand command, CancellationToken cancellationToken)
    {
        command.Customer.IsActive = false;

        return await this.repository.UpdateAsync(command.Customer.Id, command.Customer, cancellationToken);
    }
}
```

### Command Invocation
```csharp
var command = new new SetCustomerInactiveCommand { Customer = someCustomer };

await Mediator.Send(command);
```