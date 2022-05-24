Type: ProjectM.Sequencer.SequenceEditorNode_AnimatorParameter:
	Base Class: 
		ProjectM.Sequencer.SequenceEditorNode_WithDuration

	Interfaces:

	Field: _Target
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _Importance
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _ParameterName
		Type: System.String
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _ParameterType
		Type: ProjectM.Sequencer.AnimatorParameterTypeEnum
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _ParameterFloat
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: _ParameterInt
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: _ParameterBool
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: _PreviewPrefab
		Type: ProjectM.Hybrid.HybridModelAnimationComponent
		Offset in Defining Type: 0x108
		Has Default: False

	Method: get_CurrentVersion:
		Accessibility: Family
		Return Type: System.Int32
		File Offset 0x00D123C0
		Ram Offset 0x180d135c0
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
	Method: get_Importance:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x03658F00
		Ram Offset 0x18365a100
		Virtual Method Slot: 65535

	Method: set_Importance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03658FD0
		Ram Offset 0x18365a1d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_ParameterName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C87A30
		Ram Offset 0x180c88c30
		Virtual Method Slot: 65535

	Method: set_ParameterName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C85D10
		Ram Offset 0x180c86f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ParameterType:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.AnimatorParameterTypeEnum
		File Offset 0x00E92E60
		Ram Offset 0x180e94060
		Virtual Method Slot: 65535

	Method: set_ParameterType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036591D0
		Ram Offset 0x18365a3d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.AnimatorParameterTypeEnum
			Default Value: 
	Method: get_ParameterFloat:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x03659130
		Ram Offset 0x18365a330
		Virtual Method Slot: 65535

	Method: set_ParameterFloat:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03659190
		Ram Offset 0x18365a390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_ParameterInt:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x03659150
		Ram Offset 0x18365a350
		Virtual Method Slot: 65535

	Method: set_ParameterInt:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036591B0
		Ram Offset 0x18365a3b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_ParameterBool:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x03659110
		Ram Offset 0x18365a310
		Virtual Method Slot: 65535

	Method: set_ParameterBool:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03659170
		Ram Offset 0x18365a370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_PreviewPrefab:
		Accessibility: Public
		Return Type: ProjectM.Hybrid.HybridModelAnimationComponent
		File Offset 0x00E22F80
		Ram Offset 0x180e24180
		Virtual Method Slot: 65535

	Method: set_PreviewPrefab:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E23100
		Ram Offset 0x180e24300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Hybrid.HybridModelAnimationComponent
			Default Value: 
	Method: get_IconClass:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x036590E0
		Ram Offset 0x18365a2e0
		Virtual Method Slot: 6

	Method: get_ExtendedName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03659050
		Ram Offset 0x18365a250
		Virtual Method Slot: 5

	Method: GetNodeStatus:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.NodeStatus
		File Offset 0x03659020
		Ram Offset 0x18365a220
		Virtual Method Slot: 10

	Method: GetDuration:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03658BA0
		Ram Offset 0x183659da0
		Virtual Method Slot: 8

	Method: OnVersionChanged:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 12

		Parameter 0:
			Name: previousVersion
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: newVersion
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03659040
		Ram Offset 0x18365a240
		Virtual Method Slot: 65535
