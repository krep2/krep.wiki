`krep` supports to configure in XML format. Different support levels of XML have
been deployed.

The `base` branch has been developed to support XML configuration function. And
each branches have their own extended support format.

Class `XmlConfigFile` is the general base class to handle the XML file. It
provides the methods to handle the XML elements and attributes, and it can
parse the elements for `krep` options.

```xml
<?xml version="1.0" encoding="utf-8"?>
<global-options>
  <option name="job" value="8"/>
  <option name="force"/>
</global-options>
```

`KrepXmlConfigFile` is implemented to extend the function for `krep`. It
supports to parse `krep` patterns, which can be used in many functions and
expanded easily for plug-ins.

(lineage.xml)[https://github.com/cadappl/krep_batch_xml/blob/master/repos/lineage.xml]
contains the usage how to present the XML. It can support the elements like
`patterns`, `exclude-patterns`, `replace-patterns` or `rp-patterns`. And its
children can support `pattern`, `exclude-pattern` and `replace-pattern`. More
details about `pattern` can refer to wiki of
(pattern)[https://github.com/cadappl/krep/wiki/User:-Pattern].

For other plug-ins, `KrepXmlConfigFile` can be used as the parent class to
implement its own XmlConfigFile parser.
(BatchXmlConfigFile)[https://github.com/cadappl/krep/blob/krep/krep_subcmds/batch_subcmd.py]
in `batch_subcmd.py` is the one to more functions like `project`, `hook`, and
`include`. And
(RepoImportXmlConfigFile)[https://github.com/cadappl/krep/blob/krep/krep_subcmds/repo_import_subcmd.py]
in `repo_import_subcmd.py` is another example to demonstrate how to use the
class to implement its own XML configuration format.