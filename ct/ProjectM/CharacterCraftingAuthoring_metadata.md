Type: ProjectM.CharacterCraftingAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity
		ProjectM.IRecipeUser

	Nested Types:
		ProjectM.CharacterCraftingAuthoring/RecipeArray

	Field: CraftRecipes
		Type: ProjectM.CharacterCraftingAuthoring/RecipeArray
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_UsedRecipes:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.RecipeDataAsset>
		File Offset 0x023E0EA0
		Ram Offset 0x1823e20a0
		Virtual Method Slot: 7

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023E0C30
		Ram Offset 0x1823e1e30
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
		File Offset 0x023E0DC0
		Ram Offset 0x1823e1fc0
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CB0660
		Ram Offset 0x181cb1860
		Virtual Method Slot: 65535
