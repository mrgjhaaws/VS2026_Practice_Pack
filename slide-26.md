# Slide 26/32: Web API: WCF का आज

Web API JSON देता है।

### Slide content

```text
Template: ASP.NET Core Web API
CODE:
app.MapGet("/api/fruits",
    () => new[] { "Apple", "Mango" });
OUTPUT (JSON):
["Apple","Mango"]
Fast service-to-service: gRPC
पुराना WCF migrate करना है: CoreWCF
```

**Pro Tip:** .http file से API वहीं test करो।

**Practice folder:** `practice/S26_FruitApi`

### Practice

/api/fruits/count endpoint जोड़ो।

### Answer

app.MapGet("/api/fruits/count", () => 2);
