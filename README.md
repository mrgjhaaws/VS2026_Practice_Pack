# VS Community 2026 Practice Pack

1. Visual Studio 2026 में `practice/VS2026Practice.slnx` खोलो।
2. Project पर right-click > Set as Startup Project, फिर Ctrl+F5.
3. Tests: Test > Run All Tests.
4. Slide notes: `docs/All_Slides.md` या `docs/slides/`.

Notes:
- पहली बार build पर NuGet packages download होते हैं (internet चाहिए)।
- S22_EFCore SQLite use करता है, और हर run पर shop.db नया बनाता है।
- S23_WpfGreet सिर्फ़ Windows पर चलता है।
- S18_DebugThisBug में bug जान-बूझकर रखा है।
- Package versions बनाने के समय के हैं; update उपलब्ध हो तो NuGet से कर लो।

## जाँच की स्थिति
- Build और run करके जाँचे: S08 से S15, S18, S20, S24, S26.
- सिर्फ़ build: Billing.Core.
- Build नहीं हुए (बनाते समय NuGet या Windows उपलब्ध नहीं था): Billing.Tests, S22_EFCore, S23_WpfGreet, S25_BlazorCounter.
- SQL script (S21_Database) SQL Server पर नहीं चलाई गई।
