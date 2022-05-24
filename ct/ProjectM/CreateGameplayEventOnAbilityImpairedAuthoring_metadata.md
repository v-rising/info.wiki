Type: ProjectM.CreateGameplayEventOnAbilityImpairedAuthoring:
	Base Class: 
		ProjectM.CreateGameplayEventAuthoring

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Id
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Source
		Type: ProjectM.GameplayEventTarget
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: Target
		Type: ProjectM.GameplayEventTarget
		Offset in Defining Type: 0x30
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024896B0
		Ram Offset 0x18248a8b0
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
		File Offset 0x01CB0660
		Ram Offset 0x181cb1860
		Virtual Method Slot: 65535
