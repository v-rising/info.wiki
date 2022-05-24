Type: ProjectM.Sequencer.SoundEventBuilder:
	Base Class: 
		Stunlock.Sequencer.SequencerEventBuilder

	Interfaces:

	Field: PositionParameter
		Type: Stunlock.Sequencer.BlackboardParameterBuilder
		Offset in Defining Type: 0x38
		Has Default: False

	Field: CueOnStopParameter
		Type: Stunlock.Sequencer.BlackboardParameterBuilder
		Offset in Defining Type: 0x50
		Has Default: False

	Field: TargetParameter
		Type: Stunlock.Sequencer.BlackboardParameterBuilder
		Offset in Defining Type: 0x68
		Has Default: False

	Field: ForceStopParameter
		Type: Stunlock.Sequencer.BlackboardParameterBuilder
		Offset in Defining Type: 0x80
		Has Default: False

	Field: VolumeParameter
		Type: Stunlock.Sequencer.BlackboardParameterBuilder
		Offset in Defining Type: 0x98
		Has Default: False

	Field: PitchParameter
		Type: Stunlock.Sequencer.BlackboardParameterBuilder
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: MinDistanceParameter
		Type: Stunlock.Sequencer.BlackboardParameterBuilder
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: MaxDistanceParameter
		Type: Stunlock.Sequencer.BlackboardParameterBuilder
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: Event
		Type: Stunlock.Fmod.FmodEventGuid
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: SoundPlayMode
		Type: ProjectM.Sequencer.SoundPlayModeEnum
		Offset in Defining Type: 0x108
		Has Default: False

	Field: Parameters
		Type: ProjectM.Sequencer.SequenceSoundNodeParameter_Runtime[]
		Offset in Defining Type: 0x110
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E28560
		Ram Offset 0x181e29760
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
		File Offset 0x00CA7930
		Ram Offset 0x180ca8b30
		Virtual Method Slot: 4

	Method: GetDebugName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01E28690
		Ram Offset 0x181e29890
		Virtual Method Slot: 6

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 65535
