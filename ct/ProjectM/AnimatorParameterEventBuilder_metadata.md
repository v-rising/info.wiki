Type: ProjectM.Sequencer.AnimatorParameterEventBuilder:
	Base Class: 
		Stunlock.Sequencer.SequencerEventBuilder

	Interfaces:

	Field: TargetParameter
		Type: Stunlock.Sequencer.BlackboardParameterBuilder
		Offset in Defining Type: 0x38
		Has Default: False

	Field: ImportanceParameter
		Type: Stunlock.Sequencer.BlackboardParameterBuilder
		Offset in Defining Type: 0x50
		Has Default: False

	Field: ParameterFloat
		Type: Stunlock.Sequencer.BlackboardParameterBuilder
		Offset in Defining Type: 0x68
		Has Default: False

	Field: ParameterInt
		Type: Stunlock.Sequencer.BlackboardParameterBuilder
		Offset in Defining Type: 0x80
		Has Default: False

	Field: ParameterBool
		Type: Stunlock.Sequencer.BlackboardParameterBuilder
		Offset in Defining Type: 0x98
		Has Default: False

	Field: ParameterName
		Type: System.String
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: ParameterType
		Type: ProjectM.Sequencer.AnimatorParameterTypeEnum
		Offset in Defining Type: 0xB8
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022C9110
		Ram Offset 0x1822ca310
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
		File Offset 0x00DAE1B0
		Ram Offset 0x180daf3b0
		Virtual Method Slot: 4

	Method: GetDebugName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x022C9190
		Ram Offset 0x1822ca390
		Virtual Method Slot: 6

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 65535
