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
		File Offset 0x013D1BE0
		Ram Offset 0x1813d27e0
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
		File Offset 0x013D1C50
		Ram Offset 0x1813d2850
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013D1CB0
		Ram Offset 0x1813d28b0
		Virtual Method Slot: 65535
