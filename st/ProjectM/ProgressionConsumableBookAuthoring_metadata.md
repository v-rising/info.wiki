Type: ProjectM.ProgressionConsumableBookAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity
		ProjectM.IRecipeUser

	Field: UnlocksRecipePrefabs
		Type: System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.RecipeDataComponent>>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: UnlocksRecipeAssets
		Type: System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.RecipeDataAsset>>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: UnlocksTechAssets
		Type: System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.TechDataAsset>>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: UnlocksBlueprintPrefabs
		Type: System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.BlueprintDataComponent>>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: UnlocksShapeshiftPrefabs
		Type: System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent>>
		Offset in Defining Type: 0x38
		Has Default: False

	Method: get_UsedRecipes:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.RecipeDataAsset>
		File Offset 0x04823CB0
		Ram Offset 0x1848248b0
		Virtual Method Slot: 7

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04823580
		Ram Offset 0x184824180
		Virtual Method Slot: 6

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: GetRequiredNetworked:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04823C00
		Ram Offset 0x184824800
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
