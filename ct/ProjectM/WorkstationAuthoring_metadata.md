Type: ProjectM.WorkstationAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity
		ProjectM.IRecipeUser

	Nested Types:
		ProjectM.WorkstationAuthoring/StationBonusArray
		ProjectM.WorkstationAuthoring/RecipeArray

	Field: CraftRecipes
		Type: ProjectM.WorkstationAuthoring/RecipeArray
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Bonuses
		Type: ProjectM.WorkstationAuthoring/StationBonusArray
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ActiveSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x28
		Has Default: False

	Field: InactiveSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x30
		Has Default: False

	Method: get_UsedRecipes:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.RecipeDataAsset>
		File Offset 0x027282F0
		Ram Offset 0x1827294f0
		Virtual Method Slot: 7

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02727E30
		Ram Offset 0x182729030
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
		File Offset 0x027281A0
		Ram Offset 0x1827293a0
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
