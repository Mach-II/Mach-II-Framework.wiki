# ANT Style Pattern Matcher

**Available in Mach-II 1.8+**

### Table of Contents

1.  [Overview](#Overview)
    -  [Example Patterns](#ExamplePatterns)
    -  [Wildcards](#Wildcards)
2.  [Public Methods](#PublicMethods)
    -  [The `init` method](#Theinitmethod)
    -  [The `isPattern` method](#TheisPatternmethod)
    -  [The `match` method](#Thematchmethod)
    -  [The `matchStart` method](#ThematchStartmethod)
    -  [The `extractPathWithinPattern` method](#TheextractPathWithinPatternmethod)

## <a id="Overview"></a>Overview

The `MachII.util.AntPathMatcher` (1.8) or `MachII.util.matching.AntPathMatcher` (1.9+) is a new utility that was introduced back in Mach-II 1.8 that makes matches against a path with a pattern using ANT-style wildcards. These wildcards look like regular expressions however it they really denote directives. This utility is the major algorithm that drives the view-loader functionality (load views by conventions) that was introduced in Mach-II 1.8.

One of the more common uses for the utility is see if a file path matches a certain pattern. This is useful for loading files on convention. For example, we use the utility for the new pattern [view-loader](View-Loaders) in Mach-II 1.8 which loads all views that match a certain pattern. By default, the pattern used for the view-loader is `/views/**/*.cfm` which will match all `.cfm` files (the `*.cfm` part of the pattern) in the `/views` directory (the `/views/` part of the pattern) and any directory below that (the `**/` part of the pattern and without this part the matched paths would be to `.cfm` files that are in the `/views/` directory only).

### <a id="ExamplePatterns"></a>Example Patterns

<table>
    <thead>
        <tr>
            <th>
                Pattern / Path Separator
            </th>
            <th>
                Pattern Results
            </th>
        </tr>
    </thead>
    <tbody>
    <tr>
        <td style="text-align: left">
            /views/products/**/*.cfm<br>
            .
        </td>
        <td>
            <em>Matches:</em><br>
            /views/products/index.cfm<br>
            /views/products/SE10/index.cfm<br>
            /views/products/SE10/details.cfm<br>
            /views/products/ST80/index.cfm<br>
            /views/products/ST80/details.cfm<br>
            <br>
            <em>Does Not Match:</em><br>
            /views/index.cfm<br>
            /views/aboutUs/index.cfm<br>
            /views/aboutUs/managementTeam.cfm
        </td>
    </tr>
    <tr>
        <td>
            /views/**/*.cfm<br>
            .
        </td>
        <td>
            <em>Matches:</em><br>
            /views/index.cfm<br>
            /views/aboutUs/index.cfm<br>
            /views/aboutUs/managementTeam.cfm<br>
            /views/products/index.cfm<br>
            /views/products/SE10/index.cfm<br>
            /views/products/SE10/details.cfm<br>
            /views/products/ST80/index.cfm<br>
            /views/products/ST80/details.cfm<br>
            <br>
            <em>Does Not Match:</em><br>
            /views/index.htm<br>
            /views/readme.txt
        </td>
    </tr>
    <tr>
        <td>
            /views/index??.cfm<br>
            _
        </td>
        <td>
            <em>Matches:</em><br>
            /views/index01.cfm<br>
            /views/index02.cfm<br>
            /views/indexAA.cfm<br>
            <br>
            <em>Does Not Match:</em><br>
            /views/index01.htm<br>
            /views/index1.cfm<br>
            /views/indexA.cfm<br>
            /views/indexOther.cfm<br>
            /views/anotherDir/index01.cfm<br>
            <br>
            (Remember that ? matches a single character, so the above example matches only files that start with "index", followed by two wildcard characters and then ".cfm".)
        </td>
    </tr>
    </tbody>
</table>

It should be noted that this utility can be used for things other than file paths. Any path that uses path separator (such as `.` dots in CFC paths) can be used. The utility uses `/` as the path separator when matching patterns against a path, but this be changed by passing in an argument to the `init` method of the utility. For example, you could use the utility to match URLs against a pattern.

### <a id="Wildcards"></a>Wildcards

The utility uses three different wildcards.

| **Wilcard** | **Description** |
| ----------- | --------------- | 
|`*`|Matches zero or more characters.|
|`?`|Matches exactly one character.|
|`**`|Matches zero or more directories.|

## <a id="PublicMethods"></a>Public Methods

### <a id=""></a>The `init` method

This method initializes the path pattern matcher and optionally allows you to provide a different path separator (which defaults to `/` if not passed).

This is how you would create an instance of the utility (1.8):

```cfm
    <!--- Using the default path separator --->
    <cfset matcher = CreateObject("component", "MachII.util.AntPathMatcher").init() />
    
    <!--- Setting with a path separator of '.' --->
    <cfset matcher = CreateObject("component", "MachII.util.AntPathMatcher").init(".") />
```

This is how you would create an instance of the utility (1.9+):

```cfm
    <!--- Using the default path separator --->
    <cfset matcher = CreateObject("component", "MachII.util.matcher.SimplePatternMatcher").init() />
```

### <a id="TheisPatternmethod"></a>The `isPattern` method

This method checks if the passed path has a pattern in it by checking to see if the pattern has any `*`'s or `?`'s in it and returns a boolean result.

Example code:

```cfm
    <cfoutput>
        Is '/views/index.cfm' a pattern: #matcher.isPattern("/views/index.cfm")#</br>
        Is '/views/*.cfm' a pattern: #matcher.isPattern("/views/*.cfm")#
    </cfoutput>
```

Example output:

```
    Is '/views/index.cfm' a pattern: false
    Is '/views/*.cfm' a pattern: true
```

### <a id="Thematchmethod"></a>The `match` method

This method matches the passed path against the pattern according to the matching strategy.

Example code:

```cfm
    <cfoutput>
        Does this match: #matcher.match("*bla*/**/bla/**", "XXXblaXXXX/testing/testing/bla/testing/testing")#<br/>
        Does this match: #matcher.match("/bla*bla/test", "/blaXXXbl/test")#
    </cfoutput>
```

Example output:

```
    Does this match: true
    Does this match: false
```

### <a id="ThematchStartmethod"></a>The `matchStart` method

This method matches the given path against the corresponding part of the given pattern according to the matching strategy and determines whether the pattern at least matches as far as the given base path goes, assuming that a full path may then match as well.

Example code:

```cfm
    <cfoutput>
        Does this match: #matcher.matchStart("test/t*.txt", "test")#<br/>
        Does this match: #matcher.matchStart("test*", "tst")#
    </cfoutput>
```

Example output:

```
    Does this match: true
    Does this match: false
```

### <a id="TheextractPathWithinPatternmethod"></a>The `extractPathWithinPattern` method

This method uses a given a pattern and a full path, determine the pattern-mapped part (starting with the element the first wildcard is located in).

Example code:

```cfm
    <cfoutput>
        #matcher.extractPathWithinPattern("/d?cs/*", "/docs/cvs/commit")#</br>
        #matcher.extractPathWithinPattern("/docs/c?s/*.html", "/docs/cvs/commit.html")#
    </cfoutput>
```

Example output:

```
    docs/cvs/commit
    cvs/commit.html
```
