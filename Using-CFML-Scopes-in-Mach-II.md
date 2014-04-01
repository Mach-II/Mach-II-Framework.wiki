<!-- # Using CFML Scopes in Mach-II -->

### Table of Contents

1.  [Form and URL Variables](#FormandURLVariables)
2.  [Application Variables](#ApplicationVariables)
    -   [Setting Properties via the XML File](#SettingPropertiesviatheXMLFile)
    -   [Setting Properties via Property.cfc](#SettingPropertiesviaProperty_cfc)
    -   [Application Scope and Application.cfc](#ApplicationScopeandApplication_cfc)
3.  [Request Variables](#RequestVariables)
4.  [Session Variables](#SessionVariables)

[idwiki_NewPropertyDatatypes]: Mach-II-1.5-Feature%3A-New-Property-Datatypes
[idwiki_EnvironmentPlatformSpecificProperties]: Environment-Platform-Specific-Properties
[idwiki_UsingSessionFacade]: Using-a-Session-Facade

Common CFML scopes such as application, session, request, form, and url, play an important role in CFML applications. When developing with Mach-II, best practices exist to guide you in terms of how these scopes should (or should not) be referenced throughout your applications.

## <a name="FormandURLVariables"></a>Form and URL Variables

As you may be aware, the event object is at the heart of every Mach-II request. One key piece of functionality that the event object offers is to bundle the form and url scopes into one convenient package (the event object itself). Once in the event object, all of your form and url variables are available wherever the event object is passed throughout the lifecycle of the request. This is very convenient behavior as you are no longer concerned whether a variable is in the form or url scope, as the variables in both scopes are made available as arguments within the event object.

To access an event object argument:

```cfm
    <cfset myVar = event.getArg("varName") />
```

## <a name="ApplicationVariables"></a>Application Variables

In Mach-II, application wide variables are defined as Mach-II properties in the mach-ii.xml configuration file. Once defined, these properties can be accessed from anywhere in the application simply by calling `getProperty("myPropertyName")`.

### <a name="SettingPropertiesviatheXMLFile"></a>Setting Properties via the XML File

Defining a property in mach-ii.xml

```xml
    <properties>
        <property name="dsn" value="myDsn" />
    </properties>
```

As you can see, adding simple name value pairs as application properties is very simple in Mach-II. With the 1.5 release, Mach-II introduced the ability to store complex data types including arrays, structs, and CFCs as application wide properties as well. For more information on working with complex data types as Mach-II properties, [see this feature article][idwiki_NewPropertyDatatypes] by Matt Woodward.

### <a name="SettingPropertiesviaProperty_cfc"></a>Setting Properties via Property.cfc

For a complete explanation, please read our wiki entry on setting [Setting Environment / Platform Specific Properties][idwiki_EnvironmentPlatformSpecificProperties].

### <a name="ApplicationScopeandApplication_cfc"></a>Application Scope and Application.cfc

Mach-II properties are application wide and therefore properties are like the application scope. It is best practice to not use the application scope in Mach-II applications and use the properties.

## <a name="RequestVariables"></a>Request Variables

Request scope variables in traditional CFML applications are likely to be event arguments in Mach-II applications. In addition to automatically bundling form and url variables together, Mach-II also makes it easy to add additional arguments into the event object on an "as-need" basis.

Within a .cfm template or CFC:

```cfm
    <cfset event.setArg("argName", "arg value") />
```

Within the mach-ii.xml configuration file

```xml
    <event-handler event="myEvent" access="public">
        <event-arg name="pageTitle" value="This is my page title!" />
        <view-page name="myPage" contentArg="mainContent" />
        <execute subroutine="layoutPage" />
    </event-handler>
```

## <a name="SessionVariables"></a>Session Variables

It is extremely common to encapsulate the access of session variables into a session facade CFC. For a complete review of this concept, check out the wiki entry on [Using a Session Facade][idwiki_UsingSessionFacade].
