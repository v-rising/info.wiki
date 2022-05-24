Type: ProjectM.Sequencer.SequenceEditorNode_FullscreenEffect:
	Base Class: 
		ProjectM.Sequencer.SequenceEditorNode_WithDuration

	Interfaces:

	Field: _ImportanceParameter
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _Target
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _Weight
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _FadeInTime
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: _FadeOutTime
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: _VolumeProfile
		Type: UnityEngine.Rendering.VolumeProfile
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: _FullscreenEffectType
		Type: ProjectM.Sequencer.FullscreenEffectTypeEnum
		Offset in Defining Type: 0x100
		Has Default: False

	Method: get_ImportanceParameter:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x03658F20
		Ram Offset 0x18365a120
		Virtual Method Slot: 65535

	Method: set_ImportanceParameter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03658FF0
		Ram Offset 0x18365a1f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_Target:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x03658F00
		Ram Offset 0x18365a100
		Virtual Method Slot: 65535

	Method: set_Target:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03658FD0
		Ram Offset 0x18365a1d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_Weight:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0365AF20
		Ram Offset 0x18365c120
		Virtual Method Slot: 65535

	Method: set_Weight:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365AF70
		Ram Offset 0x18365c170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_FadeInTime:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0365AE60
		Ram Offset 0x18365c060
		Virtual Method Slot: 65535

	Method: set_FadeInTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365AF40
		Ram Offset 0x18365c140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_FadeOutTime:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x03658D00
		Ram Offset 0x183659f00
		Virtual Method Slot: 65535

	Method: set_FadeOutTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03658F50
		Ram Offset 0x18365a150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_VolumeProfile:
		Accessibility: Public
		Return Type: UnityEngine.Rendering.VolumeProfile
		File Offset 0x00E22C50
		Ram Offset 0x180e23e50
		Virtual Method Slot: 65535

	Method: set_VolumeProfile:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E22FB0
		Ram Offset 0x180e241b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Rendering.VolumeProfile
			Default Value: 
	Method: get_FullscreenEffectType:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.FullscreenEffectTypeEnum
		File Offset 0x0365AE80
		Ram Offset 0x18365c080
		Virtual Method Slot: 65535

	Method: set_FullscreenEffectType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365AF60
		Ram Offset 0x18365c160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.FullscreenEffectTypeEnum
			Default Value: 
	Method: get_HasVolumeProfile:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0365AE90
		Ram Offset 0x18365c090
		Virtual Method Slot: 65535

	Method: get_IconClass:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0365AEF0
		Ram Offset 0x18365c0f0
		Virtual Method Slot: 6

	Method: get_ExtendedName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0365ADC0
		Ram Offset 0x18365bfc0
		Virtual Method Slot: 5

	Method: GetDuration:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03658BA0
		Ram Offset 0x183659da0
		Virtual Method Slot: 8

	Method: GetNodeStatus:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.NodeStatus
		File Offset 0x0365ACC0
		Ram Offset 0x18365bec0
		Virtual Method Slot: 10

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365AD10
		Ram Offset 0x18365bf10
		Virtual Method Slot: 65535
