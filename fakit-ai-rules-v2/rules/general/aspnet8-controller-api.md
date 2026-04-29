# ASP.NET 8 Controller/API rules

## Controller style

- Keep controllers thin; move business logic to services/helpers where the project already has a place for it.
- Use request DTOs for inputs and response DTOs/ViewModels for outputs.
- Return the unified `ApiResponse<T>` shape.
- Do not return inconsistent anonymous objects unless matching an existing page contract is required.
- Keep action names and routes stable unless a migration is explicitly requested.

## Compatibility rules

- Do not rewrite existing MVC controller actions into Minimal APIs unless requested.
- Do not introduce EF Core for a single feature if the module uses `DBFunc` / `SqlHelper`.
- Do not change authentication/SSO behavior without a dedicated review.
- Do not move large SQL blocks without verifying binding names and OleDb binding order.

## Recommended action structure

```csharp
[HttpPost]
public IActionResult Search([FromBody] SearchRequest request)
{
    try
    {
        var result = _service.Search(request);
        return Ok(ApiResponse.Success(result, "查詢成功"));
    }
    catch (BusinessException ex)
    {
        return BadRequest(ApiResponse.Fail(ex.Message));
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, "Search failed");
        return StatusCode(500, ApiResponse.Fail("系統發生錯誤，請稍後再試"));
    }
}
```
