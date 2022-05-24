Type: ProjectM.MinionMasterAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: MaxMinions
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: MaxMinionsPerPlayer
		Type: System.Int32[]
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DBB740
		Ram Offset 0x180dbc340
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
		File Offset 0x00DBB830
		Ram Offset 0x180dbc430
		Virtual Method Slot: 65535
