Type: ProjectM.Sequencer.SequenceEditorNode_ScreenShake:
	Base Class: 
		ProjectM.Sequencer.SequenceEditorNode_WithDuration

	Interfaces:

	Field: _Duration
		Type: System.Single
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _Force
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _SideForce
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _Direction
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _Position
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: _MinRange
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: _MaxRange
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0x100
		Has Default: False

	Field: _Target
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0x118
		Has Default: False

	Field: _ScreenShakeSettings
		Type: ScreenShakeComponent
		Offset in Defining Type: 0x130
		Has Default: False

	Field: _ShakeSpace
		Type: ProjectM.ScreenShakeSpaceEnum
		Offset in Defining Type: 0x138
		Has Default: False

	Method: get_CurrentVersion:
		Accessibility: Family
		Return Type: System.Int32
		File Offset 0x00D123C0
		Ram Offset 0x180d135c0
		Virtual Method Slot: 4

	Method: get_Force:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0365C810
		Ram Offset 0x18365da10
		Virtual Method Slot: 65535

	Method: set_Force:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365C930
		Ram Offset 0x18365db30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_SideForce:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0365C8D0
		Ram Offset 0x18365dad0
		Virtual Method Slot: 65535

	Method: set_SideForce:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365C9B0
		Ram Offset 0x18365dbb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_Direction:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0365C7F0
		Ram Offset 0x18365d9f0
		Virtual Method Slot: 65535

	Method: set_Direction:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365C910
		Ram Offset 0x18365db10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_Position:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0365C8A0
		Ram Offset 0x18365daa0
		Virtual Method Slot: 65535

	Method: set_Position:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365C990
		Ram Offset 0x18365db90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_MinRange:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0365C880
		Ram Offset 0x18365da80
		Virtual Method Slot: 65535

	Method: set_MinRange:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365C970
		Ram Offset 0x18365db70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_MaxRange:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0365C860
		Ram Offset 0x18365da60
		Virtual Method Slot: 65535

	Method: set_MaxRange:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365C950
		Ram Offset 0x18365db50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_Target:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0365C8F0
		Ram Offset 0x18365daf0
		Virtual Method Slot: 65535

	Method: set_Target:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365C9D0
		Ram Offset 0x18365dbd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_ScreenShakeSettings:
		Accessibility: Public
		Return Type: ScreenShakeComponent
		File Offset 0x02551050
		Ram Offset 0x182552250
		Virtual Method Slot: 65535

	Method: set_ScreenShakeSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FEE660
		Ram Offset 0x180fef860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ScreenShakeComponent
			Default Value: 
	Method: get_ShakeSpace:
		Accessibility: Public
		Return Type: ProjectM.ScreenShakeSpaceEnum
		File Offset 0x0365C8C0
		Ram Offset 0x18365dac0
		Virtual Method Slot: 65535

	Method: set_ShakeSpace:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02744000
		Ram Offset 0x182745200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.ScreenShakeSpaceEnum
			Default Value: 
	Method: get_IconClass:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0365C830
		Ram Offset 0x18365da30
		Virtual Method Slot: 6

	Method: GetDuration:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03658BA0
		Ram Offset 0x183659da0
		Virtual Method Slot: 8

	Method: OnVersionChanged:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0365B6F0
		Ram Offset 0x18365c8f0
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
		File Offset 0x0365C6A0
		Ram Offset 0x18365d8a0
		Virtual Method Slot: 65535
