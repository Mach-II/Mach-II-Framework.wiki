# Introduction

### Table of Contents

1.  [Introduction](#Introduction)
2.  [What is Mach-II?](#WhatisMachII)
3.  [How do I get started?](#HowdoIgetstarted)
4.  [Other Chapters](#OtherChapters)

## <a id="Introduction"></a>Introduction
Using a traditionally developed application, I will go step-by-step
through the process of converting it into an Object-Oriented Mach-II
application.

CFML applications have traditionally been developed in a very procedural
style. The files of the application generally contain a mix of html,
javascript, css, queries and large swatches of conditional business
logic - all in the same file. If you're fortunate, common layout
elements have been moved into their own files and included into the
content pages.

As new content is required, each page or group of pages is copied and
renamed, with the "body" updated as desired.

Often when a "minor" change occurs to one of those included files, to
the structure of a database table or the layout of the website as a
whole, every file containing that change must be updated. This can lead
to drastically increased time in the maintenance of existing code and in
the addition of new functionality.

The approach taken by Object Oriented Programming is to create a
collection of "objects", where each object manages a certain process and
allows other objects to easily connect to, manipulate or extend upon
those processes.

Mixing procedural and OO programming can allow for slightly more
reusable code, but the application can still be hard to maintain.

Using a programming framework, an application or website can be
developed in a manner that can separate business logic, data and the
user interface into small, manageable and reusable pieces. Those pieces
can then be tied together using a collection of process definitions,
stored in a central location.

## <a id="WhatisMachII"></a>What is Mach-II?

Mach-II is a programming framework for CFML that integrates the
following:

**A.** A software architecture called Implicit Invocation (the "II" in Mach-II)

Implicit Invocation relies on the concept of an event, rather than the
"page" for going from one process to another. For example, the
screenshot in Section I shows pages for displaying lists of data,
individual records, forms and form data processing. A user can request
individual pages regardless of the flow from one page to another.

```html
    http://www.example.com/categories.cfm
```

Using Mach-II, the user does not request the individual files the user
requests an event.

```html
    http://wwww.example.com/index.cfm?event=showCategories
```

Events can be specified public or private. Public events can be
requested directly by the user/browser. Private events can only be
called by other events.

**B.** A design pattern called The Model-View-Controller (MVC)

A design pattern is a defined solution to a recurring issue. The [MVC pattern](What-is-the-Model-View-Controller-%28MVC%29-pattern%3F) consists of:

1.  The Model, which manages data interaction
2.  The View, which manages the User Interface
3.  The Controller, which manages Events by defining the interactions
    between the Model and the View

**C.** Object-oriented programming concepts such as Beans, DAOs and Gateways

These concepts will be defined as they are used.

## <a id="HowdoIgetstarted"></a>How do I get started?

Install the Mach-II framework. The FAQ shows you [how to install the framework](How-Do-I-Install-Mach-II%3F) onto your CFML server.

Then download the [source code for this primer][mach-ii-primer.zip]
and unzip it into your webroot. The included SQL file will create the
tables and data needed for a MySQL database. Scripts for SQL Server and
Oracle will be added later, but you should be able to create the tables
by looking at the .sql file.

The skeleton of the Mach-II Primer groups the files from the procedural
application by content in both the Model and Views folders.

For the sake of this primer, files will be versioned under numbered
folders that correspond with each Step of the process. This will allow
you to see how code is separated bit by bit from procedural, "everything
all at once" files into modular, functionality-specific files.

There's a lot to cover at first and we'll be creating many more files
than the procedural version has. In the end I hope you'll not only have
a better understanding of how Mach-II applications are built, but how
frameworks in general can greatly benefit your development efforts.

## <a id="OtherChapters"></a>Other Chapters

-   [Mach-II Primer Series Navigation][MPS0]
-   [Part 1 - Files versus Events][MPS1]
-   [Part 2 - Variables versus Arguments][MPS2]
-   [Part 3 - Flip This Code][MPS3]
-   [Part 4 - Using Gateways to manage record sets][MPS4]
-   [Part 5 - Mediating events with Listeners][MPS5]
-   [Part 6 - Getting the details with Beans and DAOs][MPS6]
-   [Part 7 - Processing data with Beans and DAOs using Event-Filters][MPS7]

[MPS0]: Mach-II-Primer-Series%3A-Navigation
[MPS1]: Primer-Part-1%3A-Introduction
[MPS2]: Primer-Part-2%3A-Variables-vs.-Arguments
[MPS3]: Primer-Part-3%3A-Flip-This-Code
[MPS4]: Primer-Part-4%3A-Using-Gateways-to-Manage-Record-Sets
[MPS5]: Primer-Part-5%3A-Mediating-Events-with-Listeners
[MPS6]: Primer-Part-6%3A-Getting-the-Details-with-Beans-and-DAOs
[MPS7]: Primer-Part-7%3A-Processing-Data-with-Beans-and-DAOs-Using-Event-Filters


### Attachments

-   [mach-ii-primer.zip](/machii/attachment/wiki/MachIIPrimerSeriesNavigation/mach-ii-primer.zip)

> Special thanks to [Adrian J. Moreno](http://iknowkungfoo.com/) of
> IKnowKungFoo for contributing this series of primers.
