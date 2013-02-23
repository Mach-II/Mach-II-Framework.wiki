# Simple Pattern Matcher

**Available in Mach-II 1.8+**

#### Table of Contents

1.  [Overview](#idtoc_Overview)
    1.  [Example Patterns](#idtoc_ExamplePatterns)
2.  [Public Methods](#idtoc_PublicMethods)
    1.  [The `init` method](#idtoc_Theinitmethod)
    2.  [The `isPattern` method](#idtoc_TheisPatternmethod)
    3.  [The `match` method](#idtoc_Thematchmethod)

[idwiki_ANTPatternMatcher]: /machii/wiki/ANTPatternMatcher
[idwiki_RemovingEventHandlersForSecurity]: /machii/wiki/RemovingEventHandlersForSecurity

## <a id="idtoc_Overview"></a>Overview

The `MachII.util.SimplePatternMatcher` (1.8) or `MachII.util.matching.SimplePatternMatcher` (1.9+) is a new utility introduced in Mach-II 1.8 that makes matches by allowing you to use a simple `*` wildcard. This allows you to check a string against a pattern using the `*` wildcard.

### <a id="idtoc_ExamplePatterns"></a>Example Patterns


| **Pattern ** | **Text to Match** | ** Does Pattern Match?** |
| ------------ | ----------------- | ------------------------ |
|[nothing]|[nothing]|false (no pattern)|
|`1`|[nothing]|false|
|`*`|`Mach-II`|true|
|`123`|`123`|true (exact match)|
|`get*`|`getMe`|true|
|`get*`|`setMe`|false|
|`*stuff*`|`getMeTest`|false|
|`*stuff*`|`getstuffTest`|true|
|`3*3`|`3`|false|
|`3*3`|`33`|true|
|`12*45*78`|`12345678`|true|
|`12*45*78`|`123456789`|false|

For complex pattern matching when a path separator is being used such as a file path (`/` or `\`) or url (`/`) use the [ANT Style Pattern Matcher][idwiki_ANTPatternMatcher].

## <a id="idtoc_PublicMethods"></a>Public Methods

### <a id="idtoc_Theinitmethod"></a>The `init` method

This method initializes the simple pattern matcher and takes no arguments..

This is how you would create an instance of the utility (1.8):

```cfm
    <!--- Using the default path separator --->
    <cfset matcher = CreateObject("component", "MachII.util.SimplePatternMatcher").init() />
```

This is how you would create an instance of the utility (1.9+):

```cfm
    <!--- Using the default path separator --->
    <cfset matcher = CreateObject("component", "MachII.util.matching.SimplePatternMatcher").init() />
```

### <a id="idtoc_TheisPatternmethod"></a>The `isPattern` method

This method checks if the passed path has a pattern in it by checking to see if the pattern has any `*`'s in it and returns a boolean result.

Example code:

```cxfm
    <cfoutput>
        Is 'test.*' a pattern:(/machii/wiki/RemovingEventHandlersForSecurity) #matcher.isPattern("test.*")#</br>
        Is 'test...' a pattern: #matcher.isPattern("test...")#
    </cfoutput>
```

Example output:

```
    Is 'test.*' a pattern: true
    Is 'test...' a pattern: false
```

### <a id="idtoc_Thematchmethod"></a>The `match` method

Performs a match of simple a pattern or array of patterns against the text. It can perform a match against a single pattern or an array of patterns.

Example code using a single pattern:

```cfm
    <cfoutput>Does this pattern match: #matcher.match("give*", "giveMeLotsOfMoney")#</cfoutput>
```

Example output using a single pattern:

```
    Does this pattern match: true
```

Example code using multiple patterns in an array:

```cfm
    <cfset patterns = ArrayNew(1) />
    <cfset patterns[1] = "123*" />
    <cfset patterns[2] = "abc*" />
    <cfset patterns[3] = "m2*" />
    <cfoutput>Does this pattern match: #matcher.match(patterns, "12345678")#</cfoutput>
```

Example output using multiple patterns in an array:

```
Does this pattern match: true (matches the 123* pattern)
```

For a real world example of the simple pattern matcher in use, check out [Removing Event-Handlers for Security Reasons][idwiki_RemovingEventHandlersForSecurity] wiki entry.
