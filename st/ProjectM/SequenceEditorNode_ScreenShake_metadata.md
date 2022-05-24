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
		File Offset 0x000CA6D0
		Ram Offset 0x1800cb2d0
		Virtual Method Slot: 4

	Method: get_Force:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB8EC0
		Ram Offset 0x184cb9ac0
		Virtual Method Slot: 65535

	Method: set_Force:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB8F90
		Ram Offset 0x184cb9b90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_SideForce:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB8F50
		Ram Offset 0x184cb9b50
		Virtual Method Slot: 65535

	Method: set_SideForce:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB8FF0
		Ram Offset 0x184cb9bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_Direction:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04576F10
		Ram Offset 0x184577b10
		Virtual Method Slot: 65535

	Method: set_Direction:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04576F60
		Ram Offset 0x184577b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_Position:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB8F30
		Ram Offset 0x184cb9b30
		Virtual Method Slot: 65535

	Method: set_Position:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB8FD0
		Ram Offset 0x184cb9bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_MinRange:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB8F10
		Ram Offset 0x184cb9b10
		Virtual Method Slot: 65535

	Method: set_MinRange:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB8FB0
		Ram Offset 0x184cb9bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_MaxRange:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0446AE70
		Ram Offset 0x18446ba70
		Virtual Method Slot: 65535

	Method: set_MaxRange:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0446AEC0
		Ram Offset 0x18446bac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_Target:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB8F70
		Ram Offset 0x184cb9b70
		Virtual Method Slot: 65535

	Method: set_Target:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB9010
		Ram Offset 0x184cb9c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_ScreenShakeSettings:
		Accessibility: Public
		Return Type: ScreenShakeComponent
		File Offset 0x00D79D20
		Ram Offset 0x180d7a920
		Virtual Method Slot: 65535

	Method: set_ScreenShakeSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D7A120
		Ram Offset 0x180d7ad20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ScreenShakeComponent
			Default Value: 
	Method: get_ShakeSpace:
		Accessibility: Public
		Return Type: ProjectM.ScreenShakeSpaceEnum
		File Offset 0x02C1E210
		Ram Offset 0x182c1ee10
		Virtual Method Slot: 65535

	Method: set_ShakeSpace:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F1D240
		Ram Offset 0x180f1de40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.ScreenShakeSpaceEnum
			Default Value: 
	Method: get_IconClass:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CB8EE0
		Ram Offset 0x184cb9ae0
		Virtual Method Slot: 6

	Method: GetDuration:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x04CB52E0
		Ram Offset 0x184cb5ee0
		Virtual Method Slot: 8

	Method: OnVersionChanged:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04CB7E10
		Ram Offset 0x184cb8a10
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
		File Offset 0x04CB8D70
		Ram Offset 0x184cb9970
		Virtual Method Slot: 65535
