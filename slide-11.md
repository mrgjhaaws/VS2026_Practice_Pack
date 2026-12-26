# Slide 11/32: Loops

foreach हर item पर एक बार चलता है।

### Slide content

```text
CODE:
string[] fruits = ["Apple", "Mango", "Banana"];
foreach (var fruit in fruits)
{
    Console.WriteLine(fruit);
}
Also: for, while, do-while
```

**Pro Tip:** Index चाहिए तो for, सिर्फ़ items चाहिए तो foreach।

**Practice folder:** `practice/S11_Loops`

### Practice

for loop से index के साथ print करो।

### Answer

for (int i = 0; i < fruits.Length; i++) Console.WriteLine($"{i + 1}. {fruits[i]}");
