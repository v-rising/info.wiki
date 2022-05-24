Type: ProjectM.Sequencer.VoiceEventBuilder:
	Base Class: 
		Stunlock.Sequencer.SequencerEventBuilder

	Interfaces:

	Static Field: _StudioManager
		Type: Stunlock.Fmod.StudioManager
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: _ProgrammerSoundCallback
		Type: FMOD.Studio.EVENT_CALLBACK
		Offset in Defining Type: 0x8
		Has Default: False

	Field: TargetParameter
		Type: Stunlock.Sequencer.BlackboardParameterBuilder
		Offset in Defining Type: 0x38
		Has Default: False

	Field: PositionParameter
		Type: Stunlock.Sequencer.BlackboardParameterBuilder
		Offset in Defining Type: 0x50
		Has Default: False

	Field: Parameters
		Type: ProjectM.Sequencer.SequenceSoundNodeParameter[]
		Offset in Defining Type: 0x68
		Has Default: False

	Field: StopMode
		Type: ProjectM.Audio.StudioEventStopModeEnum
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _EventInstance
		Type: FMOD.Studio.EventInstance
		Offset in Defining Type: 0x78
		Has Default: False

	Field: VoiceType
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x80
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027241F0
		Ram Offset 0x1827253f0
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
	Method: TryGetEventFromVoiceMapping:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02724BB0
		Ram Offset 0x182725db0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: voiceType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: voiceMapping
			Type: ProjectM.VoiceMapping
			Default Value: 
		Parameter 2:
			Name: eventGuid
			Type: Stunlock.Fmod.FmodEventGuid
			Default Value: 
		Parameter 3:
			Name: cueOnStop
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: forceStop
			Type: System.Boolean
			Default Value: 
	Method: ProgrammerSoundCallback:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02724720
		Ram Offset 0x182725920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: FMOD.Studio.EVENT_CALLBACK_TYPE
			Default Value: 
		Parameter 1:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: parameters
			Type: System.IntPtr
			Default Value: 
	Method: ERRCHECK:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02724240
		Ram Offset 0x182725440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: FMOD.RESULT
			Default Value: 
		Parameter 1:
			Name: sender
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: attachedLogData
			Type: System.Object
			Default Value: 
	Method: GetNodeType:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.NodeTypeEnum
		File Offset 0x00C747A0
		Ram Offset 0x180c759a0
		Virtual Method Slot: 4

	Method: GetDebugName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x027246B0
		Ram Offset 0x1827258b0
		Virtual Method Slot: 6

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02724D00
		Ram Offset 0x182725f00
		Virtual Method Slot: 65535
