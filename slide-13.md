# Slide 13/32: Inheritance और Interface

Class एक base class लेती है और कई interfaces implement कर सकती है।

### Slide content

```text
CODE:
interface IPayable { decimal Pay(); }
class Employee(string name) { public string Name => name; }
class Trainer(string name) : Employee(name), IPayable
{
    public decimal Pay() => 50000m;
}
```

**Pro Tip:** Class एक, interfaces कई।

**Practice folder:** `practice/S13_Inheritance`

### Practice

Developer class बनाओ जिसका Pay() 60000 दे।

### Answer

class Developer(string name) : Employee(name), IPayable { public decimal Pay() => 60000m; }
