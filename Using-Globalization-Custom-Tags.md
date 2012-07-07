## Introduction

Create globalized application easier and faster in your view layer with the introduction of the 7 custom tags in the "view" custom tag library that ships with Mach-II 1.9+.

You can use the Globalization custom tags by just importing the Mach-II view tag library at the top of your .cfm view page in your application.

`<cfimport prefix="view" taglib="/MachII/customtags/view/" />`

## The Tags

### Format Number

Formats a number using an optional pattern.

`<view:formatnumber value="" pattern="" />`

### Format Currency

Formats currency.

`<view:formatcurrency value="" />`

### Format Percent

Formats a percentage.

`<view:formatpercent value="" />`

### Format Datetime

Formats a date/time.

`<view:formatdatetime value="" datePattern="" timePatern="" />`

### Format Datetime

Formats a date.

`<view:formatdate value="" pattern="" />`

### Format time

Formats a time.

`<view:formattime value="" pattern="" />`