Type: ProjectM.PlaySequenceOnPickupComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: PickupSequenceGuid
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x18
		Has Default: False

	Field: InventoryFullSequenceGuid
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025AF6E0
		Ram Offset 0x1825b08e0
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
