# Basic
To create a parser, we suggest you create a new class and implement an interface `eng.metarJava.decoders.Parser`. This forces you to create a simple method `Report parse(String text)` in your class. 

A parser should take an METAR text as an input. METAR text should start with a 'METAR' or 'SPECI' prefix, not directly with station ICAO code!

A parser should return a new instance of a `eng.metarJava.Report` class.

# Preliminaries

## ReportLine
You can decode the METAR text by our own, however, you can use also already implemented methods in the project. However, to use already implemented methods, such methods do not consume standard `String` class, but the report text string must be converted into a new instance of a `eng.metarJava.decoders.support.ReportLine` class. This line is during analysis divided into two parts:
* `getPre()` returns a part containing a text which has not been consumed and decoded yet,
* `getPost()` returns a part containing a text which has already been processed and decoded.
When working with 'report line', you have to move the cursor during decoding using `move(...)` method. This method moves a cursor by a selected number of characters, moreover following spaces are skipped too.

## Helpers
To decode you can use a set of already implemented methods. You can find those methods in the `eng.metarJava.decoders.support` package with `...Helper` postfix, like `GenericParserHelper`, `EUParserHelper` or `USParserHelper`.

# Decoding
So, for decoding you have an instance of `ReportLine` class (see above). 

## Checking content of report line
To check a content of report line, you can have two following two options:
* A following content of the line is fixed and optional - e.g. there is or there is not a sequence COR in the current report position
* A following content of the line is variating - e.g. there is one of the following OVC/FEW/... variants, or some sequence of numbers, etc.

### Checking fixed content
To check a fixed content, you can use a simple method `decodeFixedString()` of `GenericParserHelper`. For example, if you are testing, if a metar contains 'RWY' text, call
```
boolean hasRwy = GenericParserHelper.decodeFixedString(reportLine, "RWY");
```
This methods retuns true/false flag if a sequence has been found in the current report-line position. Moreover, if a sequence has been found and a true was returned, it also **moves the cursor in the report line** to the next word, so it skips 'RWY' text in report line and also the following space.

Simple example of the detection of the type of the report:
```
  public static ReportType decodeReportType(ReportLine rl) {
    ReportType ret = ReportType.UNKNOWN;
    if (decodeFixedString(rl, "METAR")) {
      ret = ReportType.METAR;
    } else if (decodeFixedString(rl, "SPECI")) {
      ret = ReportType.SPECI;
    }
    return ret;
  }
```

### Checking variating content
A variating contents means you don't know what exactly is at the position, but you know the form of the formula. The best way to capture this are regular expressions (see google if you are not familiar with them). As an example the variating part can be the time (we know that they are digits, but they are changing), the wind, or the cloud layers.

At the beginning, you have to know your regular expression. Let's say we are decoding a time from the report. Our regular expression will be established as
```
String regex = "^(\\d{2})(\\d{2})(\\d{2})Z";
```

Then we simply try to find this pattern in the report line using common pattern matching:
```
Pattern pattern = Pattern.compile(regex);
Matcher matcher = pattern.matcher(rl.getPre());
```

Then we look for matches. If something has been found, we process groups and at the end, **do not forget to move the cursor in the report line**!!! You can use something like
```
reportLine.move(matcher.group(0).length(), true);
```

The example of the date-time detection:
```
public static DayHourMinute decodeDayTime(ReportLine rl) {
    DayHourMinute ret;
    final String regex = "^(\\d{2})(\\d{2})(\\d{2})Z";
    final Pattern pattern = Pattern.compile(regex);
    final Matcher matcher = pattern.matcher(rl.getPre());

    if (matcher.find()) {
      int d = groupToInt(matcher.group(1));
      int h = groupToInt(matcher.group(2));
      int m = groupToInt(matcher.group(3));
      ret = new DayHourMinute(d, h, m);
      rl.move(7, true);
    } else {
      throw new MissingFieldException(ReportField.dayTime, rl.getPre(), rl.getPost());
    }

    return ret;
  }
```
Note that the method `groupToInt()` is a simple supporting method used to convert string group value into an integer value.