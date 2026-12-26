# Slide 20/32: NullReferenceException

null object का member access करने पर exception आता है।

### Slide content

```text
गलत:
string? city = null;
Console.WriteLine(city.Length);

सही:
Console.WriteLine(city?.Length ?? 0);
OUTPUT: 0
```

**Pro Tip:** Nullable warnings को ignore मत करो।

**Practice folder:** `practice/S20_NullSafety`

### Practice

Comment वाली line चालू करके चलाओ, फिर ठीक करो।

### Answer

city?.Length ?? 0
