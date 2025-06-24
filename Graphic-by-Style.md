[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Animal-Behaviours-Comp-Classes)

CompGraphicByStyle allows an animal to be affected by an ideoligion style, as usually pawns are not affected by styles, only buildings and other items.
```c#
        public List<StyleGraphics> styleGraphics;
        public int changeGraphicsInterval = 2000;
```
StyleGraphics is as follows:
```c#
        public StyleCategoryDef style;
        public string styleImageSuffix;
```
# How do I use this code?

It is a comp class, so you just add it in XML in the `<comps>` tag of the animal you want to be change styles.

You'll also need to add a PawnRenderNode to the animal, VEF.AnimalBehaviours.PawnRenderNode_GraphicByStyle