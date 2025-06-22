![](https://i.imgur.com/vZhQAPW.png)

## This code is obsolete

The Item Processor code was a highly customizable system to create machines (Buildings) that can take from 1 to 3 inputs and produce a given output. Unfortunately, it's code was also a REAL MESS, as it grew uncontrollably and bits and pieces of code were added over the years as they were needed, making it a hell to maintain.

We have removed Item Processor from the VE Framework, and swapped it for the Pipe System! The new code is much prettier, and the new system works much better for the players, which is the important part (example, you can now copy and paste processes!)

## How do I swap?

- Buildings no longer need a custom class.
- Buildings need a comp. This was the case before, it's just a new comp now, PipeSystem.CompProperties_AdvancedResourceProcessor
- ItemAcceptedDef and CombinationDef are now gone, and instead there is a ProcessDef that links everything together. Processes are linked through the aformentioned comp
- The building needs:
```
<inspectorTabs>
	<li>PipeSystem.ITab_Processor</li>
</inspectorTabs>
```
To show a tab to choose the active process

Examples of buildings using the new system:

* The cheese press in Vanilla Cooking Expanded: takes 1 type of milk (with added support for many mod's milks) and turns it into cheese. Cheese increases in quality over time, and the user can choose the desired quality level at which the cheese is extracted. Needs no electricity and doesn't care about room conditions.
* The electric pot in Vanilla Cooking Expanded: takes simple, fine, lavish or gourmet unfinished soup and in three days produces soup. Requires electricity.
* The whiskey barrel in Vanilla Brewing Expanded: takes either whiskey mash or finished whiskey, and turns it into either whiskey or double-aged whiskey. It's light dependent and temperature dependent.


