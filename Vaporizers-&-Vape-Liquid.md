# Vaporizers and Liquid Blending

This patch adds three refillable vaporizers, two carrier bases, nicotine extraction, custom liquids, a standalone blending bench, and optional Create production.

## Ingredients and extraction

Vegetable Base is vegetable glycerin (VG). Clear Base is propylene glycol (PG). The technical names appear in their tooltips. These recipes are Minecraft abstractions.

Fill a vanilla cauldron with water and place a lit campfire directly below it. Right-click ingredients in recipe order. Heating takes 200 ticks and pauses without heat. When finished, the same cauldron visibly holds the resulting extract, with its actual fluid color. The entire batch boils down to 250 mB (one normal bottle), displayed at the lowest cauldron level. Right-click with glass bottles to collect it; small bottles collect 150 mB first, then the remaining 100 mB. Draining or discarding the finished batch leaves an empty vanilla cauldron, regardless of its initial water level. Staged batches and finished liquid survive world reloads. Before heating completes, sneak-use with an empty hand cancels and refunds staged ingredients. After completion, it spills finished liquid and returns only unused bottled ingredients/empty input glass; spent ingredients are not refunded. Breaking follows the same distinction and drops an ordinary cauldron. JEI shows the recipes. There is no new extraction block to craft or extraction screen to open.

Finished extract also exposes a drain-only fluid capability for Create pipes. Filling it with other fluids, rain, dripstone, or buckets cannot overwrite or multiply its contents. Returned input containers are delivered on the first collection, or dropped beside the cauldron on its first pipe drain/break. Older partially collected alpha 6 batches migrate without charging water again. Nonfluid extraction recipes retain their existing collection behavior.

| First ingredient | Second ingredient | Cauldron | Bottled output |
| --- | --- | --- | --- |
| 2 Sugar Cane | 2 Wheat Seeds | Water | 250 mB Vegetable Base |
| 4 Raw Tobacco Leaves | Paper | Water | 250 mB Crude Tobacco Extract |
| 3 Cured Tobacco Leaves | Paper | Water | 250 mB Crude Tobacco Extract |

Bottled refinement uses a normal **Brewing Stand**, with Blaze Powder fuel:

| Bottle input | Top ingredient | Bottle output |
| --- | --- | --- |
| Crude Tobacco Extract | Paper | Nicotine Extract |
| Aqua Vitae | Sugar Cane | Clear Base |

One 400-tick brew handles up to three bottles and consumes one top ingredient.
Normal, small and large bottles work, including partially filled bottles. Each
keeps its existing liquid amount, glass size and custom label. No additional water
or collection bottle is needed. Aqua Vitae + Sugar still makes Sugar Essence.
Create's existing heated mixer recipes retain their ingredients and 250 mB yields.
The old clear-base/nicotine cauldron recipes remain available for compatibility
with existing processing/data packs; JEI now directs new production to brewing.

Cured leaves have a lower ingredient cost. Quality-dependent extraction bonuses, fermentation, and aging are not required in this first patch.

Cauldron extraction is recipe-driven: add recipes of type `tobacconistmod:extraction` from any data-pack namespace. Each recipe declares one to three ordered `inputs` with an `ingredient` and `count`, a `result` ItemStack, and a `duration`. Water-potion ingredients use cauldron water instead. Bottled-fluid inputs are measured by their recipe volume, so two 150 mB bottles can supply a 250 mB ingredient; their remaining 50 mB is returned. A large ingredient bottle is reserved during processing; collecting returns its unused liquid in the same sized glass. Normal Aqua Vitae/essence/molasses bottles pour whole 250 mB doses. They cannot supply a fractional remainder after a sized input; use another sized bottle, or decant a normal bottle into large glass first. Unsupported partial attempts spend nothing. Old unfinished batches with an unrepresentable partial debit refund their inputs. Fluid outputs accept small, normal, large, or compatible partially filled bottles. Nonfluid recipe outputs retain the normal glass-bottle collection rule. The extraction process contains no tobacco-specific selection logic. Herbalist can supply additional recipes when both mods are present; its standalone implementation can reuse this recipe and processing design without adopting the vapor features.

## Blending bench

The bench has six 2000 mB reservoirs: Vegetable Base, Clear Base, Nicotine Extract, and three essence slots. Inserting an ingredient bottle transfers its contents into its reservoir and returns the empty glass in Glass. Create pipes can also fill the reservoirs. Shift-clicking an essence bottle skips full or incompatible flavor reservoirs and chooses the next input with room for its whole dose. If all three are unavailable, the bottle stays in your inventory.

1. Supply the bases needed for your selected ratio, optional nicotine, and up to three essences. Pure VG needs no Clear Base.
2. Add empty glass bottles in Bottles.
3. Left-click VG/PG for more VG, right-click for more PG, in 10% steps. Cycle nicotine through None, Low, Medium, and High. Left-click increases it; right-click decreases it. Both selectors also support scrolling.
4. Press Blend Bottle, or enable Auto to produce bottles while ingredients and output space are available. Small, normal, and large bottles take 40, 80, and 320 ticks respectively.
5. Put a blank Liquid Recipe Card in Recipe and press Save Recipe to retain the exact formula. Inserting a saved card pulls matching essence bottles from your main inventory and hotbar for one batch at the selected bottle size. Stored or queued essences count toward that batch. Existing incompatible flavors, missing ingredients, and blocked returned-glass space are left alone; spare inventory bottles stay with you. This happens once on insertion, including shift-click and hotbar swaps, rather than continuously while Auto runs.

A 250 mB batch uses 0/5/10/15 mB nicotine for the four strength choices, one full 250 mB essence dose per populated flavor slot, condensed into a hidden 10 mB contribution, and carrier bases for the remaining volume. The unused essence is spent as part of processing. No recovered Flavor Concentrate is produced. VG/PG is the ratio of those carrier bases, excluding additives. Flavor amounts stay in the data; tooltips list flavor names without proportions.

Select the batch size by inserting Small Glass Bottles (150 mB), normal Glass Bottles (250 mB), or Large Glass Bottles (1000 mB). Formulas remain identical across sizes. Reservoir costs scale with capacity and round up to whole mB. Essence costs round up to whole 250 mB doses: one per flavor for small/normal bottles and four per flavor for large bottles. Ingredient input stacks transfer one bottle at a time and pause if the matching returned glass cannot fit.

A saved card or Auto fixes the formula even when one flavor runs out, preventing automation from silently switching recipes. Changing VG/PG or nicotine clears the card's saved formula. Rename the card in an anvil to apply that name to produced bottles. Auto state is saved, and active processing safely restarts after unloading.

The trash button discards stored essences and clears the flavor recipe; it also stops Auto. Legacy partial concentrates still load, but a flavor batch needs a full 250 mB dose. Small legacy residues left after a full dose are discarded. Legacy Extraction Stations remain registered for alpha 1 worlds, but are removed from crafting and the creative tab.

Hoppers/Funnels insert inputs through non-bottom faces. Bottom extraction exposes finished output and returned containers. Breaking the bench drops its inventory and stores the remaining reservoirs on the dropped bench item, including partial amounts.

## Vaporizers

Craft the devices using copper, iron, glass, quartz, and redstone. Each has a built-in redstone cell and uses the same refill menu and draw controls.

| Device | Tank | Output |
| --- | --- | --- |
| Vape Pen | 100 mB | Fixed, matching the original pen. |
| Cigalike | 75 mB | Fixed 8 W, 40% device output, and a compact 40-unit cell. Curios mouth support. |
| Box Mod | 150 mB | Adjustable 10/20/30/40 W and a lifetime puff counter. |

The box menu has a single wattage selector. Arrow/left/right clicks or scrolling adjust it within the bounds. Higher power produces more/larger particles and consumes more liquid and charge. A full draw at 10 W uses 5 mB and 3 charge units; at 40 W it uses 9 mB and 5 units. The pen retains 6 mB/3 units for a full draw; the cigalike uses 3 mB/2 units. The pen and box cells hold 100 units; the cigalike holds 40. Puff counts survive refills, charging, and item/world saves. Only successful draws count.

- Sneak-use opens the refill and charging menu.
- Load finished Vape Liquid and press Refill. Unused liquid remains in the bottle; empty bottles are returned.
- One redstone dust restores 20 charge units: 20% on the pen/box, 50% on the cigalike, capped at a full cell.
- Hold use for a draw of up to 40 ticks. Shorter draws are possible; draws below 6 ticks do nothing.
- The devices use a raised-hand draw with the texture's tip anchored at the lips, smooth lowering, and delayed exhalation instead of vanilla drinking motion. Refill and Charge buttons use dark, shadow-free text.
- Longer draws consume more liquid and charge. VG increases particle count, size, and lifetime.
- A partially filled pen accepts the same formulation. Empty it through use before changing liquids.
- Nicotine-free liquids emit vapor normally. Nicotine concentration and consumed volume determine the capped Nicotine effect duration. The existing server nicotine toggle applies; leaf-quality regeneration is not inherited.

Vapor is soft, pale, and expands while fading. Create fans can move or remove it. Emission is capped per client tick, respects vanilla particle settings, and is sent only to tracking players.

Equip a loaded, charged cigalike in the optional Curios mouth slot and use the existing mouth-smoking hold/release key. The same minimum six ticks, liquid costs, charge costs, cooldown, and counter apply. Opening a screen or changing the equipped item cancels an unfinished draw. The pen and box mod remain handheld devices.

All three vaporizers can be dyed through the native crafting recipe: combine one device with one or more dyes. Each craft replaces the previous color. Multiple dyes in the same craft blend normally; the old color is excluded. Only the casing changes; mouthpieces, glass, screens, and indicators retain their supplied artwork. Undyed devices retain their original sprites. Dyeing preserves the liquid formula, remaining volume, cell charge, wattage, name, and puff counter. Use a dyed device on an ordinary water cauldron to remove the dye, spending one water level and preserving all device data.

Pure Vegetable Base bottles can refill any empty vape directly, including small and large bottles filled with VG. The tank becomes 100% VG, with no nicotine or flavors, and uses the largest VG cloud profile for its device/power/draw. Refills transfer only the amount needed and retain leftover base in the original bottle. A partly filled tank still requires the same formula; use its remaining blend before switching to pure VG. Raw Clear Base, nicotine extract and essences remain bench ingredients.

## Glass bottles and labels

Two small empty bottles craft from one normal glass bottle; four normal empty bottles craft into one large bottle. Reverse conversions preserve the amount of empty glass. Filled bottles cannot be converted through crafting. Small and large sprites reuse the vanilla glass-bottle pixels at different sizes, with tinted liquid inside.

Small bottles hold 150 mB: two empty Cigalike tanks, one and a half pen tanks, or one Box Mod tank. Normal bottles hold 250 mB and large bottles hold 1000 mB. Refills transfer only the amount needed, retaining unused liquid in the same bottle. Existing partial bottles retain their actual contents; no liquid is added on upgrade. Existing devices filled above the new limit retain all stored liquid and drain normally, but cannot refill until below capacity. Their gauge stays bounded at full, and their tooltip explains the legacy fill.

Sized glass accepts vapor ingredients, finished vape liquid, existing essences, Aqua Vitae, molasses, and water through fluid capabilities. Use a bottle with the source bottle in the other hand to pour between compatible containers. Source water fills empty small/large bottles. Create Spouts and Item Drains use the actual capacity or remaining volume and retain formulas.

Tobacco Boxes accept finished vape liquid in all three bottle sizes. They hold up to 16 small, 8 normal, or 4 large bottles. A box groups only matching bottle sizes, formulas, and remaining volumes; incompatible batches are rejected. Rename the box using its existing label flow to name extracted bottles. A named incoming vape bottle can supply the initial label. Formula and partial volume survive boxing and world saves.

## Bubble Pipe

The Bubble Pipe is a reusable toy crafted from a stick, copper ingot, glass bottle, and magenta dye. Sneak-use with a Mundane Potion in the other hand refills it to 24 blows and returns the glass. Water bottles and sized water bottles cannot refill it. Hold use for at least four ticks, up to 30, then release to blow drifting soap bubbles. Each successful blow spends one charge and awards the optional Pipe Dream advancement. It needs no tobacco and applies no smoking or nicotine effects. It also fits the Curios mouth slot, using an upright bowl and forward-facing stem anchored to its supplied mouthpiece, plus the existing mouth hold/release key. Screen opening, item changes, and under-four-tick draws cancel without spending a blow. Refill it while held before re-equipping.

## Create factory production

Heated Mixers produce the two bases, crude extract, and refined nicotine using equivalent ingredient costs and 250 mB batches. These ingredients and finished liquids support Item Drains and Spouts through fluid capabilities.

For custom mixing, place exactly one saved Liquid Recipe Card in each Basin input inventory. Leave its output filter empty, or use a suitable fluid filter. The card remains reusable.

1. Combine Vegetable Base and Clear Base in the first Basin.
2. Combine the carrier result with Nicotine Extract, if the card calls for nicotine.
3. Introduce one essence in each following Basin, or combine essences separately before joining the carrier stream.
4. Pipe the finished mixture into a tank and bottle it with a Spout.

Each Basin stage uses at most two fluid types. Carrier and nicotine stages consume the exact contribution for one final 250 mB batch; each flavor stage consumes a whole 250 mB essence dose and outputs the resulting intermediate volume. For example, a batch with 5 mB nicotine and two flavor contributions of 10 mB has a 225 mB carrier stage, a 230 mB nicotine stage, a 240 mB first-flavor stage, and a 250 mB finished stage. Intermediates carry their composition through pipes and tanks. A 100% single-carrier, unflavored recipe can convert that base directly into usable liquid.

Different fluid formulations are separate FluidStacks; pipes and tanks never silently average them. Intentional staged mixing validates the card and all current inputs, simulates output capacity, and rolls back input extraction if output acceptance fails.

## Vapor advancements

These optional milestones join the existing tobacco advancement tree. They do not unlock mechanics. Both vanilla and Create products qualify.

| Advancement | Requirement |
| --- | --- |
| A Clear Start | Obtain both carrier bases, together or separately. |
| Small Batch | Carry a nonempty bottle of usable vape liquid. Legacy essence concentrates do not count. |
| Recipe for Success | Save a valid formula onto a Recipe Card. |
| First Exhale | Successfully draw from a loaded, charged pen. |
| Flavor Composer | Draw from a liquid with two or more different essences. |
| Just the Flavor | Draw from flavored liquid with zero nicotine. |
| Cloud Chaser | Complete a full 40-tick draw with at least 80% VG. |
| Pipe Dream | Successfully blow bubbles from a refilled Bubble Pipe. |