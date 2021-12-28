If you have experience with xml patches, you may already know about the useful Patch Operations that exist.

Expanded Materials - Metals includes a custom one that is very useful for patches, as it allows you to split the resource cost of things into two different resources, for example, let's say you want to patch all the automatic facilities from Vanilla Factions Expanded - Mechanoids to have their steel cost reduced and balanced out with concrete mix. You would do something like this:

```xml
<li Class="PatchOperationSequence">
	<success>Always</success>
	<operations>
		<li Class="PatchOperationTest">
			<xpath>Defs/ThingDef[@ParentName = "BuildingBase" and costList/VFE_ComponentMechanoid and not(comps/ li[@Class = "VFE.Mechanoids.CompProperties_MachineChargingStation"])]/costList/Steel</xpath>
			<success>Normal</success>
		</li>
		<li Class="MaterialPatchingUtility.PatchOperationBalanceMaterial">
			<xpath>Defs/ThingDef[@ParentName = "BuildingBase" and costList/VFE_ComponentMechanoid and not(comps/ li[@Class = "VFE.Mechanoids.CompProperties_MachineChargingStation"])]/costList/Steel</xpath>
			<percentage>45</percentage>
			<material>VMEu_Concrete</material>
		</li>
	</operations>
</li>
```

Notice that here I have made use of `PatchOperationSequence` to make these two operations execute one after another, and if one of them fails, the whole patch will fail as well.
This is because we need to first check if the xml node we want to patch does exist. We do so by using `PatchOperationTest` and then we use our `MaterialPatchingUtility.PatchOperationBalanceMaterial` with the same target node to patch the node only if it exists.

This custom patch operation only takes two arguments, as you need to target the node that corresponds to the material that you desire to patch, as you can see above. The two arguments are `percentage`. which determines the percentage of the original resource that will be substracted from the original recipe, and `material`, which determines the resource that will be used to balance the recipe.