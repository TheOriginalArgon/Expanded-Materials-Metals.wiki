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