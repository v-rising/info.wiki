Type: ProjectM.Sequencer.MaterialPropertyEventBuilder:
	Base Class: 
		Stunlock.Sequencer.SequencerEventBuilder

	Interfaces:

	Field: TargetParameter
		Type: Stunlock.Sequencer.BlackboardParameterBuilder
		Offset in Defining Type: 0x38
		Has Default: False

	Field: FloatParameter
		Type: Stunlock.Sequencer.BlackboardParameterBuilder
		Offset in Defining Type: 0x50
		Has Default: False

	Field: Float4Parameter
		Type: Stunlock.Sequencer.BlackboardParameterBuilder
		Offset in Defining Type: 0x68
		Has Default: False

	Field: MaterialPropertyType
		Type: ProjectM.Sequencer.MaterialPropertyTypeEnum
		Offset in Defining Type: 0x80
		Has Default: False

	Field: RendererMask
		Type: System.Int32
		Offset in Defining Type: 0x84
		Has Default: False

	Field: Importance
		Type: System.Int32
		Offset in Defining Type: 0x88
		Has Default: False

	Field: UseCustomProperty
		Type: System.Boolean
		Offset in Defining Type: 0x8C
		Has Default: False

	Field: CustomProperty
		Type: System.String
		Offset in Defining Type: 0x90
		Has Default: False

	Field: Property
		Type: ProjectM.Sequencer.SupportedDotsProperty
		Offset in Defining Type: 0x98
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C2B770
		Ram Offset 0x184c2c370
		Virtual Method Slot: 5

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
		Parameter 3:
			Name: sequenceEditorObject
			Type: ProjectM.Sequencer.SequenceEditorObject
			Default Value: 
	Method: GetNodeType:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.NodeTypeEnum
		File Offset 0x000CA590
		Ram Offset 0x1800cb190
		Virtual Method Slot: 4

	Method: GetDebugName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04C2B7D0
		Ram Offset 0x184c2c3d0
		Virtual Method Slot: 6

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 65535
