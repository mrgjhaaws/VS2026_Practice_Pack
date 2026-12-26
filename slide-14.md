# Slide 14/32: Events और Delegates

Event से object बाकी code को खबर देता है।

### Slide content

```text
CODE:
var order = new Order();
order.Placed += (s, e) => Console.WriteLine("SMS sent");
order.Place();

class Order
{
    public event EventHandler? Placed;
    public void Place() => Placed?.Invoke(this, EventArgs.Empty);
}
```

**Pro Tip:** ?.Invoke से null event पर crash नहीं होता।

**Practice folder:** `practice/S14_Events`

### Practice

दूसरा subscriber जोड़ो जो "Email sent" print करे।

### Answer

order.Placed += (s, e) => Console.WriteLine("Email sent"); (Place() call से पहले)
