`AdditionalVerbProps` is a class used to provide, as the name implies, additional properties for verbs in MVCF. It has the following fields:

### `label` : `string` (required)
The most important field, this is used to figure out which verb this applies to. It must exactly match the `label` field of the verb you want to apply it to.

### `canBeToggled` : `bool` (default: `false`)
Sets if the player can toggle the use of this verb.

### `visualLabel` : `string` (default: `label`)
If you want to provide a separate label than what you use to link the verb to these props, here is the place. This is useful to have the `label` be an internal name. For more information, see [Verb Label Strategy](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/More-Details#verb-label-strategy).

### `description` : `string` (default: the description of the parent)
Describe the verb, shown when mousing over the verb's gizmo.

### `graphic` : `GraphicData` (optional)
Provides a graphic, used for two things: 1. If `draw` is `true`, this is what will be drawn, and 2. this is used as an icon for the verb's gizmo. For more information, see [Verb Icon Strategy](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/More-Details#verb-icon-strategy).

### `separateToggle` : `bool` (default: `false`)
Show a separate toggle gizmo, rather than having it be a checkbox on top of the verb's fire gizmo. If this is `false` or not provided for any verb in your mod, you need to enable the feature `IntegratedToggle` in your `ModDef`.

### `toggleLabel` : `string` (default: `visualLabel`)
Label for the toggle gizmo, only used if `separateToggle` is `true`.

### `toggleDescription` : `string` (default: `description`)
Description for the toggle gizmo, used on mouseover. Only used if `separateToggle` is `true`.

### `toggleIconPath` : `string` (optional)
Path to a icon to use for the toggle gizmo. Defaults to the same icon as the verb, which is explained in [Verb Icon Strategy](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/More-Details#verb-icon-strategy). Only used if `separateToggle` is `true`.

### `draw` : `bool` (default: `false`)
Should this verb be draw on top of the pawn using it? If `true`, you must provide a `graphic` for the pawn and enable the feature `Drawing` in your `ModDef`.

### `specificPositions` : `List<DrawPosition>` (optional)
List of draw positions to use. This is explained in [More Details](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/More-Details#drawposition).

### `defaultPosition` : `DrawPosition` (default: `(0, 0)`)
If the owner doesn't match any `defNames` from `specificPositions`, then this `DrawPosition` is used.

### `drawScale` : `float` (default: `1f`)
How much to scale the icon when drawing. Only used if `draw` is true.

### `scalings` : `List<Scaling>` (optional)
Specific scalings to use. This is explained in [More Details](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/More-Details#scaling).

### `humanAsDefault` : `bool` (default: `false`)
If true, pawns that do not match any specific `defName` in `scalings` and/or `specificPositions` will search for the ones with a `defName` of `Human`. Useful to support modded races easily.

### `canFireIndependently` : `bool` (default: `false`)
Should this verb fire independent of its owner? Verbs with this set will fire at enemies regardless of the state of the owner and will not change the stance of the owner.

### `managedClass` : `Type` (default: `TurretVerb` if `canFireIndependently` is `true`, otherwise `ManagedVerb`) [ADVANCED USAGE]
The class to use for this verb in the `VerbManager`. Must be a subclass of the default value. I recommend looking through the source of MVCF to figure out how to use this, sorry.