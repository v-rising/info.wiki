Type: ProjectM.DeathPvPTimerComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: ExtraTime_FirstStack
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ExtraTime_AdditionalStacks
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D32840
		Ram Offset 0x182d33a40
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
		File Offset 0x02D328B0
		Ram Offset 0x182d33ab0
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D32910
		Ram Offset 0x182d33b10
		Virtual Method Slot: 65535
