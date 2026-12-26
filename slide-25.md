# Slide 25/32: Blazor: Silverlight का आज

Blazor में C# से interactive browser UI बनता है।

### Slide content

```text
Silverlight का support 2021 में खत्म हो गया
Template: Blazor Web App
CODE:
<button @onclick="Add">Count: @count</button>
@code {
    int count = 0;
    void Add() => count++;
}
(Interactive render mode ज़रूरी)
```

**Pro Tip:** Template बनाते समय Interactivity mode चुनो।

**Practice folder:** `practice/S25_BlazorCounter`

### Practice

/practice खोलो और एक Reset button जोड़ो।

### Answer

<button @onclick="() => count = 0">Reset</button>
