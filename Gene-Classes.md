The Genes module of Vanilla Expanded Framework adds two Gene classes that can be used:

* Gene_AddsBloodType: This class is used by the blood type fields in [Gene Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Gene-Extension)
* Gene_AddsHediff: This class is used by the hediff adding fields in [Gene Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Gene-Extension)

# How do I use this code?

You'll need to specify the gene class in the GeneDef:

```
<GeneDef>
	<geneClass>VanillaGenesExpanded.Gene_AddsHediff</geneClass>
        .
        .
        .
</GeneDef>
```