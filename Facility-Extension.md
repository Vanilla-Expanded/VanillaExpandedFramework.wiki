[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Buildings-Def-Mod-Extensions)

FacilityExtension allows you to tweak the way some linkables link with their "parent" building

```c#
        // If the facility should link to the building on the interaction spots of the building
        public bool linkOnInteractionSpots = false;

        // A Def that this facility is equivalent to, meaning that they're treated as the same facility for the purpose of link amounts.
        public ThingDef equivalentToFacility = null;
        // A list of Facilities that we copy links from
        public List<ThingDef> copyLinksFrom = null;

        // If true, prevents any AffectedByFacilitiesExtension with copyFacilitiesFrom from linking this facility.
        public bool disableAffectedByFacilitiesExtensionLinking = false;
```

# How to use this code?

Here is an example of the school chair linking to the school desk, ignoring interaction spots
```xml
<modExtensions>
      <li Class="VEF.Buildings.FacilityExtension">
        <linkOnInteractionSpots>true</linkOnInteractionSpots>
      </li>
</modExtensions>
```

Another example, the compact multianalyzer in Vanilla Gravship Expanded copying linking properties with vanilla multianalyzer:

```xml
<modExtensions>
      <li Class="VEF.Buildings.FacilityExtension">
        <equivalentToFacility>MultiAnalyzer</equivalentToFacility>
        <copyLinksFrom>
          <li>MultiAnalyzer</li>
        </copyLinksFrom>
      </li>
</modExtensions>
```
