# Basic
To create a parser, we suggest you create a new class and implement an interface `eng.metarJava.decoders.Parser`. This forces you to create a simple method `Report parse(String text)` in your class. 

A parser should take an METAR text as an input. METAR text should start with a 'METAR' or 'SPECI' prefix, not directly with station ICAO code!

A parser should return a new instance of a `eng.metarJava.Report` class.

# Decoding preliminaries
You can decode the METAR text by our own, however, you can use also already implemented methods in the project. However, to use already implemented methods, such methods do not consume standard `String` class, but the report text string must be converted into a new instance of a `eng.metarJava.decoders.support.ReportLine` class. This line is during analysis divided into two parts:
* `getPre()` returns a part containing a text which has not been consumed and decoded yet,
* `getPost()` returns a part containing a text which has already been processed and decoded.
When working with 'report line', you have to move the cursor during decoding using `move(...)` method. This methods moves a cursor by a selected number of characters, moreover following spaces are skipped too.