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