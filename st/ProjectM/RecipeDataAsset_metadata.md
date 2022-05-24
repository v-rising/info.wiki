Type: ProjectM.RecipeDataAsset:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:
		ProjectM.IConvertAsset

	Nested Types:
		ProjectM.RecipeDataAsset/RecipeRequirement
		ProjectM.RecipeDataAsset/RecipeOutputItemEntry
		ProjectM.RecipeDataAsset/RecipeOutputUnitEntry
		ProjectM.RecipeDataAsset/<>c

	Field: OutputItems
		Type: System.Collections.Generic.List`1<ProjectM.RecipeDataAsset/RecipeOutputItemEntry>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: OutputUnits
		Type: System.Collections.Generic.List`1<ProjectM.RecipeDataAsset/RecipeOutputUnitEntry>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ItemCost
		Type: System.Collections.Generic.List`1<ProjectM.RecipeDataAsset/RecipeRequirement>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: SharedItemCost
		Type: System.Collections.Generic.List`1<ProjectM.SharedItemRequirementAsset>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: CraftDuration
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: CraftDurationTimer
		Type: ProjectM.BasicTimerSettings
		Offset in Defining Type: 0x40
		Has Default: False

	Field: HudSortingOrder
		Type: System.Int32
		Offset in Defining Type: 0x48
		Has Default: False

	Field: AlwaysUnlocked
		Type: System.Boolean
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: RepairItemCost
		Type: System.Collections.Generic.List`1<ProjectM.RecipeDataAsset/RecipeRequirement>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: SharedRepairCost
		Type: System.Collections.Generic.List`1<ProjectM.SharedItemRequirementAsset>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: RequiresUserContentFlags
		Type: ProjectM.Shared.UserContentFlags
		Offset in Defining Type: 0x60
		Has Default: False

	Field: Skins
		Type: ProjectM.RecipeDataAsset[]
		Offset in Defining Type: 0x68
		Has Default: False

	Field: IgnoreRepairCostRequirement
		Type: System.Boolean
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _Guid
		Type: System.String
		Offset in Defining Type: 0x78
		Has Default: False

	Method: get_GuidHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x049FD070
		Ram Offset 0x1849fdc70
		Virtual Method Slot: 65535

	Method: GetPrefabGUID:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x049FD070
		Ram Offset 0x1849fdc70
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FC020
		Ram Offset 0x1849fcc20
		Virtual Method Slot: 4

		Parameter 0:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: AddToRuntimeBuffer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FBA00
		Ram Offset 0x1849fc600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.WorkstationRecipesBuffer>
			Default Value: 
	Method: AddToRuntimeBuffer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FBD00
		Ram Offset 0x1849fc900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.RefinementstationRecipesBuffer>
			Default Value: 
	Method: OnBeforeSerialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: OnAfterDeserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FD0A0
		Ram Offset 0x1849fdca0
		Virtual Method Slot: 65535
