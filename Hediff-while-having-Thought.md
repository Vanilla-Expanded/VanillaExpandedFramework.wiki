The HediffComp_WhileHavingThoughts class keeps a Hediff active while a Thought (or thoughts, provided through a list) is active on the pawn. When the Thought ends, it deletes the Hediff. It does this calculation every 10 seconds to avoid unnecessary lag.

It also checks if other given thoughts are active on the pawn, and removes them as needed. For example, in Vanilla Cooking Expanded it removes the "Consumed Lavish Meal" Thought if the pawn receives the "Consumed Gourmet Meal" Thought, so they don't stack.

An example of use of these two first features can be seen [here](https://github.com/juanosarg/VanillaCookingExpanded/blob/8703c73ad585166a79f9e1a1f54be216a914691c/1.2/Defs/HediffDefs/Hediffs_Global_Misc.xml#L218).

It also ALSO checks if the Hediff was caused by a resurrecting ingredient (basically the Resurrector nanites condiment from Vanilla Cooking Expanded), and if the pawn dies while the Hediff is active, it resurrects it ([example](https://github.com/juanosarg/VanillaCookingExpanded/blob/8703c73ad585166a79f9e1a1f54be216a914691c/1.2/Defs/HediffDefs/Hediffs_Global_Misc.xml#L250)). This is super specific and probably shouldn't be part of this class, but oh well. Bite me.