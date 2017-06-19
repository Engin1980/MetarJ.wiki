To decode a report, you will need an instance of `eng.metarJava.decoders.Parsers` interface. As there are slight differences how some items are formatted in the report across the world, there may exist different parsers for each format. Now, there are three implementations of this interface:
* `eng.metarJava.decoders.EUParser` - used to decode METAR reports in the Europe. In EU, e.g. distances are in meters, speed is in knots or meters-per-second, pressure is in HPa, etc. Most fields are mandatory and they are quite restrictive in their format. This parser should work for all well-formed reports in european airfields.
* `eng.metarJava.decoders.USParser` - used to decode METAR reports in the U.S.A. Here the distances are in state miles or feet and some fields are optional. This parser should work for all reports in US and probably in Mexiko, however it will probably not work for Canada reports (as they are mixture of EU/US).
* `eng.metarJava.decoders.GenericParser` - used to decode a generic report. This class is now obsolete, but will be updated to useable form in future. This parser will try to decode everything if possible in any format.

To decode a report, you need to get an instance and and have a report string (see Downloading section in Wiki). If anything goes wrong during parsing operation, any exception of `eng.metarJava.decoders.exceptions.*` will be thrown. These exceptions are not checked exceptions.
Simple usage:
```
import eng.metarJava.decoders.EUParser;
import eng.metarJava.Report;
import eng.metarJava.decoders.EUParser;

...

Parser parser = new EUParser();
String metarString = "METAR LKMT ....";
Report r = parser.parse(metarString);
```