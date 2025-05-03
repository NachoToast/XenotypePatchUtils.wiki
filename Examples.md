# Example 1 - Adding Modded Genes

Here's a xenotype that is supposed to feel no pain, in vanilla RimWorld there isn't a painless gene so we simply give it the "reduced pain" gene and call it a day:

```xml
<XenotypeDef>
	<defName>XPU_ExampleXenotypeA</defName>
	<label>XPU example xenotype (a)</label>
	<genes>
		<li>Pain_Reduced</li>
	</genes>
</XenotypeDef>
```

Now we can instruct XPU to give it one of the painless genes from [Big and Small](https://steamcommunity.com/sharedfiles/filedetails/?id=2920751126) or [Alpha Genes](https://steamcommunity.com/workshop/filedetails/?id=2891845502), preferring the former:

```xml
<XenotypeDef>
	<defName>XPU_ExampleXenotypeA</defName>
	<label>XPU example xenotype (a)</label>
	<genes>
		<li>Pain_Reduced</li>
	</genes>
	<modExtensions>
		<li MayRequire="NachoToast.XenotypePatchUtils" Class="XenotypePatchUtils.PatchMePlease">
			<always>
				<li>
					<remove>Pain_Reduced</remove>
					<addFirst>
						<!-- Big & Small - no pain -->
						<li MayRequire="RedMattis.BigSmall.Core">BS_Pain_None</li>

						<!-- Alpha Genes - painless -->
						<li MayRequire="Sarg.AlphaGenes">AG_Painless</li>
					</addFirst>
				</li>
			</always>
		</li>
	</modExtensions>
</XenotypeDef>
```

The `<always>` node tells XPU to always do these actions, and the `<addFirst>` node tells XPU to add the first one of the following GeneDefs that exist.

That's all there is to it!

# Example 2 - Fixing Metabolic Efficiency

Now we have a xenotype that has a very low metabolic efficiency thanks to the presence of the "psychite impervious" gene.

```xml
<XenotypeDef>
	<defName>XPU_ExampleXenotypeB</defName>
	<label>XPU example xenotype (b)</label>
	<genes>
		<li>AddictionImmune_Psychite</li>
	</genes>
</XenotypeDef>
```

We can now define some rules for XPU to process to "correct" the metabolic efficiency:

```xml
<XenotypeDef>
	<defName>XPU_ExampleXenotypeB</defName>
	<label>XPU example xenotype (b)</label>
	<genes>
		<li>AddictionImmune_Psychite</li>
	</genes>
	<modExtensions>
		<li MayRequire="NachoToast.XenotypePatchUtils" Class="XenotypePatchUtils.PatchMePlease">
			<desiredEfficiencyRange>0~0</desiredEfficiencyRange>

			<toFixMetabolism>
				<li>
					<!-- +3 metabolic efficiency -->
					<remove>AddictionImmune_Psychite</remove>
					<add>AddictionResistant_Psychite</add>
				</li>

				<li>
					<!-- +2 or +1 metabolic efficiency -->
					<addBest>
						<li>AptitudeTerrible_Social</li>
						<li>AptitudePoor_Social</li>
					</addBest>
				</li>

				<li>
					<!-- +1 metabolic efficiency -->
					<add MayRequire="Sarg.AlphaGenes">AG_UnderdevelopedTeeth</add>
				</li>
			</toFixMetabolism>
		</li>
	</modExtensions>
</XenotypeDef>
```

Unlike in the previous example, we put these rules in a `<toFixMetabolism>` node, which only runs when the xenotype's metabolic efficiency is outside the target range (indicated by the `<desiredEfficiencyRange>` node). Let's break down the rules:

- Rule 1 will "downgrade" psychite imperviousness to psychite resistance.
  - Since this gives a net + 3 metabolic efficiency, XPU will only execute this rule if the current metabolic efficiency is < 3.
  - If another mod happened to remove the psychite impervious gene beforehand, this rule would not get run either.
- Rule 2 will add the "best" gene out of awful social and poor social.
  - Since we're still below the target metabolic efficiency of 0 at this point, XPU will add awful social as it's gets us closer to 0 than poor social does.
- Rule 3 will add the "underdeveloped teeth" gene from Alpha Genes.
  - Since our metabolic efficiency has reached 0 by this point, XPU won't execute this rule.

# Example 3 - Putting it All Together

Now let's get make a xenotype that combines the `<always>` functionality in example 1 and the `<toFixMetabolism>` functionality in example 2:

```xml
<XenotypeDef>
	<defName>XPU_ExampleXenotypeC</defName>
	<label>XPU example xenotype (c)</label>
	<genes>
		<li>Headbone_MiniHorns</li>
		<li>AddictionResistant_Alcohol</li>
		<li>AptitudeStrong_Plants</li>
		<li MayRequire="RedMattis.BigSmall.Core">BS_FeedingFrenzy</li>
		<li MayRequire="Sarg.AlphaGenes">AG_SurvivalInstinct_Low</li>
	</genes>
	<modExtensions>
		<li MayRequire="NachoToast.XenotypePatchUtils" Class="XenotypePatchUtils.PatchMePlease">
			<desiredEfficiencyRange>2~3</desiredEfficiencyRange>

			<always>
				<li>
					<remove>Headbone_MiniHorns</remove>
					<addFirst>
						<li MayRequire="Sarg.AlphaGenes">AG_Drakonori_Horns</li>
						<li MayRequire="RedMattis.BigSmall.Core">BS_StubbyDemonHorns</li>
					</addFirst>
				</li>

				<li>
					<addFirst>
						<li MayRequire="RedMattis.BigSmall.Core">BS_LargeFrame</li>
						<li MayRequire="Sarg.AlphaGenes">AG_LargerBodySize</li>
						<li MayRequire="void.charactereditor">SZBodySize_40</li>
					</addFirst>
				</li>
			</always>

			<toFixMetabolism>
				<li>
					<!-- +1 -->
					<add>Beauty_Ugly</add>
				</li>

				<li>
					<!-- +1 -->
					<remove>AptitudeStrong_Plants</remove>
				</li>

				<li>
					<!-- +1 or +2 -->
					<addBest>
						<li>AptitudePoor_Melee</li>
						<li>AptitudeTerrible_Melee</li>
					</addBest>
				</li>

				<!-- and going the other way... -->

				<li>
					<!-- -1 or -3 -->
					<addBest>
						<li>AptitudeRemarkable_Shooting</li>
						<li>AptitudeStrong_Shooting</li>
					</addBest>
				</li>

				<li>
					<!-- -1 or -2 -->
					<addBest>
						<li>Mood_Optimist</li>
						<li>Mood_Sanguine</li>
					</addBest>
				</li>
			</toFixMetabolism>
		</li>
	</modExtensions>
</XenotypeDef>
```

Breaking it down a little, in the `<always>` node we are:
- Replacing the vanilla mini-horns with some modded horns, if present.
- Adding a body size gene, from either [Big and Small](https://steamcommunity.com/sharedfiles/filedetails/?id=2920751126), [Alpha Genes](https://steamcommunity.com/workshop/filedetails/?id=2891845502), or [Character Editor](https://steamcommunity.com/sharedfiles/filedetails/?id=1874644848).

And in the `<toFixMetabolism>` node we are:
- Adding the ugly gene if needed.
- Removing the strong plants gene if needed.
- Adding either the poor melee or awful melee gene if needed.
- Adding either the remarkable shooting or strong shooting gene if needed.
- Adding either the sanguine or optimist gene if needed.
