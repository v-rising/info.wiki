Type: ProjectM.Sequencer.SequenceEditorNode_Sound:
	Base Class: 
		ProjectM.Sequencer.SequenceEditorNode_WithDuration

	Interfaces:

	Field: _Target
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _Position
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _Event
		Type: Stunlock.Fmod.FmodEvent
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _SoundPlayMode
		Type: ProjectM.Sequencer.SoundPlayModeEnum
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: _Parameters
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceSoundNodeParameter>
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: _CueOnStopParameter
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: _ForceStopOnDestroyParameter
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: _VolumeParameter
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0x100
		Has Default: False

	Field: _PitchParameter
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0x118
		Has Default: False

	Field: _MinDistanceParameter
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0x130
		Has Default: False

	Field: _MaxDistanceParameter
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0x148
		Has Default: False

	Method: get_CurrentVersion:
		Accessibility: Family
		Return Type: System.Int32
		File Offset 0x00CC6090
		Ram Offset 0x180cc7290
		Virtual Method Slot: 4

	Method: get_Target:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x03658F20
		Ram Offset 0x18365a120
		Virtual Method Slot: 65535

	Method: set_Target:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03658FF0
		Ram Offset 0x18365a1f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_Position:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x03658F00
		Ram Offset 0x18365a100
		Virtual Method Slot: 65535

	Method: set_Position:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03658FD0
		Ram Offset 0x18365a1d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_Event:
		Accessibility: Public
		Return Type: Stunlock.Fmod.FmodEvent
		File Offset 0x029DF8B0
		Ram Offset 0x1829e0ab0
		Virtual Method Slot: 65535

	Method: set_Event:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365D170
		Ram Offset 0x18365e370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Stunlock.Fmod.FmodEvent
			Default Value: 
	Method: get_SoundPlayMode:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.SoundPlayModeEnum
		File Offset 0x00E22F60
		Ram Offset 0x180e24160
		Virtual Method Slot: 65535

	Method: set_SoundPlayMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E230E0
		Ram Offset 0x180e242e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.SoundPlayModeEnum
			Default Value: 
	Method: get_Parameters:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceSoundNodeParameter>
		File Offset 0x00C87A20
		Ram Offset 0x180c88c20
		Virtual Method Slot: 65535

	Method: set_Parameters:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C87760
		Ram Offset 0x180c88960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceSoundNodeParameter>
			Default Value: 
	Method: get_CueOnStop:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0365C8A0
		Ram Offset 0x18365daa0
		Virtual Method Slot: 65535

	Method: set_CueOnStop:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365C990
		Ram Offset 0x18365db90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_ForceStopOnDestroy:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0365C880
		Ram Offset 0x18365da80
		Virtual Method Slot: 65535

	Method: set_ForceStopOnDestroy:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365C970
		Ram Offset 0x18365db70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_Volume:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0365C860
		Ram Offset 0x18365da60
		Virtual Method Slot: 65535

	Method: set_Volume:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365C950
		Ram Offset 0x18365db50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_Pitch:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0365C8F0
		Ram Offset 0x18365daf0
		Virtual Method Slot: 65535

	Method: set_Pitch:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365C9D0
		Ram Offset 0x18365dbd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_MinDistanceParameter:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0365D150
		Ram Offset 0x18365e350
		Virtual Method Slot: 65535

	Method: set_MinDistanceParameter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365D1B0
		Ram Offset 0x18365e3b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_MaxDistanceParameter:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0365D130
		Ram Offset 0x18365e330
		Virtual Method Slot: 65535

	Method: set_MaxDistanceParameter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365D190
		Ram Offset 0x18365e390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_ExtendedName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0365D030
		Ram Offset 0x18365e230
		Virtual Method Slot: 5

	Method: get_IconClass:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0365D100
		Ram Offset 0x18365e300
		Virtual Method Slot: 6

	Method: GetDuration:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03658BA0
		Ram Offset 0x183659da0
		Virtual Method Slot: 8

	Method: GetNodeStatus:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.NodeStatus
		File Offset 0x0365CDA0
		Ram Offset 0x18365dfa0
		Virtual Method Slot: 10

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365CE10
		Ram Offset 0x18365e010
		Virtual Method Slot: 65535
