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
		File Offset 0x00CC6090
		Ram Offset 0x180cc7290
		Virtual Method Slot: 4

	Method: get_Target:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0365AC00
		Ram Offset 0x18365be00
		Virtual Method Slot: 65535

	Method: get_Position:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0365BF60
		Ram Offset 0x18365d160
		Virtual Method Slot: 65535

	Method: get_VoiceOverType:
		Accessibility: Public
		Return Type: ProjectM.VoiceOverType
		File Offset 0x00C82570
		Ram Offset 0x180c83770
		Virtual Method Slot: 65535

	Method: get_ExtendedName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0365D350
		Ram Offset 0x18365e550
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
		File Offset 0x0365D290
		Ram Offset 0x18365e490
		Virtual Method Slot: 10

	Method: get_IconClass:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0365D460
		Ram Offset 0x18365e660
		Virtual Method Slot: 6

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
		File Offset 0x03659040
		Ram Offset 0x18365a240
		Virtual Method Slot: 65535
