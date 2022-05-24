Type: ProjectM.UnitSpawnerstationAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity
		ProjectM.IRecipeUser

	Nested Types:
		ProjectM.UnitSpawnerstationAuthoring/TransformArray
		ProjectM.UnitSpawnerstationAuthoring/StationBonusArray
		ProjectM.UnitSpawnerstationAuthoring/RecipeArray

	Field: MaxSpawnedUnits
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: SpawnPoints
		Type: ProjectM.UnitSpawnerstationAuthoring/TransformArray
		Offset in Defining Type: 0x20
		Has Default: False

	Field: SpawnRadiusMin
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: SpawnRadiusMax
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: OnDestroyAction
		Type: ProjectM.UnitSpawnerOnDestroyAction
		Offset in Defining Type: 0x30
		Has Default: False

	Field: CraftRecipes
		Type: ProjectM.UnitSpawnerstationAuthoring/RecipeArray
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Bonuses
		Type: ProjectM.UnitSpawnerstationAuthoring/StationBonusArray
		Offset in Defining Type: 0x40
		Has Default: False

	Field: ActiveSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x48
		Has Default: False

	Field: InactiveSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x50
		Has Default: False

	Method: get_UsedRecipes:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.RecipeDataAsset>
		File Offset 0x01DC5890
		Ram Offset 0x181dc6a90
		Virtual Method Slot: 7

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DC4F10
		Ram Offset 0x181dc6110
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
		File Offset 0x01DC56E0
		Ram Offset 0x181dc68e0
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DC5860
		Ram Offset 0x181dc6a60
		Virtual Method Slot: 65535
