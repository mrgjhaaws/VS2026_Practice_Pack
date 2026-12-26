# Slide 23/32: WPF Desktop App

XAML design बताता है, C# events handle करता है। यह project सिर्फ़ Windows पर चलता है।

### Slide content

```text
Template: WPF Application
XAML:
<StackPanel Margin="20">
  <TextBox x:Name="NameBox"/>
  <Button Content="Greet" Click="Greet_Click"/>
</StackPanel>
C#:
private void Greet_Click(object sender, RoutedEventArgs e)
    => MessageBox.Show($"Hello {NameBox.Text}");
```

**Pro Tip:** Toolbox से drag करो, XAML पढ़ना भी सीखो।

**Practice folder:** `practice/S23_WpfGreet`

### Practice

Name खाली हो तो "नाम लिखो" दिखाओ।

### Answer

if (string.IsNullOrWhiteSpace(NameBox.Text)) MessageBox.Show("नाम लिखो"); else ...
