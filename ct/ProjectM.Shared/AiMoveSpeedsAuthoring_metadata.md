Type: ProjectM.AiMoveSpeedsAuthoring:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Walk
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Run
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: Circle
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Return
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: Variation
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027AC150
		Ram Offset 0x1827ad350
		Virtual Method Slot: 4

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
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
