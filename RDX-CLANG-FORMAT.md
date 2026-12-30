# rdx clang-format

This fork of [llvm/llvm-project](https://github.com/llvm/llvm-project) carries a modified
clang-format for the rdx code base. It adds ten style options that the rdx coding rules need and
that upstream clang-format does not have, plus one backported upstream change, which the fork
extends with a `WithoutName` sub-option and lambda return types.

Everything else is unchanged LLVM 21.1.8. With the new options left at their defaults, the
modified clang-format produces exactly the same output as upstream clang-format 21.1.8.

## Branches

| Branch | Content |
|---|---|
| `backport-pr-169160` | **The working branch.** Tag `llvmorg-21.1.8` plus the commits listed below. Build clang-format from this branch. |
| `pr-169160` | The three original commits of upstream PR [#169160](https://github.com/llvm/llvm-project/pull/169160) on LLVM `main`; the source of the backport. |

Commits on `backport-pr-169160` on top of `llvmorg-21.1.8`:

| Commit | Change |
|---|---|
| `8533d4b5` | Backport: `[clang-format][NFC] Upgrade PointerAlignment option to a struct` (Daan De Meyer) |
| `dd0aee0a` | Backport: `[clang-format] Allow custom pointer/ref alignment in return types` (Daan De Meyer) |
| `a0331763` | `[clang-format] Add BreakAfterAssignment style option` |
| `83b37e58` | `[clang-format] Guard forced assignment breaks` |
| `35b84c76` | `[clang-format][NFC] Fix Defaulf typo in FormatTest` (the backported test did not compile) |
| `c88ad7eb` | `[clang-format] Add LambdaHeaderOnStatementLine style option` |
| `fc5ad20d` | `Add rdx clang-format documentation` (this file) |
| `ccf6c2ff` | `[clang-format] Measure only the header of a stored lambda in BreakAfterAssignment` |
| `28e3a734` | `[clang-format] Find stored lambda headers ending in noexcept and a trailing return type` |
| `0923ff11` | `[clang-format] Align a stored lambda's body with its header's line` |
| `845e286c` | `[clang-format] Allow a trailing comment after the header in LambdaHeaderOnStatementLine` |
| `aa87b167` | `[clang-format] Treat lambda trailing return types as return types in ReturnType alignment` |
| `1b1329d9` | `[clang-format] Add WithoutName to PointerAlignment and ReferenceAlignment` |
| `c4d31089` | `[clang-format] Treat type aliases and arrays of pointers as WithoutName, but not ref-qualifiers` |
| `5a9c8798` | `[clang-format] Add KeepBinaryOperatorLineBreaks style option` |
| `7297c068` | `[clang-format] Add KeepSpaceBeforeFunctionDeclarationParens style option` |
| `9d4a8d9d` | `[clang-format] Add BreakAfterFunctionDeclarationOpenParen style option` |
| `6c97015e` | `[clang-format] Add BreakBeforeSingleArgumentCall style option` |
| `3774d958` | `[clang-format] Add AccessSpecifierMacros style option` |
| `1a63801f` | `[clang-format] Add KeepListLineBreaks style option` |

## New options

### BreakAfterAssignment

```yaml
BreakAfterAssignment: Never        # default: unchanged behaviour
BreakAfterAssignment: IfOverLimit
```

With `IfOverLimit`, a line break is forced right after an assignment operator when the right-hand
side does not fit in the column limit, so the statement wraps as a "ladder":

```cpp
// Never
const ResultTable result_table = TableBuilder::buildFromParameters(
	InputFormat::Full, source_parameters.first_readable_location, source_parameters.second_readable_location);

// IfOverLimit
const ResultTable result_table =
	TableBuilder::buildFromParameters(
		InputFormat::Full, source_parameters.first_readable_location, source_parameters.second_readable_location);
```

Why a new option: upstream clang-format cannot express this rule.
`BreakBeforeBinaryOperators` only decides on which side of the `=` a break goes,
and `PenaltyBreakAssignment` only makes a break after `=` cheaper or more expensive. clang-format
optimizes the layout of the whole statement and often prefers breaking inside the right-hand-side
call instead of after the `=`. `IfOverLimit` therefore makes the break mandatory instead of tuning
penalties.

The break is forced only when all of the following hold:

- it is the first assignment of a top-level statement (not inside parentheses, a ternary branch, a
  default argument, or later in a chain like `a = b = c`);
- the statement does not declare several variables (`int a = 1, b = 2;`);
- it is not `= 0`, `= default` or `= delete` after a function declaration;
- the right-hand side does not start with `{`;
- a line break is allowed at that point;
- the right-hand side, measured from after the `=` to the end of the expression, does not fit.
  Trailing comments, lambda bodies and the final `;` are not counted.

For a lambda stored in a variable, only the lambda's header is measured: its captures, parameters,
specifiers and trailing return type, without the body. If the header doesn't fit after the `=`, it
moves to the next line ("staircase"). If it doesn't fit there either, it breaks after `](`, with
the parameters one level deeper; a break inside the captures is allowed only if the capture list
itself doesn't fit on the line. With `BraceWrapping.BeforeLambdaBody`, the body's `{`, the body and
the closing `};` are then aligned with the line the header starts on, as hand-written rdx code does
(not with `LambdaBodyIndentation: OuterScope`, which keeps them at the statement's indentation).

```cpp
// before
auto updateSelectedRow = [this, &selection_model,
						  &visible_row_indexes](const QModelIndex &index, const SelectionMode mode) -> bool
{
	return apply(index, mode);
};
auto writeRowToReport = [this, &report_stream, &column_widths, first_visible_column_index](
							const ReportRow &row, const QStringView row_prefix, const QStringView row_suffix)
{
	write(row);
};

// IfOverLimit
auto updateSelectedRow =
	[this, &selection_model, &visible_row_indexes](const QModelIndex &index, const SelectionMode mode) -> bool
	{
		return apply(index, mode);
	};
auto writeRowToReport =
	[this, &report_stream, &column_widths, first_visible_column_index](
		const ReportRow &row, const QStringView row_prefix, const QStringView row_suffix)
	{
		write(row);
	};
```

### LambdaHeaderOnStatementLine

```yaml
LambdaHeaderOnStatementLine: Never               # default: unchanged behaviour
LambdaHeaderOnStatementLine: IfFitsOnAssignment
LambdaHeaderOnStatementLine: IfFitsAlways
```

This implements the rdx style-guide exception for lambdas: if a statement ends with a call whose
last argument is a lambda with a multi-line body, and everything from the start of the statement
through the lambda header fits on one line, that line stays unbroken and the lambda body is placed
at the indentation of the statement:

```cpp
// Never
const auto item_iter = std::ranges::find_if(
	child_items,
	[&expected_title, this](const ItemPath &item_path)
	{
		return (getItemTitle(item_path) == expected_title);
	});

// IfFitsAlways / IfFitsOnAssignment
const auto item_iter = std::ranges::find_if(child_items, [&expected_title, this](const ItemPath &item_path)
{
	return (getItemTitle(item_path) == expected_title);
});
```

- `IfFitsOnAssignment` applies only to statements with a top-level assignment operator, such as
  `x = f(...);` or `auto x = f(...);` (the assignments `BreakAfterAssignment` recognizes). Direct
  initialization `T x(f(...));` is not included.
- `IfFitsAlways` applies to all statements: assignments, plain calls such as
  `QObject::connect(...)`, macro calls, and `return`.

A line keeps the regular formatting if any of these is true:

- the whole statement fits on one line;
- the lambda is not the last argument (e.g. `std::visit([...] {...}, values)`), or its body is
  empty;
- the statement is a declaration: a function parameter list (e.g. a default argument), `using`,
  `typedef`, `static_assert` or `template`; or it starts with `if`, `for`, `while` or `switch`;
- the line is in a macro definition;
- the header contains a comment (other than a `//` comment that ends the header's line, see below),
  another block, a multi-line token (e.g. a raw string) or a forced line break;
- the header does not fit in the column limit.

A `//` comment that ends the header's line stays on that line and counts toward the column limit.
Nothing can follow it there, so such a lambda is never kept on one line, and the statement gets the
layout even if it would fit on one line without the comment:

```cpp
Util::callWithExceptionSuppression([this]() // no one catches exceptions from here
{
	updateView();
});
```

Short lambdas: if `AllowShortLambdasOnASingleLine` would merge the lambda into one line and it fits
on a continuation line, it stays on one line. Line breaks inside it are penalized, so it is neither
folded into `{ ...; }` on the next line nor split inside its capture list.

The option requires `BraceWrapping.BeforeLambdaBody: true`.

### BreakBeforeMultilineLambdaArgument

```yaml
BreakBeforeMultilineLambdaArgument: false  # default
BreakBeforeMultilineLambdaArgument: true
```

With `AllowShortLambdasOnASingleLine: Inline`, a nonzero column limit and
`BraceWrapping.BeforeLambdaBody` (including Allman), a short C++ lambda can share
a line with earlier arguments if the entire lambda fits. Otherwise the formatter
tries the lambda on its own argument line. If it still does not fit, the braces
and statement each get a separate line. The fit check includes indentation and
the closing punctuation that has to stay on the line. It also accounts for
mandatory breaks inside the header, such as a line comment between parameters.
The same rule applies to the first or only argument and to arguments preceded
by comments.

```cpp
// false
return std::ranges::any_of(
    std::views::values(m_refractors_in_ensembles), [refractor_index](const EnsembleRefractors &ensemble_refractors)
    { return ensemble_refractors[refractor_index].has_value(); });

// true
return std::ranges::any_of(
    std::views::values(m_refractors_in_ensembles),
    [refractor_index](const EnsembleRefractors &ensemble_refractors)
    {
        return ensemble_refractors[refractor_index].has_value();
    });
```

When parentheses enclose the entire lambda argument, as in a macro that
needs to protect a capture-list comma, the opening parenthesis stays with
the capture list. A wrapped argument starts with `([this, i]`, and the Allman
braces align with the opening parenthesis. This alignment also applies to
lambdas with an explicit return type or multiple statements. A comment between
`(` and `[` can still force a line break.

This works with or without `KeepListLineBreaks.Arguments`. The existing
`LambdaHeaderOnStatementLine` exception still takes precedence when it keeps
a complete header on the statement line. Stored lambdas, empty bodies,
unparenthesized multi-statement lambdas and preprocessor directives retain
their existing rules.
This option leaves other short lambda modes (including `All`), initializer
lists, default parameters and comma expressions alone.

### KeepBinaryOperatorLineBreaks

```yaml
KeepBinaryOperatorLineBreaks: false   # default: unchanged behaviour
KeepBinaryOperatorLineBreaks: true
```

Upstream clang-format chooses all line breaks of a long expression itself and ignores where the
author put them, so an expression written one logical part per line is re-packed to fill each
line. With `true`, a line break that the input has next to a binary operator is kept:

```cpp
// input, and the result with true
log_text =
	u'\t' % Dialog::tr("Derivative") % line_separator %
	u'\t' % Dialog::tr("Windows size") % u": " % QString(m_window_size_templ) % line_separator %
	u'\t' % Dialog::tr("Threshold ratio") % u": " % QString(m_thresh_ratio_templ);

// false
log_text =
	u'\t' % Dialog::tr("Derivative") % line_separator % u'\t' % Dialog::tr("Windows size") % u": " %
	QString(m_window_size_templ) % line_separator % u'\t' % Dialog::tr("Threshold ratio") % u": " %
	QString(m_thresh_ratio_templ);
```

- Binary operators are those such as `%`, `+`, `&&`, `==`, `|` or `<<`. Line breaks at
  assignments, commas and `?:` are not kept; those are formatted as before.
- The break is kept on the side of the operator that `BreakBeforeBinaryOperators` selects: an
  input break before the operator moves after it with `None`, and vice versa.
- It applies only when the line, from its start through the end of the expression that contains
  the operator (up to its closing bracket, or the whole statement), doesn't fit in the column
  limit. Comments after the expression don't count. An expression that fits on one line is
  formatted as usual. An expression with a forced line break inside (e.g. after a `//` comment)
  never fits, so its breaks are kept.
- A break the line has anyway on the other side of the operator (at an empty line or a comment of
  the input) is not repeated on its side, so no operator is left alone on a line.
- Code formatted with the option off is unchanged by formatting it again with the option on: the
  formatter keeps its own breaks. So code formatted by the agent scripts (option off) still passes
  a check with the option on.
- Not breaking at such a place is penalized (1000), not forbidden: a hard rule let the optimizer
  escape into layouts where the break wasn't allowed at all, with odd results and output that
  changed on a second pass. Further breaks are still added where a line would exceed the limit,
  and the indentation is normalized.
- Old wraps are kept too: a line someone wrapped early stays wrapped there as long as it doesn't
  exceed the limit.

### KeepSpaceBeforeFunctionDeclarationParens

```yaml
KeepSpaceBeforeFunctionDeclarationParens: false   # default: SpaceBeforeParens decides
KeepSpaceBeforeFunctionDeclarationParens: true
```

The rdx code base writes function declarations both as `void update ();` and as `void update();`,
usually one way per file. Upstream clang-format can only add or remove that space everywhere
(`SpaceBeforeParens`), so reformatting a file written the other way changes almost every
declaration line. With `true`, the space before the parameter list of a function declaration or
definition is kept as in the input:

```cpp
// input, and the result with true          // false
Dialog (QWidget *p_parent);                 Dialog(QWidget *p_parent);
void Dialog::update ();                     void Dialog::update();
bool operator== (const Item &item) const;   bool operator==(const Item &item) const;
void Dialog::refresh();                     void Dialog::refresh();
```

- It covers declarations and definitions, including constructors, destructors, templates,
  explicit specializations (`template <> void f<int> (int value);`) and overloaded operators, and
  overrides `SpaceBeforeParens` for them.
- Calls (`refresh ()`, `f<int> (1)`) and lambdas (`[] (int x)`) are not affected:
  `SpaceBeforeParens` decides.
- clang-format can't tell `void onEvent (Event);` from the variable `Event x (e);` by the
  parameter list alone, when the parameters are only unnamed types. Such a declaration still keeps
  its spacing when a variable is ruled out: a `void` return type, `virtual`, or `const`,
  `noexcept`, `override`, `final`, `->` or `= 0` / `= default` / `= delete` after the parameters.
  Attributes before the declaration (`[[nodiscard]]`, `__declspec(dllexport)`,
  `__attribute__((...))`, `alignas(...)`) are skipped, and `virtual` counts anywhere among the
  declaration specifiers (`inline virtual`, `void virtual`). Otherwise, e.g. `Event make (Event);`,
  `SpaceBeforeParens` decides.
- Code formatted with `false` is unchanged by formatting it again with `true`.

### BreakAfterFunctionDeclarationOpenParen

```yaml
BreakAfterFunctionDeclarationOpenParen: Never        # default: unchanged behaviour
BreakAfterFunctionDeclarationOpenParen: IfOverLimit
```

Upstream clang-format breaks a function declaration that doesn't fit wherever that is cheapest:
often before a trailing return type, before `const` or a macro after the parameters, or inside the
parameter list. The rdx rule is to break right after the opening parenthesis. With `IfOverLimit`, a
function declaration or definition with parameters that doesn't fit on its line always breaks
there:

```cpp
// Never
	static auto splitVelocityDefinitionStringTokenIntoHorizonsAndVelocityParts(const QString &token)
		-> std::pair<QStringList, QString>;
	inline static bool fromGradientStops (const QGradientStops &gradient_stops, PaletteIO::ColorMap &result_palette)
		Q_DECL_NOTHROW;

// IfOverLimit
	static auto splitVelocityDefinitionStringTokenIntoHorizonsAndVelocityParts(
		const QString &token) -> std::pair<QStringList, QString>;
	inline static bool fromGradientStops (
		const QGradientStops &gradient_stops, PaletteIO::ColorMap &result_palette) Q_DECL_NOTHROW;
```

- The line is measured through the end of the declaration: the `;`, the constructor initializer
  colon (included when it stays on the line, `BreakConstructorInitializers: AfterColon`), or the
  last token before the function body or a requires clause. Comments after the parameter list and
  trailing comments don't count. A line break the declaration must have anyway, e.g. after a `//`
  comment inside the parameter list or in a lambda body in a default argument, counts as not
  fitting; a lambda body on one line counts with its width.
- Everything after the break is laid out as usual. A trailing return type therefore stays with the
  closing parenthesis when the rest fits; otherwise the parameters wrap further or the line breaks
  before `->`.
- It covers constructors, destructors and overloaded operators. Not affected: empty parameter lists
  (`()`, `(void)`), preprocessor lines (`#pragma omp simd aligned(...)`), a macro around the
  function name (`void API(name)(int x);`) and declarations of several variables with direct
  initialization (`T a(x), b(y);`).
- The break is forced even when it doesn't help: if the return type alone doesn't fit, the line
  still breaks after `(`.
- The formatter can still avoid the break by breaking earlier, before the function name, when that
  is cheaper and the rest then fits. On rdx code this happens only in the third-party OpenCL
  headers, after calling-convention macros.

### BreakBeforeSingleArgumentCall

```yaml
BreakBeforeSingleArgumentCall: Never        # default: unchanged behaviour
BreakBeforeSingleArgumentCall: IfOverLimit
```

When a call's only argument is another call, upstream clang-format keeps the inner call on the
outer call's line and breaks inside the inner call's arguments. rdx code puts the inner call on a
line of its own. With `IfOverLimit`, a call whose only argument is another call breaks right
after the outer `(` when it doesn't fit on its line; the inner call is then laid out as usual:

```cpp
// Never
		static_cast<void>(QMessageBox::information(
			this, this->windowTitle(), tr("The image was successfully saved to\n") + image_native_path));

// IfOverLimit
		static_cast<void>(
			QMessageBox::information(
				this, this->windowTitle(), tr("The image was successfully saved to\n") + image_native_path));
```

- The inner call may be qualified or a member call, have template arguments, or be a chain:
  `obj.method(...)`, `ns::make<T>(...)`, `tr("...").arg(x)`. An argument that is any other
  expression (`a + g(x)`, `!g(x)`, `new T(x)`), several arguments, function declarations and
  preprocessor lines are not affected.
- The line is measured through the outer call's closing parenthesis and what can't be broken
  after it (e.g. `;`). A line break the arguments must have anyway, e.g. after a `//` comment,
  counts as not fitting. An inner call with a lambda body spanning several lines is not affected.
- The rule applies at each level, so nested single-argument calls that don't fit form a staircase:
  `throw std::runtime_error(` / `qPrintable(` / `QObject::tr(...)...`.
- When the inner call has to wrap as well, what follows a break in it (its arguments, those of an
  earlier call in a chain, the next call of the chain) can move one continuation indent further
  right. The break is not forced when that would push a part that can't be broken (e.g. a long
  string literal) over the column limit. The check assumes a shift of one continuation indent; a
  call nested deeper inside the inner call can move further and end up over the limit (see "Known
  limitations").

### BreakAroundMemberAccess

```yaml
BreakAroundMemberAccess: Before  # default
BreakAroundMemberAccess: After
```

In C, C++, and Objective-C, `After` keeps `.` and `->` at the end of the line
when clang-format wraps at a member access. The following member starts the
continuation line. An expression that fits on a single line stays together.
Required breaks before an operator, such as after a line comment or at a
preserved blank line, take precedence.

```cpp
// Before
tr("A message with a placeholder: %1")
    .arg(replacement_value);

// After
tr("A message with a placeholder: %1").
    arg(replacement_value);
```

`PenaltyBreakBeforeMemberAccess` still influences the choice between wrapping
at a member access and breaking elsewhere.

### KeepListLineBreaks

```yaml
KeepListLineBreaks:          # default: all false, unchanged behaviour
  Parameters: true           # parameter lists of function declarations, definitions and lambdas
  Arguments: true            # argument lists of calls, also macros and constructor calls
  BracedLists: true          # braced (initializer) lists
```

rdx authors often write long lists one element per line, or in rows that mean something (a table
of values, a pair of `connect()` arguments per line). Upstream clang-format bin-packs such lists
and lays braced lists out in columns, so the author's structure is lost. With these options, the
input's line breaks after the opening `(` or `{` and after the commas of a list are kept when the
list doesn't fit on one line:

```cpp
// false: bin-packed, braced list in columns
const char *const BackgroundImageParameters::m_pp_members_titles[] = {
	QT_TR_NOOP("File"),	   QT_TR_NOOP("Transparency"), QT_TR_NOOP("Left"),
	QT_TR_NOOP("Right"),	  QT_TR_NOOP("Top"),	   QT_TR_NOOP("Bottom"),
	/*QT_TR_NOOP*/ ("Visible")};

// true: as the author wrote it
const char *const BackgroundImageParameters::m_pp_members_titles[] = {
	QT_TR_NOOP("File"),
	QT_TR_NOOP("Transparency"),
	QT_TR_NOOP("Left"),
	QT_TR_NOOP("Right"),
	QT_TR_NOOP("Top"),
	QT_TR_NOOP("Bottom"),
	/*QT_TR_NOOP*/ ("Visible")};
```

- Like `KeepBinaryOperatorLineBreaks`, not breaking where the input broke costs a penalty of 1000,
  not a forced break. A list that fits on one line is joined; breaks are still added where a line
  would exceed the column limit; the other rules (`AlignAfterOpenBracket`, indentation) apply, so a
  wrapped list breaks after `(` and uses the continuation indent instead of aligning under `(`.
- Breaks before the closing bracket and inside template arguments are not kept.
- `BracedLists` also turns off the column layout of braced lists, and a trailing comma no longer
  puts each element on its own line: the author's line breaks decide (e.g. the rows of a table).
- Code formatted with `Parameters` and `Arguments` off is unchanged by formatting it again with them
  on. This doesn't hold for `BracedLists`, which replaces the column layout; the rdx agent script
  therefore switches off only `Parameters` and `Arguments`.

### AccessSpecifierMacros

```yaml
AccessSpecifierMacros: []                     # default: unchanged behaviour
AccessSpecifierMacros: [VISIBLE_FROM_TESTS]
```

rdx code makes some private members visible to unit tests with a macro after the access specifier
keyword: `VISIBLE_FROM_TESTS` is `: public` in test builds and empty otherwise. Upstream
clang-format takes the macro for the start of the next declaration and breaks the access specifier
apart. A macro listed in `AccessSpecifierMacros` is treated like Qt's `slots`:

```cpp
// []
private
	VISIBLE_FROM_TESTS : inline static float computeSimpsonIntegralApproximation(
							 const float left_value, const float central_value, const float right_value);

// [VISIBLE_FROM_TESTS]
private VISIBLE_FROM_TESTS:
	inline static float computeSimpsonIntegralApproximation(
		const float left_value, const float central_value, const float right_value);
```

- The line is formatted as an access specifier: a line of its own, `AccessModifierOffset`, no space
  before the colon, and `EmptyLineBeforeAccessModifier` / `EmptyLineAfterAccessModifier` apply.
- The `#define` lines of the macro are not affected.

### Pointer and reference alignment: return types (backport of PR #169160) and `WithoutName`

`PointerAlignment` and `ReferenceAlignment` accept a struct with a `ReturnType` sub-option that
overrides the alignment in function return types. The two overrides are independent of each
other. rdx uses the struct form for both: pointers and references right-aligned, except in
function return types, where they are left-aligned.

```yaml
PointerAlignment:
  Default: Right
  ReturnType: Left    # Default | Left | Right | Middle
ReferenceAlignment:
  Default: Pointer
  ReturnType: Left
```

```cpp
int* function(int *argument);
int *variable;
auto trailing(int *argument) -> int*;
int& referenceFunction(int &argument);
const std::vector<int>&& takeValues();
```

- The override applies to leading and trailing return types, member functions, templates,
  qualifiers, multiple indirection, `&` and `&&`. Variables and parameters keep the `Default`
  alignment.
- rdx addition: the trailing return types of lambdas count as return types too
  (`[](int *a) -> int* { ... }`); upstream PR #169160 covers only functions.
- `ReturnType: Default` keeps the LLVM 21 behaviour.
- The old one-word form, e.g. `PointerAlignment: Right`, is still accepted, including the old
  boolean aliases.

#### rdx addition: `WithoutName`

A third sub-option, with the same values as `ReturnType`, sets the alignment of a pointer or
reference that no name follows: in casts, template arguments, function types, `sizeof`, type
aliases, arrays of pointers (`new T*[n]`, `void f(int*[])`), unnamed parameters (also with a default
value or a commented-out name) and `catch` clauses. It applies when the next token after the
`*`/`&` (skipping further `*`/`&`, `const`/`volatile` and `...`) is `>`, `)`, `,`, `=`, `;` or
`[`, except for a structured binding (`auto &[a, b]`), an attribute (`int *[[maybe_unused]] p`)
and a member function's ref-qualifier (`void f() const &;`). `ReturnType` takes precedence.

```yaml
PointerAlignment:
  Default: Right
  ReturnType: Left
  WithoutName: Left
ReferenceAlignment:
  Default: Pointer
  ReturnType: Left
  WithoutName: Left
```

```cpp
auto *p_derived = dynamic_cast<Derived*>(p_base);
std::map<Key*, std::vector<Value*>> values;
std::function<void(const QString&)> callback;
char *p_text = (char*)p_data;
void addItem(Item*, const QString &title, int* = nullptr);
catch (const std::bad_alloc&)
```

Named declarations, structured bindings (`const auto &[a, b]`), ref-qualifiers
(`Foo &operator=(const Foo&) & = delete;`) and expressions (`a * b`, `&value`) are not affected.
`WithoutName: Default` keeps the `Default` alignment.

## Building (Windows, Visual Studio 2022)

```bat
cmake -S llvm -B build-codex -G "Visual Studio 17 2022" -A x64 -DLLVM_ENABLE_PROJECTS=clang -DLLVM_TARGETS_TO_BUILD=X86
cmake --build build-codex --config Release --target clang-format FormatTests
```

- clang-format: `build-codex\Release\bin\clang-format.exe`
- unit tests: `build-codex\tools\clang\unittests\Format\Release\FormatTests.exe`

## Tests

The new options are covered by these tests in
`clang/unittests/Format/FormatTest.cpp`:

| Test | Covers |
|---|---|
| `BreakAfterAssignment`, `BreakAfterAssignmentUsesRightHandSideLength`, `BreakAfterAssignmentSkipsFunctionSpecifiersAndDeclarators` | the forced break, the right-hand-side measurement, the exclusions |
| `BreakAfterAssignmentMeasuresStoredLambdaHeader` | stored lambdas: header on the statement line, staircase, break after `](`, captures too long for a line, a lambda inside a call, Allman braces, `noexcept -> T`, `Never` |
| `BreakAfterAssignmentAlignsStoredLambdaBody` | the body's braces follow the header's line: header on the statement line, staircase, `noexcept -> bool`, a nested lambda, `OuterScope`, `Never` |
| `LambdaHeaderOnStatementLine` | `Never` vs. `IfFitsAlways`, trailing return types, `connect()`, nested statements, short bodies, `-> double &`, parentheses around the lambda |
| `LambdaHeaderOnStatementLineOnAssignment` | assignments get the layout, plain calls do not |
| `LambdaHeaderOnStatementLineSkipsNonFittingHeaders` | header of exactly the column limit vs. one more, lambda not the last argument, comment in the header |
| `LambdaHeaderOnStatementLineKeepsTrailingComment` | a `//` comment after the header: long and short bodies, `-> bool`, `[]` without parameters, the comment counted in the column limit, other comments (on a line of their own, block comment, inside the captures), `IfFitsOnAssignment` |
| `LambdaHeaderOnStatementLineSkipsNonStatements` | default argument, type alias, `static_assert`, multi-line raw string, empty lambda |
| `KeepBinaryOperatorLineBreaks` | default `false` re-packs; kept chain; break before the operator moved after it; joined when it fits; too-long input line wrapped further; condition; operand of a call argument; assignment, comma and `?:` breaks not kept; an empty line or comment before the operator; a trailing comment after a fitting and after a long expression; `BreakBeforeBinaryOperators: All` |
| `KeepSpaceBeforeFunctionDeclarationParens` | default `false` normalizes; `true` keeps the spacing of declarations, definitions, constructors, destructors and operators, not of calls and lambdas; explicit specializations (also a member definition) vs. a call with template arguments; unnamed user-defined parameter types with `void`, `virtual`, `const`, `->`, `override`, `= 0`, `= default`, vs. calls, direct initialization and the ambiguous `Event make (Event);`; attributes (`[[deprecated(...)]]`, `__declspec(...)`, `[[nodiscard]] virtual`, `inline virtual`), spaced and unspaced, vs. a variable with an attribute; `SpaceBeforeParens: Always` still applies to calls and lambdas |
| `BreakAfterFunctionDeclarationOpenParen` | default `Never`; `IfOverLimit` breaks after `(` in a declaration, a constructor with an initializer, a definition and an operator; a `//` comment inside the parameters; a lambda body in a default argument (wrapped, with a comment, on one line; the function body not counted); unaffected: fitting declarations, `()`, `(void)`, a trailing comment, a requires clause, several variables, a `#pragma`; a trailing return type stays with `)` when the rest fits |
| `BreakBeforeSingleArgumentCall` | default `Never`; `IfOverLimit` breaks after the outer `(` for a member call, a call with template arguments, a chain, nested calls (staircase), a `//` comment inside the arguments; unaffected: a call that fits, an expression or several arguments, `new`, a long string literal the break would push over the limit, a multi-line lambda body, a `#pragma` |
| `BreakBeforeMultilineLambdaArgument`, `MultilineLambdaArgumentWrapping`, `MultilineLambdaArgumentColumnLimit` | compact callbacks, wrapped headers and macro arguments, assignment indentation, exact fit, overflow and unlimited width |
| `ParenthesizedMultilineLambdaArgument` | macro parentheses, wrapped parameters, comments and compact arguments |
| `MultilineLambdaArgumentTrailingReturnType`, `MultilineLambdaArgumentMultipleStatements` | explicit and wrapped return types, tabs, multi-statement callbacks and wrapper scope |
| `MultilineLambdaArgumentComments`, `FirstMultilineLambdaArgument`, `MultilineLambdaArgumentScope` | comments before and inside headers, first and only arguments, statement-line precedence and non-call expressions |
| `BreakAroundMemberAccess` | default `Before`; `After` wraps dot, arrow, and mixed chains; covers nested calls, field access, comments, short chains, and trailing return arrows |
| `BreakAroundMemberAccessKeepsRequiredBreaks`, `BreakAroundMemberAccessKeepsChainIndent` | breaks required by block or line comments and preserved blank lines; indentation of short chain prefixes and wrapped member-call arguments |
| `AccessSpecifierMacros` | default empty breaks the specifier apart; with the macro: `private` and `protected` specifiers on a line of their own, offset, no space before `:`, empty line before (`Always`) or not (`Never`); `public slots:` unchanged; the macro not followed by a colon |
| `KeepListLineBreaks` | defaults off; with each sub-option: kept breaks in parameter lists, argument lists and braced lists, the other kinds unchanged, template arguments unchanged, a fitting list joined; braced lists without column layout, a trailing comma keeping the author's rows; output formatted with `Parameters` and `Arguments` off unchanged by them |
| `ReturnTypeAlignment` | the backported `ReturnType` tests, plus lambda trailing return types |
| `WithoutNameAlignment` | casts, template arguments, function types, `sizeof`, type aliases, arrays of pointers, unnamed parameters, `catch`; named declarations, structured bindings, attributes, ref-qualifiers and expressions unchanged; `ReturnType` precedence |

`ConfigParseTest.cpp` checks that all option values parse.

Not covered by unit tests yet: the guard against layouts with no valid solution, deeper nesting
such as `f(g(x, [] {...}))`, `BraceWrapping.IndentBraces`, and lambdas in macro definitions.

## Use in rdx

The rdx `.clang-format` enables the options of this fork:

```yaml
BreakAfterAssignment: IfOverLimit
LambdaHeaderOnStatementLine: IfFitsAlways
KeepBinaryOperatorLineBreaks: true    # switched off by the rdx scripts for agent-written code
KeepSpaceBeforeFunctionDeclarationParens: true   # likewise
BreakAfterFunctionDeclarationOpenParen: IfOverLimit
BreakBeforeSingleArgumentCall: IfOverLimit
BreakAroundMemberAccess: After
AccessSpecifierMacros: [VISIBLE_FROM_TESTS]
KeepListLineBreaks:   # Parameters and Arguments switched off by the rdx scripts for agent-written code
  Parameters: true
  Arguments: true
  BracedLists: true
PointerAlignment:
  Default: Right
  ReturnType: Left
  WithoutName: Left
ReferenceAlignment:
  Default: Pointer
  ReturnType: Left
  WithoutName: Left
```

The examples in this document also depend on these upstream options of the rdx configuration.
After the forced break after `=`, they decide how the call itself is wrapped; with other values the
results look different:

```yaml
BreakBeforeBraces: Allman     # also sets BraceWrapping.BeforeLambdaBody
ColumnLimit: 120
AlignAfterOpenBracket: AlwaysBreak
BinPackArguments: true
BinPackParameters: BinPack
PackConstructorInitializers: Never
BreakBeforeBinaryOperators: None
AllowShortLambdasOnASingleLine: Inline
```

A stock clang-format stops with "unknown key" on this file, so every user and build agent needs
this build. The rdx scripts find it through an environment variable, then a local build path, then
`clang-format` on `PATH`, and refuse to run with a binary that cannot read the configuration.

- A style-check script checks enrolled modules (check only).
- A formatting script formats code written by an AI agent: new files completely, existing files
  only on the changed lines, then runs a coding-rules lint. Claude Code hooks and a skill use it.

### Validation on rdx code

Measured on the C++ files of the main rdx solution with the rdx configuration:

- With the new options off, the output is byte-identical to upstream clang-format 21.1.8.
- `BreakAfterAssignment: IfOverLimit` changed 94 places in a 150-file sample. All are breaks after
  a top-level assignment; no new lines exceed 120 columns.
- `LambdaHeaderOnStatementLine` on the 554 files that contain lambdas:

  | | Before | `IfFitsOnAssignment` | `IfFitsAlways` |
  |---|---|---|---|
  | Files changed | – | 20 | 179 |
  | Statements changed | – | 31 | 386 |
  | Lambda in a call, header fits (40): exception layout | 0 | 30 | 30 |
  | One-line lambdas | 585 | 586 | 601 |
  | Folded `{ ...; }` bodies | 160 | 154 | 92 |

- Stored lambdas (`BreakAfterAssignment` measuring only the lambda header): 39 headers that the
  previous build broke inside the captures or parameters now use the staircase. Of these, 9 fit on
  the line after `=`; the others break after `](`, except two whose capture lists don't fit on any
  line. With the body's braces aligned with the header's line, all 142 staircase lambdas get the
  `{` under the `[`; hand-written rdx code does the same in 134 of 156 cases. Compared with the
  previous build, only stored-lambda statements change (110 of 381 files containing such lambdas,
  none of 300 other files).
- `KeepBinaryOperatorLineBreaks: true`, on all 6,633 files of the rdx modules and libraries: of
  2,716 expressions the authors wrote over several lines with breaks at binary operators, 2,152
  keep all their breaks (1,650 with `false`), 405 are joined because they fit on one line. 314
  files change; no new lines over the column limit. Formatting the `false` output again with
  `true` changes no file.
- `KeepSpaceBeforeFunctionDeclarationParens: true` on the same files: formatting the whole code
  base changes 258,305 lines instead of 304,009 and 127 fewer files. Formatting the `false`
  output again with `true` changes no file.
- `BreakAfterFunctionDeclarationOpenParen: IfOverLimit` on 6,627 files: 91 files and 303 lines
  change. Of 134 changed places, 58 are trailing return types that now stay with `)`, 67 other
  declarations that now break after `(` (aligned parameter lists, `) const`, `) Q_DECL_NOTHROW`,
  constructors), and 9 declarations in the third-party OpenCL headers that break before the
  function name instead. No new lines over the column limit.
- `BreakBeforeSingleArgumentCall: IfOverLimit` on the same files: 171 files and 1,482 lines change
  in 357 places, 227 of them `static_cast<void>(...)`. Against the repository, 252 statements
  change; in 112 places the authors already wrote the inner call on a line of its own, which the
  formatter otherwise rewrites. No new lines over the column limit.
- `AccessSpecifierMacros: [VISIBLE_FROM_TESTS]` on the same files: 26 files and 150 lines change; of
  the 43 places, 37 now stay as the authors wrote them, and the other 6 differ from the repository
  only by formatting from other options.
- `KeepListLineBreaks` (all three) on the same files: 1,772 files and 23,431 lines change in 6,793
  places. Against the repository, 3,688 statements change and 4,224 places now stay as the authors
  wrote them. No new lines over the column limit, no new files that need a second formatting pass;
  the only non-whitespace changes are line continuations in two macros. Formatting the output with
  `Parameters` and `Arguments` off (and `BracedLists` on) again with all three on changes no file.
- No crashes, no non-whitespace changes, and no new files that need a second formatting pass.

## Known limitations

- With `BreakBeforeMultilineLambdaArgument`, a multiline lambda argument inside
  another lambda's capture initializer or default parameter can cause the
  formatter to forget the outer break. The outer body may then stay compact
  beside the last parameter even though its header spans several lines.
- A lambda capture list that doesn't fit on a line by itself wraps inside the brackets.
- `BreakBeforeSingleArgumentCall` checks for over-long lines one continuation indent deep. With an
  unbreakable part in a call nested deeper inside the inner call, the forced break can still
  create a line over the column limit, e.g. at a limit of 36,
  `outerCall(innerCall(first, nestedCall("xxxxxxxxxxxxxxxxxxxx")));` gets a 38-column string line.
  On the rdx code base this happens nowhere: the option adds no line over 120 columns.
- Some files need two formatting passes because of comment re-wrapping. This is upstream
  behaviour, not caused by these changes.
- With `BreakAroundMemberAccess: After`, comments next to an operator can affect wrap
  placement and continuation indentation. For example, a required break before an operator
  may keep an earlier binary operand on its line, and a block comment between a line
  comment and the operator may change how later links align. Reflowing a block comment
  after an operator can also require a second pass in `After` mode.
- Nested C99 designated initializers such as `.outer.inner = value` can wrap like a member
  access because clang-format recognizes the first dot as a designator.

## Updating to a newer LLVM

Newer LLVM releases add finer controls for breaking after opening brackets, but none of them
provides `BreakAfterAssignment` or `LambdaHeaderOnStatementLine`. A newer release therefore does not
replace this fork: the rdx commits have to be carried forward.

1. `git fetch origin --tags`
2. Create a branch from the new release tag, e.g. `git switch -c rdx-22 llvmorg-22.1.0`.
3. Cherry-pick the rdx commits: `git cherry-pick llvmorg-21.1.8..backport-pr-169160`. Drop the two
   backport commits if the new release already contains PR #169160.
4. Build, run `FormatTests`, and compare the output on rdx code before switching the team to the
   new binary.

## Repository setup

- `origin`: `llvm/llvm-project`, fetch only. Its push URL is set to `no_push_to_upstream`, so a
  push to upstream fails locally.
- `fork`: `mike-rdx/llvm-project`. Both branches track it, so a plain `git push` updates the fork.
