## Commit messages

There are no strict rules here. Just use common sense.

Some recommendations, mostly to keep messages more or less consistent with existing ones:
- start with lowercase;
- use present tense ("fix bug", not "fixed bug");
- don't write extended message if first line explains it clearly enough already;
- for changes in Modding Tool or Localization Tool, use short prefixes (like "MT: bump to 1.3.0" or "LT: fix bug"). No prefix needed for changes in Overstrike and common changes (DAT1, GDeflateWrapper, or related changes that are in Overstrike and other tools at the same time).

## Commit contents

- use common sense when deciding what to commit;
- try to make commits atomic: relatively small and only containing related changes;
- if you change a lot of formatting, don't mix that with functionality changes (changing/fixing a couple of places related to functionality change is OK);
- test your changes before commit and try not to leave things broken.

## Code Style

In general, just try to be consistent with existing code.

There's an [.editorconfig](https://gist.github.com/Tkachov/096314fdb4e7c96b06a8e829be370290) generated from the auto-formatting settings I'm using, but it doesn't match the style described ideally.

**Tabs to indent.** I have them set to be 4 spaces long, but that's not required as long as those are tabs.

**[1TBS](https://en.wikipedia.org/wiki/Indentation_style#Variant:_1TBS_(OTBS)) braces.** Opening on the same line, closing on a separate, aligned with opening indent.

```
if (something) {
	doThis();
} else {
	doThat();
}
```

Braces could be left out if the body is `return;`, `continue;` or `break;`:
```
foreach (var element in collection) {
	if (!SomeCondition(element)) continue;
	// ...
}
```

Closing brace could be on the same line in Properties or if the body is empty:
```
uint Size { get; set; }
string SizeFormatted { get => SizeFormat.FormatSize(Size); }
```
```
virtual void Method() {} // default (base) implementation does nothing
```
```
try {
	// ...
} catch {} // there has to be no space between { and } in such cases
```
  
  
**One space after keywords.**  
**One space between `)` and `{`.**  
**No space after `(` and no space before `)`.**
```
while (true) {}
foreach (var item in collection) {}
```
  
  
**One space around operators.**  
**No space before `,` and `;` and one after.**  
**No space between function name and arguments.**
```
if (a && b) return;
for (int i = 0; i < 10; ++i) {}
f(1, 2, 3);
```
  
  
**Parentheses around ternary operator, with spaces around `?` and `:`.**
```
(condition ? a : b)
```
  
  
**No space before `:` and one space after in all other cases.**
```
class DerivedClass: ClassBase {
	public Derived(string a): base(a) {}
}
```

TODO: finish this up.
- cast (no space)
- vertical space to group related / separate unrelated
- use C# features, but not much of LINQ and very specific things like `?.`
- switch/case
- naming (constants, classes, methods, variables)
- order of definitions in class
- use of `#region`
- use of `var` and `new()`
- fix if you see inconsistency
