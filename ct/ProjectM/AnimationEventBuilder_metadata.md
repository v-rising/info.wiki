Type: ProjectM.Sequencer.AnimationEventBuilder:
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

	Field: BlendInParameter
		Type: Stunlock.Sequencer.BlackboardParameterBuilder
		Offset in Defining Type: 0x68
		Has Default: False

	Field: BlendOutParameter
		Type: Stunlock.Sequencer.BlackboardParameterBuilder
		Offset in Defining Type: 0x80
		Has Default: False

	Field: BlendOutIfRunningParameter
		Type: Stunlock.Sequencer.BlackboardParameterBuilder
		Offset in Defining Type: 0x98
		Has Default: False

	Field: ExitIfRunningParameter
		Type: Stunlock.Sequencer.BlackboardParameterBuilder
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: AnimationName
		Type: System.String
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: AnimationType
		Type: ProjectM.AnimationTypeEnum
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: AnimationScaleMode
		Type: ProjectM.AnimationScaleModeEnum
		Offset in Defining Type: 0xD4
		Has Default: False

	Field: CanPlayMultipleTimes
		Type: System.Boolean
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: UseChestAimIk
		Type: System.Boolean
		Offset in Defining Type: 0xD9
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022C8A80
		Ram Offset 0x1822c9c80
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
		File Offset 0x00DAC220
		Ram Offset 0x180dad420
		Virtual Method Slot: 4

	Method: GetDebugName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x022C8B10
		Ram Offset 0x1822c9d10
		Virtual Method Slot: 6

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 65535
