Type: ProjectM.CreateGameplayEventOnDestroyAuthoring:
	Base Class: 
		ProjectM.CreateGameplayEventAuthoring

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Id
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Target
		Type: ProjectM.GameplayEventTarget
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: SpecificDestroyReason
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Field: DestroyReason
		Type: ProjectM.DestroyReason
		Offset in Defining Type: 0x31
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AD2D30
		Ram Offset 0x182ad3f30
		Virtual Method Slot: 9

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
		File Offset 0x01A60D10
		Ram Offset 0x181a61f10
		Virtual Method Slot: 65535
