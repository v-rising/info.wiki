Type: ProjectM.RespawnPointComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: SpawnTravelBuffPrefab
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: SpawnSleepingBuff
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x20
		Has Default: False

	Field: SpawnExitOffset
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x28
		Has Default: False

	Field: SpawnAnimationSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x38
		Has Default: False

	Field: RespawnPointType
		Type: ProjectM.RespawnPointType
		Offset in Defining Type: 0x40
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A08A70
		Ram Offset 0x184a09670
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
		File Offset 0x04A08C00
		Ram Offset 0x184a09800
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
