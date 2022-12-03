As you can see, Redis stores all the data in UTF-8 Strings / arrays of bytes.

These utilities follow this path, and only allow String class to be used. 
But in Java we have POJO and classes, so we need some help to conver POJO -> String and viceversa.
Also, we may want some specific representation of the POJO in the String , such as: JSON, CSV, YAML

Here [Baeldung](https://www.baeldung.com/java-csv) has some options to use CSV.  

Also we can use Jackson or GSON to covert from/to JSON:  
See [Jackson vs GSON](https://www.baeldung.com/jackson-vs-gson) to see differences.

Also [Jackson](https://github.com/FasterXML/jackson) can serialize to JSON, CSV, TOML, YAML, etc..

There are more...
TBD
