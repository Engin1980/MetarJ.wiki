# Repo projects
Repo contains 6 projects explained below:

## MetarJava
This is the _core_ project containing all classes used to represent METAR reports. It is divided into four packages:
* eng.metarJava - the main package containing all general classes representing basic meteorological elements, like a report, wind, visibility, runway states, etc.
* eng.metarJava.enums - a package containing enumerations used in the project, like report types, units (distance, speed, pressure) and phenomena types.
* eng.metarJava.exceptions - a package containing exceptions used by this project.
* eng.metarJava.support - a project containing supporting classes used by the _eng.metarJava_ package, but not the meteorological elements, like day-time representation, lists, etc.

## MetarJavaDecoders
This project contains classes used to decode and encode METAR report from/into its text representation. Decoding is done using _xxxParser_ classes, encoding is done using _xxxFormatter_ classes. Contains three packages:
* eng.metarJava.decoders - the main package containing _Parser_ and _Formatter_ classes and their implementations, now for EU and US.
* eng.metarJava.decoders.exceptions - a package containing exceptions used by this project.
* eng.metarJava.decoders.support - a package containing supporting classes used by the classes in the main package. Most interesting are _xxxHelper_ classes used to simplify most common encoding/decoding operations.

## MetarJavaDownloader
This project contains classes used to download METAR reports from the Internet. It contains only one package:
* eng.metarJava.downloaders - which contains main downloading class _Downloader_ and (currently) its one implementation _NoaaGovDownloader_ downloading METAR reports from _noaa.gov_ server.

## MetarDemoClient
This project is a simple JavaFX interface used to test and demonstrate the behavior of the downloading, decoding and encoding.

### ObjecTreeBuilder
This project is not generally for MetarJ project, but is used by _MetarDemoClient_ project to visualise the decoding result.

## MetarTesting
This project is used to simply test the decoding/encoding over a big set of airfields at once and is supposed to be used for testing purposes only.