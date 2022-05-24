Type: ProjectM.AllowJumpFromCliffsBuffComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: AllowJump
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: BlockJump
		Type: System.Boolean
		Offset in Defining Type: 0x19
		Has Default: False

	Field: ModificationPriority
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0492BE10
		Ram Offset 0x18492ca10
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
		File Offset 0x00FE6820
		Ram Offset 0x180fe7420
		Virtual Method Slot: 65535
