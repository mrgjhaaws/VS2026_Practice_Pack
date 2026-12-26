# Slide 28/32: अच्छा Prompt कैसे लिखें

Context + Goal + Rule वाला prompt बेहतर होता है।

### Slide content

```text
कमज़ोर: "fix this"
बेहतर: "GetTotal method empty list पर crash करता है। Fix करो, method signature मत बदलो, एक unit test जोड़ो।"
```

**Pro Tip:** Password या customer data prompt में मत डालो।

**Practice folder:** `practice/Billing.Core`

### Practice

"Total को negative amount पर error देना चाहिए" के लिए prompt लिखो।

### Answer

उदाहरण: "Invoice.Total negative amount पर ArgumentException दे। Signature मत बदलो, unit test जोड़ो।"
