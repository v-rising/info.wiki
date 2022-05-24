Type: ProjectM.LifetimeComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: IncreaseLifetimeByStacks
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: LifeTimeIncreaseModifier
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: UseRandomDuration
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Duration
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: MinDuration
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: MaxDuration
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: EndAction
		Type: ProjectM.LifeTimeEndAction
		Offset in Defining Type: 0x30
		Has Default: False

	Field: UpdateWhenDisabled
		Type: System.Boolean
		Offset in Defining Type: 0x34
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02580BC0
		Ram Offset 0x182581dc0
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
		File Offset 0x02580D00
		Ram Offset 0x182581f00
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02580D60
		Ram Offset 0x182581f60
		Virtual Method Slot: 65535
