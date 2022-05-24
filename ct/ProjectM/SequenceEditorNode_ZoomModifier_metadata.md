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
		File Offset 0x00D123C0
		Ram Offset 0x180d135c0
		Virtual Method Slot: 4

	Method: get_Duration:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0365AC20
		Ram Offset 0x18365be20
		Virtual Method Slot: 65535

	Method: set_Duration:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365AC90
		Ram Offset 0x18365be90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_Weight:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0365C810
		Ram Offset 0x18365da10
		Virtual Method Slot: 65535

	Method: set_Weight:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365C930
		Ram Offset 0x18365db30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_MinZoomBonus:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0365C8D0
		Ram Offset 0x18365dad0
		Virtual Method Slot: 65535

	Method: set_MinZoomBonus:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365C9B0
		Ram Offset 0x18365dbb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_MaxZoomBonus:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0365C7F0
		Ram Offset 0x18365d9f0
		Virtual Method Slot: 65535

	Method: set_MaxZoomBonus:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365C910
		Ram Offset 0x18365db10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_MinPitchBonus:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0365C8A0
		Ram Offset 0x18365daa0
		Virtual Method Slot: 65535

	Method: set_MinPitchBonus:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365C990
		Ram Offset 0x18365db90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_MaxPitchBonus:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0365C880
		Ram Offset 0x18365da80
		Virtual Method Slot: 65535

	Method: set_MaxPitchBonus:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365C970
		Ram Offset 0x18365db70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_CustomCameraTarget:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0365C860
		Ram Offset 0x18365da60
		Virtual Method Slot: 65535

	Method: set_CustomCameraTarget:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365C950
		Ram Offset 0x18365db50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_IconClass:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0365D540
		Ram Offset 0x18365e740
		Virtual Method Slot: 6

	Method: get_Importance:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C82C30
		Ram Offset 0x180c83e30
		Virtual Method Slot: 65535

	Method: set_Importance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C82C70
		Ram Offset 0x180c83e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: GetDuration:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0365D530
		Ram Offset 0x18365e730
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
		File Offset 0x036591E0
		Ram Offset 0x18365a3e0
		Virtual Method Slot: 65535
