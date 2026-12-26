# Slide 15/32: Arrays और Generics

Array की size fixed है, List बढ़ सकती है।

### Slide content

```text
CODE:
int[] scores = [90, 75, 60];
List<string> students = ["Asha", "Ravi"];
students.Add("Neha");
var top = scores.Where(x => x >= 70).ToList();
top में: 90, 75
```

**Pro Tip:** Size बदलता है तो List<T>।

**Practice folder:** `practice/S15_Generics`

### Practice

80 से ऊपर वाले scores निकालो।

### Answer

scores.Where(x => x > 80) → 90
