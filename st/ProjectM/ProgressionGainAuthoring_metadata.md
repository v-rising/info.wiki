Type: ProjectM.ProgressionGainAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity
		ProjectM.IRecipeUser

	Nested Types:
		ProjectM.ProgressionGainAuthoring/RecipeDataArray
		ProjectM.ProgressionGainAuthoring/RecipeDataAssetArray
		ProjectM.ProgressionGainAuthoring/BlueprintArray
		ProjectM.ProgressionGainAuthoring/TechDataAssetArray

	Field: UnlocksRecipes
		Type: ProjectM.ProgressionGainAuthoring/RecipeDataArray
		Offset in Defining Type: 0x18
		Has Default: False

	Field: UnlocksRecipeAssets
		Type: ProjectM.ProgressionGainAuthoring/RecipeDataAssetArray
		Offset in Defining Type: 0x20
		Has Default: False

	Field: UnlocksBlueprints
		Type: ProjectM.ProgressionGainAuthoring/BlueprintArray
		Offset in Defining Type: 0x28
		Has Default: False

	Field: UnlocksTechAssets
		Type: ProjectM.ProgressionGainAuthoring/TechDataAssetArray
		Offset in Defining Type: 0x30
		Has Default: False

	Method: get_UsedRecipes:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.RecipeDataAsset>
		File Offset 0x04824510
		Ram Offset 0x184825110
		Virtual Method Slot: 7

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04823D10
		Ram Offset 0x184824910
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
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04824400
		Ram Offset 0x184825000
		Virtual Method Slot: 65535
