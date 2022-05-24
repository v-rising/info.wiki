Type: ProjectM.Sequencer.SequenceEditorNode_Voice:
	Base Class: 
		ProjectM.Sequencer.SequenceEditorNode_WithDuration

	Interfaces:

	Field: _Duration
		Type: System.Single
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _VoiceOverType
		Type: ProjectM.VoiceOverType
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _Target
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _Position
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0xA8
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
		File Offset 0x04CB7340
		Ram Offset 0x184cb7f40
		Virtual Method Slot: 65535

	Method: get_Position:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0446EB80
		Ram Offset 0x18446f780
		Virtual Method Slot: 65535

	Method: get_VoiceOverType:
		Accessibility: Public
		Return Type: ProjectM.VoiceOverType
		File Offset 0x005DC520
		Ram Offset 0x1805dd120
		Virtual Method Slot: 65535

	Method: get_ExtendedName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CB9990
		Ram Offset 0x184cba590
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
		File Offset 0x04CB98D0
		Ram Offset 0x184cba4d0
		Virtual Method Slot: 10

	Method: get_IconClass:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CB9AA0
		Ram Offset 0x184cba6a0
		Virtual Method Slot: 6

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
		File Offset 0x04CB5780
		Ram Offset 0x184cb6380
		Virtual Method Slot: 65535
