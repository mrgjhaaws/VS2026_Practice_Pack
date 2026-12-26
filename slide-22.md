# Slide 22/32: EF Core 10

EF Core C# classes को tables से जोड़ता है। Practice project SQLite use करता है ताकि बिना setup चले।

### Slide content

```text
NuGet: Microsoft.EntityFrameworkCore.SqlServer, Microsoft.EntityFrameworkCore.Tools
Package Manager Console:
Add-Migration Init
Update-Database
CODE:
var big = db.Orders.Where(o => o.Amount > 1000).ToList();
```

**Pro Tip:** Production में migration का SQL पहले review करो।

**Practice folder:** `practice/S22_EFCore`

### Practice

Filter को Amount > 2000 करो।

### Answer

Big orders: 1
