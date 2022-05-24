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
		File Offset 0x000CA6D0
		Ram Offset 0x1800cb2d0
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
	Method: get_Importance:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB5640
		Ram Offset 0x184cb6240
		Virtual Method Slot: 65535

	Method: set_Importance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB5710
		Ram Offset 0x184cb6310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_ParameterName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00CD07C0
		Ram Offset 0x180cd13c0
		Virtual Method Slot: 65535

	Method: set_ParameterName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018BB2D0
		Ram Offset 0x1818bbed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ParameterType:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.AnimatorParameterTypeEnum
		File Offset 0x02530C60
		Ram Offset 0x182531860
		Virtual Method Slot: 65535

	Method: set_ParameterType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB5910
		Ram Offset 0x184cb6510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.AnimatorParameterTypeEnum
			Default Value: 
	Method: get_ParameterFloat:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB5870
		Ram Offset 0x184cb6470
		Virtual Method Slot: 65535

	Method: set_ParameterFloat:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB58D0
		Ram Offset 0x184cb64d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_ParameterInt:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB5890
		Ram Offset 0x184cb6490
		Virtual Method Slot: 65535

	Method: set_ParameterInt:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB58F0
		Ram Offset 0x184cb64f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_ParameterBool:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB5850
		Ram Offset 0x184cb6450
		Virtual Method Slot: 65535

	Method: set_ParameterBool:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB58B0
		Ram Offset 0x184cb64b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_PreviewPrefab:
		Accessibility: Public
		Return Type: ProjectM.Hybrid.HybridModelAnimationComponent
		File Offset 0x01FC2820
		Ram Offset 0x181fc3420
		Virtual Method Slot: 65535

	Method: set_PreviewPrefab:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023CCFB0
		Ram Offset 0x1823cdbb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Hybrid.HybridModelAnimationComponent
			Default Value: 
	Method: get_IconClass:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CB5820
		Ram Offset 0x184cb6420
		Virtual Method Slot: 6

	Method: get_ExtendedName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CB5790
		Ram Offset 0x184cb6390
		Virtual Method Slot: 5

	Method: GetNodeStatus:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.NodeStatus
		File Offset 0x04CB5760
		Ram Offset 0x184cb6360
		Virtual Method Slot: 10

	Method: GetDuration:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x04CB52E0
		Ram Offset 0x184cb5ee0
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
		File Offset 0x04CB5780
		Ram Offset 0x184cb6380
		Virtual Method Slot: 65535
