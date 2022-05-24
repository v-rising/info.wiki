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
		File Offset 0x04CB5660
		Ram Offset 0x184cb6260
		Virtual Method Slot: 65535

	Method: set_ImportanceParameter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB5730
		Ram Offset 0x184cb6330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_Target:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB5640
		Ram Offset 0x184cb6240
		Virtual Method Slot: 65535

	Method: set_Target:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB5710
		Ram Offset 0x184cb6310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_Weight:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB7640
		Ram Offset 0x184cb8240
		Virtual Method Slot: 65535

	Method: set_Weight:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB7690
		Ram Offset 0x184cb8290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_FadeInTime:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB7590
		Ram Offset 0x184cb8190
		Virtual Method Slot: 65535

	Method: set_FadeInTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB7660
		Ram Offset 0x184cb8260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_FadeOutTime:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB5440
		Ram Offset 0x184cb6040
		Virtual Method Slot: 65535

	Method: set_FadeOutTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB5690
		Ram Offset 0x184cb6290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_VolumeProfile:
		Accessibility: Public
		Return Type: UnityEngine.Rendering.VolumeProfile
		File Offset 0x018BD370
		Ram Offset 0x1818bdf70
		Virtual Method Slot: 65535

	Method: set_VolumeProfile:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023CCE60
		Ram Offset 0x1823cda60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Rendering.VolumeProfile
			Default Value: 
	Method: get_FullscreenEffectType:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.FullscreenEffectTypeEnum
		File Offset 0x02D20560
		Ram Offset 0x182d21160
		Virtual Method Slot: 65535

	Method: set_FullscreenEffectType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB7680
		Ram Offset 0x184cb8280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.FullscreenEffectTypeEnum
			Default Value: 
	Method: get_HasVolumeProfile:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04CB75B0
		Ram Offset 0x184cb81b0
		Virtual Method Slot: 65535

	Method: get_IconClass:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CB7610
		Ram Offset 0x184cb8210
		Virtual Method Slot: 6

	Method: get_ExtendedName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CB74F0
		Ram Offset 0x184cb80f0
		Virtual Method Slot: 5

	Method: GetDuration:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x04CB52E0
		Ram Offset 0x184cb5ee0
		Virtual Method Slot: 8

	Method: GetNodeStatus:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.NodeStatus
		File Offset 0x04CB73F0
		Ram Offset 0x184cb7ff0
		Virtual Method Slot: 10

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB7440
		Ram Offset 0x184cb8040
		Virtual Method Slot: 65535
