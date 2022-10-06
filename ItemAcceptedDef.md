The item accepted def, as its name implies, defines which items are accepted in a given item processor building. For example, a cheese press needs to have an ItemAcceptedDef saying "Milk" goes in slot "1" of the Building "VCE_CheesePress"

For an example of this, you can check out the ItemAcceptedDefs [of our Vanilla Cooking Expanded mod here](https://github.com/juanosarg/VanillaCookingExpanded/blob/master/1.2/Defs/ItemAcceptedDef/ItemAcceptedDef.xml)


        //ItemAcceptedDef is a simple custom def that assigns products to buildings, and slots.
        //Ingredient insertion code reads from these defs, so if an ingredient isn't there, it won't appear on any item processor

        //defName of the building accepting these ingredients
        public string building;
        //Which slot of the building will these ingredients be inserted on?
        public int slot = 1;
        //A list of ingredient defNames
        public List<string> items;

New item accepted defs can be added via patching too. Imagine for example you want to add a new type of milk to the already existing Cheese Press in Vanilla Cooking Expanded. [You can check an example here](https://github.com/juanosarg/VanillaCookingExpanded/blob/8703c73ad585166a79f9e1a1f54be216a914691c/1.2/Patches/GeneticRimCosmicHorrorsPatch.xml#L104). NOTE that you'll also need to create a [CombinationDef](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/CombinationDef) that tells the press what to do with that milk! Only adding the input wouldn't do much.

Note that machines that have isMachineSpecifiesOutput set to true don't need an ItemAcceptedDef, since they specify an output and get all the needed info from a CombinationDef.