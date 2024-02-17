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
If you see something not following the style and you don't think it was done intentionally (it looks wrong), feel free to fix.

There's an [.editorconfig](https://gist.github.com/Tkachov/096314fdb4e7c96b06a8e829be370290) generated from the auto-formatting settings I'm using, but it doesn't match the style described ideally.

### Spacing

**Tabs to indent.** I have them set to be 4 spaces long, but that's not required as long as those are tabs.

**[1TBS](https://en.wikipedia.org/wiki/Indentation_style#Variant:_1TBS_(OTBS)) braces.** Opening on the same line, closing on a separate, aligned with opening indent.

```
if (something) {
	DoThis();
} else {
	DoThat();
}
```
&nbsp;  
Braces could be left out if the body is `return;`, `continue;` or `break;`:
```
foreach (var element in collection) {
	if (!SomeCondition(element)) continue;
	// ...
}
```
&nbsp;  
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
&nbsp;  
**One space after keywords.**  
**One space between `)` and `{`.**  
**No space after `(` and no space before `)`.**
```
while (true) {}
foreach (var item in collection) {}
```
&nbsp;  
**One space around operators.**  
**No space before `,` and `;` and one after.**  
**No space between function name and arguments.**
```
if (a && b) return;
for (int i = 0; i < 10; ++i) {}
f(1, 2, 3);
```
&nbsp;  
**Parentheses around ternary operator, with spaces around `?` and `:`.**
```
(condition ? a : b)
```
&nbsp;  
**No space before `:` and one space after in all other cases.**
```
class DerivedClass: ClassBase {
	public DerivedClass(string a): base(a) {}
}
```
&nbsp;  
**No space after cast.**
```
var icon = (IconItem)item;
```
&nbsp;  
**Use vertical space to group related pieces of code and separate unrelated.**  
In this example, there are three clear blocks: where variables are declared, where some optional logic happens, and where goes the final action:
```
var basename = Path.GetFileName(filename);
var cwd = Directory.GetCurrentDirectory();
var path = Path.Combine(cwd, "Mods Library", basename);

if (renameInsteadOverwriting) {
	// some logic changing `path` here
}

File.Copy(filename, path, true);
```
&nbsp;  
**Indent `case` in `switch` once, and code within it again.**  
**Don't use a `break` if code ends in `return`.**  
**Put code on the same line with `case` if it's short in all the cases.**
```
switch (mod.Type) {
	case ModType.SMPC:
	case ModType.MMPC:
		return new SMPCModInstaller();

	default:
		return null;
}
```
```
switch (id) {
	case GameMSMR.ID: return GameMSMR.Instance;
	case GameMM.ID: return GameMM.Instance;
	case GameRCRA.ID: return GameRCRA.Instance;
	default: return null;
}
```

### Naming

**Use PascalCase for classes', methods' and namespaces' names.**
```
namespace Overstrike.Data {
	public class Profile {
		public bool Save() {
```
&nbsp;  
**Use camelCase for local variables' names.**
```
void TryDetectGame(string name, string path) {
	if (AlreadyAdded(path)) return;

	var game = GameBase.DetectGameInstallation(path);
	if (game != null) {
		AddToProfilesList(new Profile(name, game, path));
	}
}
```
&nbsp;  
**Use camelCase with underscore in the beginning for private/protected class' fields' names.**
```
protected string _gamePath;
```
&nbsp;  
**Use PascalCase for public fields' and properties' names.**
```
public class SuitSlot {
	public string SuitId { get; set; }
	public bool MarkedToDelete;
	public float DisplayOpacity => (MarkedToDelete ? 0.3f : 1.0f);
}
```
&nbsp;  
**Use UPPERCASE for constants, readonly fields and enum values.**
```
const ulong LOCALIZATION_AID = 0xBE55D94F171BF8DE;
```
```
private static readonly Dictionary<string, string> USERFRIENDLY_LANGUAGE_NAMES = new() {
	// ...
};
```
```
public enum ArchiveAddingImpl {
	DEFAULT,
	SMPCTOOL,
	SUITTOOL
}
```

### Structure

### Language features

TODO: the rest
- order of definitions in class
- use of `#region`

- use of `var` and `new()`
- use C# features, but not much of LINQ and very specific things like `?.`
