Type: ProjectM.Sequencer.SequenceEditorNode_ZoomModifier:
	Base Class: 
		ProjectM.Sequencer.SequenceEditorNode

	Interfaces:

	Field: _Importance
		Type: System.Int32
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _Duration
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _Weight
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _MinZoomBonus
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _MaxZoomBonus
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _MinPitchBonus
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: _MaxPitchBonus
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: _CustomCameraTarget
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0x100
		Has Default: False

	Method: get_CurrentVersion:
		Accessibility: Family
		Return Type: System.Int32
		File Offset 0x000CA6D0
		Ram Offset 0x1800cb2d0
		Virtual Method Slot: 4

	Method: get_Duration:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB7360
		Ram Offset 0x184cb7f60
		Virtual Method Slot: 65535

	Method: set_Duration:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB73D0
		Ram Offset 0x184cb7fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_Weight:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB8EC0
		Ram Offset 0x184cb9ac0
		Virtual Method Slot: 65535

	Method: set_Weight:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB8F90
		Ram Offset 0x184cb9b90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_MinZoomBonus:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB8F50
		Ram Offset 0x184cb9b50
		Virtual Method Slot: 65535

	Method: set_MinZoomBonus:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB8FF0
		Ram Offset 0x184cb9bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_MaxZoomBonus:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04576F10
		Ram Offset 0x184577b10
		Virtual Method Slot: 65535

	Method: set_MaxZoomBonus:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04576F60
		Ram Offset 0x184577b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_MinPitchBonus:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB8F30
		Ram Offset 0x184cb9b30
		Virtual Method Slot: 65535

	Method: set_MinPitchBonus:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB8FD0
		Ram Offset 0x184cb9bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_MaxPitchBonus:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB8F10
		Ram Offset 0x184cb9b10
		Virtual Method Slot: 65535

	Method: set_MaxPitchBonus:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB8FB0
		Ram Offset 0x184cb9bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_CustomCameraTarget:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0446AE70
		Ram Offset 0x18446ba70
		Virtual Method Slot: 65535

	Method: set_CustomCameraTarget:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0446AEC0
		Ram Offset 0x18446bac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_IconClass:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CB9B80
		Ram Offset 0x184cba780
		Virtual Method Slot: 6

	Method: get_Importance:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x019EF5B0
		Ram Offset 0x1819f01b0
		Virtual Method Slot: 65535

	Method: set_Importance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x019EF5C0
		Ram Offset 0x1819f01c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: GetDuration:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x04CB9B70
		Ram Offset 0x184cba770
		Virtual Method Slot: 8

	Method: OnVersionChanged:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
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
		File Offset 0x04CB5920
		Ram Offset 0x184cb6520
		Virtual Method Slot: 65535
