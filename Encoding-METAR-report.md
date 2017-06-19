Once a report object is obtained/created, it can be encoded into its text representation.

To encode object, you will need an instance of the `eng.metarJava.decoders.Formatter` interface. This interface is offering two methods:
* `format(Report report)` - used to format a report into text string, and
* `List<Exception> checkForErrors(Report report)` - used to check if formatting will throw some exception.

There are two implementations of the `Formatter` interface:
* `eng.metarJava.downloaders.USFormatter` - used to format a report using US specific format, and
* `eng.metarJava.downloaders.EUFormatter` - used to format a report using EU specific format.

Instances of both implementations can be created using common constructors.

Simple example of encoding:
```
import eng.metarJava.decoders.USFormatter;
import eng.metarJava.Report;

...

Formatter fmt = new EUFormatter();
Report r = new GenericParser().parse(ret);
String txt = fmt.format(r);
```