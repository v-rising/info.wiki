Type: ProjectM.TickerAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: TickOnSpawn
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: TimeBetweenTicks
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: MaxTicks
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C2A5A0
		Ram Offset 0x182c2b7a0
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
	Method: OnValidate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C2A650
		Ram Offset 0x182c2b850
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C2A660
		Ram Offset 0x182c2b860
		Virtual Method Slot: 65535
