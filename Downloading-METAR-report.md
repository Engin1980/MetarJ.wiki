To download a report, you need an implementation of `eng.metarJava.downloaders.Downloader` interface. Currently, the project contains only one implementation downloading data from http://noaa.gov server, called `eng.metarJava.downloaders.NoaaGovDownloader`.

This implementation (as every implementation of `Downloader` interface) contains method `parse(String icao)` returning a string containing report. This method invokes `MalformedURLException`, typically in cases when icao is empty or nonsense, and `IOException`, typically when internet connection error occured.

Simple example:

```
 Downloader d = new NoaaGovDownloader();
    
    String ret = "N/A";
    try {
      ret = d.download("LKPR");
    } catch (IOException ex) {
      System.out.println(ex.getMessage());
    }
    System.out.println(ret);
```