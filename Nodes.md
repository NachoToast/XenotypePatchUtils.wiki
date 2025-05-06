# \<desiredEfficiencyRange\>

This is an integer range that defines the minimum and maximum metabolic efficiency that XPU should try and achieve.

If you don't specify this, XPU will not try to correct metabolic efficiency.

You don't have to specify both numbers for parsing to succeed either, e.g.

`<desiredEfficiencyRange>0</desiredEfficiencyRange>` is the same as `<desiredEfficiencyRange>0~0</desiredEfficiencyRange>`

# \<always\>

This node defines the list of rules that XPU should **always** execute.

# \<toFixMetabolism\>

This node defines the list of rules that XPU should execute if the xenotype's current metabolic efficiency is outside of the target range.

# \<li\>

Each `<li>` node inside of the `<always>` or `<toFixMetabolism>` nodes defines a single rule.

Rules can utilise any combinatinon of the following nodes:

- `<remove>`
- `<add>`
- `<addFirst>`
- `<addBest>`  (only inside `<toFixMetabolism>` rules)

If any of the operations were to fail, the rule will be skipped.

# \<remove\>

Tries to remove the specified gene from the xenotype's gene list.

Fails if the gene is not in the gene list.

# \<add\>

Tries to add the specified gene to the xenotype's gene list.

Fails if the gene is already in the gene list.

# \<addFirst\>

Tries to add the first gene from the list that exist in the game.

Fails if none of the genes exist in the game, or if any of the genes are already in the gene list.

# \<addAll\>

Tries to add all of the genes from the list that exist in the game.

Fails if any of them are already in the gene list.

# \<addBest\>

> [!CAUTION]
> This can only be used inside `<toFixMetabolism>` rules!

Tries to add the gene that gets the xenotype's metabolic efficiency closest to the target range.

Fails if none of the genes exist in the game, or if any of the genes are already in the gene list.
