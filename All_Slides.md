# Visual Studio Community 2026: Slide Documentation

Coding Company | 32 slides

## Slide 1/32: 2010 सीखा था? अब 2026 है!

Series का overview: पुराने VS 2010 topics को Visual Studio Community 2026 पर सीखना।

### Slide content

```text
Box 1: Install करो
Box 2: C# सीखो
Box 3: Debug करो
Box 4: Web + API बनाओ
```

**Pro Tip:** Save करो, साथ में practice करो।

### Practice

अपना लक्ष्य लिखो: desktop, web या API?

### Answer

अपनी पसंद के हिसाब से; basics तीनों के लिए same हैं।

## Slide 2/32: VS 2010 से क्या बदला?

VS 2010 के कई तरीके बदल चुके हैं। पुराने project को migrate करने से पहले backup लो।

### Slide content

```text
2010 → 2026
Silverlight → Blazor
WCF → ASP.NET Core Web API / gRPC
ASP.NET MVC → ASP.NET Core MVC
LINQ to SQL / Entity Framework → EF Core 10
.NET Framework 4 → .NET 10 (LTS)
IntelliSense → IntelliSense + GitHub Copilot
```

**Pro Tip:** पुराना project सीधे मत बदलो, पहले backup लो।

### Practice

WCF, Silverlight और LINQ to SQL का आज का विकल्प लिखो।

### Answer

ASP.NET Core Web API या gRPC, Blazor, EF Core 10

## Slide 3/32: Community Edition किसके लिए free?

Community edition कुछ शर्तों के साथ free है। Final शर्तें license terms में देखो।

### Slide content

```text
✔ Individual developer: free और paid apps दोनों
✔ Classroom learning, academic research, open source: unlimited users
✔ Non-enterprise organization: अधिकतम 5 users
✘ Enterprise (250 से ज़्यादा PCs या $1M USD से ज़्यादा annual revenue): सिर्फ़ classroom, research, open source
```

**Pro Tip:** Office में use करने से पहले license terms पढ़ो।

### Practice

एक 300 PCs वाली company अपने internal product के लिए Community use कर सकती है?

### Answer

नहीं। वह enterprise है; उसे paid license चाहिए।

## Slide 4/32: PC तैयार है?

Install से पहले OS, RAM, CPU और disk check करो।

### Slide content

```text
OS: Windows 11 (या supported Windows Server)
RAM: minimum 4 GB, 16 GB recommended
CPU: x64 या ARM64, quad-core+ बेहतर
Disk: typical install में 20-50 GB free, SSD बेहतर
```

**Pro Tip:** Windows पर चलता है; macOS के लिए VS Code देखो।

### Practice

Settings > System > About में अपना OS और RAM देखो।

### Answer

Windows 11 (या supported Server), कम से कम 4 GB RAM।

## Slide 5/32: 5 steps में Install

Visual Studio Installer से workloads चुने जाते हैं।

### Slide content

```text
1. visualstudio.microsoft.com से Community download करो
2. Installer run करो
3. Workload: ".NET desktop development"
4. Workload: "ASP.NET and web development"
5. Install → Sign in → Theme चुनो
```

**Pro Tip:** बाद में Installer → Modify से workloads जोड़ सकते हो।

### Practice

Install के बाद Installer > Modify खोलकर दोनों workloads check करो।

### Answer

".NET desktop development" और "ASP.NET and web development"। EF practice के लिए "Data storage and processing" भी जोड़ सकते हो।

## Slide 6/32: IDE को पहचानो

IDE के 6 मुख्य हिस्से।

### Slide content

```text
1 Menu + Toolbar
2 Code Editor
3 Solution Explorer
4 Toolbox
5 Error List / Output
6 Copilot Chat
```

**Pro Tip:** Ctrl+Q दबाओ और कोई भी feature search करो।

**Practice folder:** `practice/S08_FirstProgram`

### Practice

Solution खोलो और Solution Explorer, Error List, Output window ढूँढो।

### Answer

View menu से हर window खुल सकती है।

## Slide 7/32: Windows अपने हिसाब से

Windows को dock, float, hide और reset कर सकते हो।

### Slide content

```text
Dock: किनारे पर चिपकाओ
Float: दूसरे monitor पर ले जाओ
Auto Hide: Pin icon से छुपाओ
Tabs: कई files साथ खोलो
Layout बिगड़ा? Window → Reset Window Layout
```

**Pro Tip:** Window → Save Window Layout से अपना layout save करो।

### Practice

Solution Explorer को float करो, फिर layout reset करो।

### Answer

Window > Reset Window Layout

## Slide 8/32: पहला Program

Top-level statements से Main method लिखने की ज़रूरत नहीं।

### Slide content

```text
File → New → Project → Console App (.NET 10)
CODE:
string name = "Gyan";
Console.WriteLine($"Hello, {name}!");
OUTPUT:
Hello, Gyan!
```

**Pro Tip:** Ctrl+F5 = बिना debugging के run।

**Practice folder:** `practice/S08_FirstProgram`

### Practice

अपना नाम और city print करो।

### Answer

दूसरी variable city बनाओ और string interpolation में जोड़ो।

## Slide 9/32: Editor के Superpowers

Snippets और shortcuts typing कम करते हैं।

### Slide content

```text
cw + Tab + Tab → Console.WriteLine()
Ctrl+. → Quick Actions / fix
Ctrl+T → Code search
Ctrl+K, Ctrl+D → Document format
Ctrl+K, Ctrl+K → Bookmark
```

**Pro Tip:** Red squiggle दिखे तो पहले Ctrl+. दबाओ।

**Practice folder:** `practice/S08_FirstProgram`

### Practice

cw + Tab + Tab चलाओ, फिर Ctrl+K, Ctrl+D से format करो।

### Answer

Console.WriteLine() अपने आप लिखा जाएगा।

## Slide 10/32: Types और Decisions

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

## Slide 11/32: Loops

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

## Slide 12/32: Class, Property, Method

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

## Slide 13/32: Inheritance और Interface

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

## Slide 14/32: Events और Delegates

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

## Slide 15/32: Arrays और Generics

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

## Slide 16/32: Solution vs Project

Solution के अंदर कई projects होते हैं।

### Slide content

```text
BillingApp.slnx
 ├ Billing.Web
 ├ Billing.Core (Class Library)
 └ Billing.Tests
नया solution format: .slnx
```

**Pro Tip:** Business logic को अलग Class Library में रखो।

**Practice folder:** `practice/Billing.Core`

### Practice

VS2026Practice.slnx खोलो और Test Explorer से tests चलाओ।

### Answer

2 tests pass होने चाहिए।

## Slide 17/32: Reference और NuGet

Project reference और NuGet package से code reuse होता है।

### Slide content

```text
Project Reference: Solution Explorer → Dependencies → Add Project Reference
NuGet: Dependencies → Manage NuGet Packages
Build: Ctrl+Shift+B
Rebuild: सब दोबारा compile
Clean: build output हटाओ
```

**Pro Tip:** Package install करने से पहले publisher check करो।

**Practice folder:** `practice/Billing.Tests`

### Practice

Billing.Tests के Dependencies में Billing.Core reference ढूँढो, फिर Ctrl+Shift+B दबाओ।

### Answer

Build succeed होना चाहिए।

## Slide 18/32: Breakpoint लगाओ

Breakpoint पर program रुकता है, फिर step करके देखो।

### Slide content

```text
F9 → Breakpoint
F5 → Debug start
F10 → Step Over
F11 → Step Into
Shift+F11 → Step Out
```

**Pro Tip:** Right-click breakpoint → Conditions: i == 5 पर ही रुको।

**Practice folder:** `practice/S18_DebugThisBug`

### Practice

Loop के अंदर F9 लगाओ, F5 चलाओ, F10 से step करो।

### Answer

i और total की values हर step पर बदलती दिखेंगी।

## Slide 19/32: अंदर क्या चल रहा है?

Locals, Watch और Call Stack से अंदर की हालत दिखती है।

### Slide content

```text
Locals: current variables
Watch: अपनी expression
Call Stack: यहाँ तक कैसे पहुँचे
Immediate: code चलाकर test करो
Hot Reload: चलते app में कई changes apply करो
```

**Pro Tip:** Variable पर mouse रखो, DataTip pin कर दो।

**Practice folder:** `practice/S18_DebugThisBug`

### Practice

Output 15 की जगह 10 क्यों है? ठीक करो।

### Answer

Loop condition i < numbers.Length होनी चाहिए।

## Slide 20/32: NullReferenceException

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

## Slide 21/32: Database बनाओ

LocalDB पर tables और foreign key बनाओ।

### Slide content

```text
View → SQL Server Object Explorer
(localdb)\MSSQLLocalDB → Add New Database
Tables: Customers, Orders
Foreign Key: Orders.CustomerId → Customers.Id
(LocalDB न दिखे तो Installer → Individual components)
```

**Pro Tip:** हर table में Primary Key रखो।

**Practice folder:** `practice/S21_Database`

### Practice

create_tables.sql चलाओ और result देखो।

### Answer

Asha 2300, Ravi 2600

## Slide 22/32: EF Core 10

EF Core C# classes को tables से जोड़ता है। Practice project SQLite use करता है ताकि बिना setup चले।

### Slide content

```text
NuGet: Microsoft.EntityFrameworkCore.SqlServer, Microsoft.EntityFrameworkCore.Tools
Package Manager Console:
Add-Migration Init
Update-Database
CODE:
var big = db.Orders.Where(o => o.Amount > 1000).ToList();
```

**Pro Tip:** Production में migration का SQL पहले review करो।

**Practice folder:** `practice/S22_EFCore`

### Practice

Filter को Amount > 2000 करो।

### Answer

Big orders: 1

## Slide 23/32: WPF Desktop App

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

## Slide 24/32: ASP.NET Core MVC

Controller request लेता है और View लौटाता है।

### Slide content

```text
Template: ASP.NET Core Web App (Model-View-Controller)
Request → Controller → Model → View → Response
CODE:
public class HelloController : Controller
{
    public IActionResult Index() => View();
}
View: Views/Hello/Index.cshtml
```

**Pro Tip:** Controller पतला रखो।

**Practice folder:** `practice/S24_MvcHello`

### Practice

F5 चलाकर address के आगे /Hello लगाओ।

### Answer

"Hello from MVC" दिखेगा।

## Slide 25/32: Blazor: Silverlight का आज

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

## Slide 26/32: Web API: WCF का आज

Web API JSON देता है।

### Slide content

```text
Template: ASP.NET Core Web API
CODE:
app.MapGet("/api/fruits",
    () => new[] { "Apple", "Mango" });
OUTPUT (JSON):
["Apple","Mango"]
Fast service-to-service: gRPC
पुराना WCF migrate करना है: CoreWCF
```

**Pro Tip:** .http file से API वहीं test करो।

**Practice folder:** `practice/S26_FruitApi`

### Practice

/api/fruits/count endpoint जोड़ो।

### Answer

app.MapGet("/api/fruits/count", () => 2);

## Slide 27/32: GitHub Copilot

Copilot suggestions और chat देता है; हर output verify करो।

### Slide content

```text
Code suggestions
Copilot Chat: code समझाओ, fix माँगो
Agent mode: कई files पर काम
Debugger और Profiler में AI मदद
Free plan में monthly limits
```

**Pro Tip:** AI का code पढ़ो, test करो, फिर commit करो।

**Practice folder:** `practice/S12_Classes`

### Practice

Copilot Chat से Total method समझाने को कहो।

### Answer

Price और qty का product। अपने answer से मिलाओ।

## Slide 28/32: अच्छा Prompt कैसे लिखें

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

## Slide 29/32: IDE को अपना बनाओ

Theme, fonts और shortcuts अपने हिसाब से।

### Slide content

```text
Tools → Options
Environment → theme, fonts
Keyboard → अपने shortcuts
Tools → Import and Export Settings
Sign in करके settings sync करो
```

**Pro Tip:** Export file safe रखो, नए PC पर Import करो।

### Practice

Theme बदलो और settings export करो।

### Answer

Tools > Import and Export Settings

## Slide 30/32: Extensions

Extensions और snippets से IDE बढ़ता है।

### Slide content

```text
Extensions → Manage Extensions
अपना snippet: Tools → Code Snippets Manager
अपना extension: "Visual Studio extension development" workload
2010 वाले Macros अब नहीं हैं
```

**Pro Tip:** Extension का publisher और rating देखो।

### Practice

Manage Extensions खोलकर एक extension का publisher और rating पढ़ो।

### Answer

Install करने से पहले दोनों check करो।

## Slide 31/32: XML और XAML

XML data/config के लिए, XAML UI के लिए।

### Slide content

```text
XML = data / config
<Student id="1">
  <Name>Asha</Name>
</Student>

XAML = UI
<Button Content="Save" Width="100"/>

.csproj file भी XML है
```

**Pro Tip:** XML case-sensitive है; हर tag close करो।

**Practice folder:** `practice/S31_XmlXaml`

### Practice

student.xml में City tag जोड़ो।

### Answer

<City>Patna</City> (Student के अंदर)

## Slide 32/32: आपका 7-Day Roadmap

7 दिन का plan।

### Slide content

```text
Day 1: Install + IDE
Day 2: C# basics
Day 3: OOP
Day 4: Debugging
Day 5: EF Core
Day 6: MVC / Blazor
Day 7: Web API + Copilot
```

**Pro Tip:** Comment "VS2026" करो। Follow Coding Company

### Practice

हर दिन का एक project बनाकर tick करो।

### Answer

Practice projects को reference की तरह use करो।
