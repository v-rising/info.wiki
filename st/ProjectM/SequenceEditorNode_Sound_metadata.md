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
		File Offset 0x000CA8F0
		Ram Offset 0x1800cb4f0
		Virtual Method Slot: 4

	Method: get_Target:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB5660
		Ram Offset 0x184cb6260
		Virtual Method Slot: 65535

	Method: set_Target:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB5730
		Ram Offset 0x184cb6330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_Position:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB5640
		Ram Offset 0x184cb6240
		Virtual Method Slot: 65535

	Method: set_Position:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB5710
		Ram Offset 0x184cb6310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_Event:
		Accessibility: Public
		Return Type: Stunlock.Fmod.FmodEvent
		File Offset 0x02748D20
		Ram Offset 0x182749920
		Virtual Method Slot: 65535

	Method: set_Event:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB97B0
		Ram Offset 0x184cba3b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Stunlock.Fmod.FmodEvent
			Default Value: 
	Method: get_SoundPlayMode:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.SoundPlayModeEnum
		File Offset 0x0010D6F0
		Ram Offset 0x18010e2f0
		Virtual Method Slot: 65535

	Method: set_SoundPlayMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023CCF90
		Ram Offset 0x1823cdb90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.SoundPlayModeEnum
			Default Value: 
	Method: get_Parameters:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceSoundNodeParameter>
		File Offset 0x01531650
		Ram Offset 0x181532250
		Virtual Method Slot: 65535

	Method: set_Parameters:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x019F3FC0
		Ram Offset 0x1819f4bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceSoundNodeParameter>
			Default Value: 
	Method: get_CueOnStop:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB8F30
		Ram Offset 0x184cb9b30
		Virtual Method Slot: 65535

	Method: set_CueOnStop:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB8FD0
		Ram Offset 0x184cb9bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_ForceStopOnDestroy:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB8F10
		Ram Offset 0x184cb9b10
		Virtual Method Slot: 65535

	Method: set_ForceStopOnDestroy:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB8FB0
		Ram Offset 0x184cb9bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_Volume:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0446AE70
		Ram Offset 0x18446ba70
		Virtual Method Slot: 65535

	Method: set_Volume:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0446AEC0
		Ram Offset 0x18446bac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_Pitch:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB8F70
		Ram Offset 0x184cb9b70
		Virtual Method Slot: 65535

	Method: set_Pitch:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB9010
		Ram Offset 0x184cb9c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_MinDistanceParameter:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB9790
		Ram Offset 0x184cba390
		Virtual Method Slot: 65535

	Method: set_MinDistanceParameter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB97F0
		Ram Offset 0x184cba3f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_MaxDistanceParameter:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB9770
		Ram Offset 0x184cba370
		Virtual Method Slot: 65535

	Method: set_MaxDistanceParameter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB97D0
		Ram Offset 0x184cba3d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_ExtendedName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CB9670
		Ram Offset 0x184cba270
		Virtual Method Slot: 5

	Method: get_IconClass:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CB9740
		Ram Offset 0x184cba340
		Virtual Method Slot: 6

	Method: GetDuration:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x04CB52E0
		Ram Offset 0x184cb5ee0
		Virtual Method Slot: 8

	Method: GetNodeStatus:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.NodeStatus
		File Offset 0x04CB93E0
		Ram Offset 0x184cb9fe0
		Virtual Method Slot: 10

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB9450
		Ram Offset 0x184cba050
		Virtual Method Slot: 65535
