Type: ProjectM.RefinementstationAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity
		ProjectM.IRecipeUser

	Nested Types:
		ProjectM.RefinementstationAuthoring/StationBonusArray
		ProjectM.RefinementstationAuthoring/RecipeArray

	Field: InputSlots
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: OutputSlots
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: NetworkedRefinementstationInventory
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x20
		Has Default: False

	Field: CraftRecipes
		Type: ProjectM.RefinementstationAuthoring/RecipeArray
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Bonuses
		Type: ProjectM.RefinementstationAuthoring/StationBonusArray
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ActiveSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x38
		Has Default: False

	Field: InactiveSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x40
		Has Default: False

	Method: get_UsedRecipes:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.RecipeDataAsset>
		File Offset 0x049FE990
		Ram Offset 0x1849ff590
		Virtual Method Slot: 7

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FE440
		Ram Offset 0x1849ff040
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
		File Offset 0x049FE800
		Ram Offset 0x1849ff400
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FE970
		Ram Offset 0x1849ff570
		Virtual Method Slot: 65535
