# Slide 12/32: Class, Property, Method

Class blueprint है, object उससे बनता है।

### Slide content

```text
CODE:
var p = new Product { Name = "Cake", Price = 250m };
Console.WriteLine(p.Total(2));

class Product
{
    public string Name { get; set; } = "";
    public decimal Price { get; set; }
    public decimal Total(int qty) => Price * qty;
}
OUTPUT: 500
```

**Pro Tip:** prop + Tab + Tab से property snippet।

**Practice folder:** `practice/S12_Classes`

### Practice

qty = 3 पर total निकालो।

### Answer

750
