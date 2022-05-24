Type: ProjectM.CreateGameplayEventOnMinionDeathAuthoring:
	Base Class: 
		ProjectM.CreateGameplayEventAuthoring

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Id
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AD33F0
		Ram Offset 0x182ad45f0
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
