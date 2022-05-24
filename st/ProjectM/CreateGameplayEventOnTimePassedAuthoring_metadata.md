Type: ProjectM.CreateGameplayEventOnTimePassedAuthoring:
	Base Class: 
		ProjectM.CreateGameplayEventAuthoring

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Target
		Type: ProjectM.GameplayEventTarget
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Duration
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B73F10
		Ram Offset 0x184b74b10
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
		File Offset 0x005D8820
		Ram Offset 0x1805d9420
		Virtual Method Slot: 65535
