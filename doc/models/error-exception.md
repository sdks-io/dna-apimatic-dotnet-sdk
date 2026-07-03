
# Error Exception

Generic error body returned for some failed requests.

*This model accepts additional fields of type object.*

## Structure

`ErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Code` | `int?` | Optional | - |
| `MessageProperty` | `string` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is ErrorException)
    {
        // TODO: Handle ErrorException
        Console.WriteLine(e.Message);
    }
}
```

