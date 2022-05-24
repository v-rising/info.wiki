Type: ProjectM.AimPreviewTravelBuffComponent:
	Base Class: 
		ProjectM.AimPreviewBaseComponent

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: ShowArc
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ArcSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x20
		Has Default: False

	Field: CircleSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0492B6D0
		Ram Offset 0x18492c2d0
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
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
