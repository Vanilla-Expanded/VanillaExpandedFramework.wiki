[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Genes)

We add three simple gene classes:

* Gene_Ghoul, the gene will only be active if the carrier is a ghoul
* Gene_Shambler, the gene will only be active if the carrier is a shambler
* GeneGendered, the gene will only be active if the carrier is male or female, specified using the `<forGenderOnly>` tag in [GeneExtension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Gene-Extension)

# How do I use this code?

You add these to the `<geneClass>` tag of a GeneDef, for example:

```xml
<geneClass>VEF.Genes.Gene_Shambler</geneClass>
```