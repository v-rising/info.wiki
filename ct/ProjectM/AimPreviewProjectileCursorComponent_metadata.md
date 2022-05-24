Type: ProjectM.AimPreviewProjectileCursorComponent:
	Base Class: 
		ProjectM.AimPreviewBaseComponent

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: ShowCircle
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: LineSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x20
		Has Default: False

	Field: CircleSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x28
		Has Default: False

	Field: CustomCircleRadius
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022C4730
		Ram Offset 0x1822c5930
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
		File Offset 0x01CB0660
		Ram Offset 0x181cb1860
		Virtual Method Slot: 65535
