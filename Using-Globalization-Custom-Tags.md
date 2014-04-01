<!-- # Using Globalization Custom Tags -->

### Table of Contents

1.  [Introduction](#Introduction)
2.  [The Tags](#TheTags)
    -   [Common/Shared Attributes in All Tags Below](#CommonSharedAttributes)
    -   [Format Number](#FormatNumber)
    -   [Format Currency](#FormatCurrency)
    -   [Format Percent](#FormatPercent)
    -   [Format Datetime](#FormatDatetime)
    -   [Format Date](#FormatDate)
    -   [Format Time](#FormatTime)

[idext_java_math_RoundingMode]: http://docs.oracle.com/javase/1.5.0/docs/api/java/math/RoundingMode.html
[idext_java_Decimal_Pattern_Format]: http://docs.oracle.com/javase/tutorial/i18n/format/decimalFormat.html
[idext_simpleDateFormat]: http://docs.oracle.com/javase/1.4.2/docs/api/java/text/SimpleDateFormat.html

## <a name="Introduction"></a>Introduction

Create globalized application easier and faster in your view layer with the introduction of the 7 custom tags in the "view" custom tag library that ships with Mach-II 1.9+.

You can use the Globalization custom tags by just importing the Mach-II view tag library at the top of your .cfm view page in your application.

```cfm
    <cfimport prefix="view" taglib="/MachII/customtags/view/" />
```

## <a name="TheTags"></a>The Tags

### <a name="CommonSharedAttributes"></a>Common/Shared Attributes in All Tags Below

* `var` - optional - string -The variable to assign the output of the formatter to. Defaults to outputting to screen and not to a variable. Be sure to use a fully qualified variables (i.e. `variables.something`).
* `display` - optional - boolean - Outputs to screen. Defaults to true.
* `locale` - optional - string - The locale to use. Defaults to the current request locale.
* `defaultValue` - optional - string - The value to use if the length of `value` equals 0.

### <a name="FormatNumber"></a>Format Number

Formats a number using an optional pattern and rounding mode.

```cfm
    <view:formatnumber
        value="12345.96"
        pattern=__,___.__"
        roundingMode="UP|DOWN|CEILING|FLOOR|HALF_UP|HALF_DOWN|HALF_EVEN|UNNECESSARY" />
```

Also allows to nest the value between a start and closing tag:

```cfm
    <view:formatnumber>12345.96</view:formatnumber>
```

**Attributes**

* `value` - required - The value to format.
* `pattern` - optional - string - The pattern to use in the formatter. Defaults to the default pattern for the current or passed locale.
* `roundingMode` - optional - valid list item - The rounding mode to use if the input value needs rounding based on the pattern. See this documentation for more information [java.math.RoundingMode][idext_java_math_RoundingMode]. Defaults to NO rounding.

**Using Patterns**

The optional `pattern` attribute takes a the pattern for formatting otherwise it will default the Java pattern for current locale. We use the [Java Decimal Pattern Format][idext_java_Decimal_Pattern_Format] for all patterns except we use `_` (underscored) instead of `#` (pound sign) because of the special meaning of pounds in CFML.

### <a name="FormatCurrency"></a>Format Currency

Formats currency.

```cfm
    <view:formatcurrency value="12345.96" />
```

Also allows to nest the value between a start and closing tag:

```cfm
    <view:formatcurrency>12345.96</view:formatcurrency>
```

**Attributes**

* `value` - required - The value to format.

### <a name="FormatPercent"></a>Format Percent

Formats a percentage.

```cfm
    <view:formatpercent value="12345.96" />
```

Also allows to nest the value between a start and closing tag:

```cfm
    <view:formatpercent>12345.96</view:formatpercent>
```

**Attributes**

* `value` - required - The value to format.

### <a name="FormatDatetime"></a>Format Datetime

Formats a date/time.

```cfm
    <view:formatdatetime value="#variables.someDatetime"
        pattern="short|medium|long|full|custom pattern" />
```

Also allows to nest the value between a start and closing tag:

```cfm
    <view:formatdatetime>ts{2012-07-07 15:31:00}</view:formatdatetime>
```

**Attributes**

* `value` - required - date - The value to format.
* `pattern` - optional - lists of values or custom patterns - The pattern to use for the formatting - takes a list or array (first position date, second position time). Defaults to the SHORT for the current locale. Custom formats follow the Java [SimpleDateFormat][idext_simpleDateFormat] class.

**Examples**

Same pattern for both date and time:

```cfm
    <view:formatdatetime value="#variables.someDatetime" pattern="full" />
```

Different patterns for both date (full) and time (short):

```cfm
    <view:formatdatetime value="#variables.someDatetime" pattern="full,short" />
```

Or using arrays:

```cfm
    <view:formatdatetime value="#variables.someDatetime" pattern="#['full', 'short']#" />
```

### <a name="FormatDate"></a>Format Date

Formats a date.

```cfm
    <view:formatdate value="#variables.someDatetime"
        pattern="short|medium|long|full|custom pattern" />`
```

Also allows to nest the value between a start and closing tag:

```cfm
    <view:formatdate>ts{2012-07-07 15:31:00}</view:formatdate>
```

**Attributes**

* `value` - required - date - The value to format.
* `pattern` - optional - list of value or custom pattern - The pattern to use for the formatting. Defaults to the default pattern for the current locale. Custom formats follow the Java [SimpleDateFormat][idext_simpleDateFormat] class.

### <a name="FormatTime"></a>Format Time

Formats a time.

```cfm
    <view:formattime value="#variables.someDatetime"
        pattern="short|medium|long|full|custom pattern" />`
```

Also allows to nest the value between a start and closing tag:

```cfm
    <view:formattime>ts{2012-07-07 15:31:00}</view:formattime>
```

**Attributes**

* `value` - required - date - The value to format.
* `pattern` - optional - list of value or custom pattern - The pattern to use for the formatting. Defaults to the default pattern for the current locale. Custom formats follow the Java [SimpleDateFormat][idext_simpleDateFormat] class.
