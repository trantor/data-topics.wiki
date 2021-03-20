# Introduction
The purpose of this wiki is to collect information and links about data tools and topics of interest (to me, mostly).

# Concepts

## Backward compatibility
The burden and delight of most man-made things. Even in the world of computers, the necessity to avoid reinventing the wheel every time and the advantages of building upon existing infrastructures and technologies offers smoother transitions into new technologies but at the same time an ever-increasing accretion of cruft, technical debt and cognitive load in dealing with all of that.  
Much of the technologies we use today are shaped, even limited, by conditions, products, protocols and conventions which are long gone but still exist in the shadow they left behind, much as in idiomatic expression or sayings that we use every day but whose origins (or even their literal meaning) have become a relic of history.  
A consequence of all this is that it's often of severe importance to bring the historical aspects to light to make sense of seemingly unreasonable and/or unwieldy standards.

Links:  
<https://en.wikipedia.org/wiki/Backward_compatibility>  

## De/Serialization
Serialization/Deserialization (also know as marshalling/unmarshalling) refers to the encoding/decoding of a data structure to/from a format suitable for storage or transmission, either in text-based or binary form.

Links:  
<https://en.wikipedia.org/wiki/Serialization>  
<https://en.wikipedia.org/wiki/Marshalling_(computer_science)>  
<https://en.wikipedia.org/wiki/Comparison_of_data-serialization_formats> 
<https://devopedia.org/data-serialization>  
<https://blog.mbedded.ninja/programming/serialization-formats/a-comparison-of-serialization-formats/>  

## De/Encoding
Encoding (with decoding as the reverse process) refers to the process of taking some data and transforming it into a representation of the data according to a specific algorithm. For instance, encoding text using a specific character encoding refers to its transformation into an actual sequence of bits conforming to the rules of said encoding.
It is a rather general term and a pretty broad topic


# Serialization formats & tools
## CSV
_**C**omma-**s**eparated **v**alues_ (rather often _**C**haracter-**s**eparated **v**alues_).

Links:  
<https://en.wikipedia.org/wiki/Delimiter>  
<https://en.wikipedia.org/wiki/Comma-separated_values>  
<https://en.wikipedia.org/wiki/Delimiter-separated_values>  
<https://en.wikipedia.org/wiki/C0_and_C1_control_codes#Field_separators>  
### Tools
#### miller  
Extraordinary cli tool for tabular data, allowing conversion between multiple formats and complex transformations of data.
Provides a set of verbs, a more complex internal DSL for more complex transformations and a few auxiliary tools built-in as well, performing line-end conversions and other amenities.  
[Docs](https://miller.readthedocs.io) [Github](https://github.com/johnkerl/miller)  
#### csvkit 
Suite of cli commands for CSV manipulation, inspection and conversion to/from other formats. It also provides some degree of SQL support.
[Docs](https://csvkit.readthedocs.io) [Github](https://github.com/wireservice/csvkit)  
#### csvprintf
Tool which mimics _printf_ using csv values. It also converts to/from XML.
[Docs](https://github.com/archiecobbs/csvprintf/wiki/ManPage) [Github](https://github.com/archiecobbs/csvprintf)
#### csvtool
Shipped as part of an oCaml CSV library. Allows for interesting transformations.
[Docs](http://colin.maudry.com/csvtool-manual-page) [Github](https://github.com/Chris00/ocaml-csv)


### 
