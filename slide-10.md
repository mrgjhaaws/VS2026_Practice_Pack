# Slide 10/32: Types और Decisions

switch expression से साफ़ decision logic।

### Slide content

```text
CODE:
int marks = 72;
string result = marks switch
{
    >= 60 => "First",
    >= 40 => "Pass",
    _ => "Fail"
};
Console.WriteLine(result);
OUTPUT: First
```

**Pro Tip:** Money के लिए decimal use करो, double नहीं।

**Practice folder:** `practice/S10_Decisions`

### Practice

marks = 45 और 30 पर output बताओ।

### Answer

45 → Pass, 30 → Fail
