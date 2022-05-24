Type: ProjectM.Sequencer.GraphNodeOutSocket:
	Base Class: 
		System.Object

	Interfaces:
		ProjectM.Sequencer.IGraphNodeSocket

	Field: _Guid
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _SocketType
		Type: Stunlock.Sequencer.BlackboardRegisterType
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Node
		Type: ProjectM.Sequencer.SequenceGraphNode
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_Guid:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 6

	Method: SetGuidOverride:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81A60
		Ram Offset 0x180c82c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.String
			Default Value: 
	Method: get_SocketType:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.BlackboardRegisterType
		File Offset 0x00CCBA00
		Ram Offset 0x180cccc00
		Virtual Method Slot: 4

	Method: set_SocketType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E10B80
		Ram Offset 0x180e11d80
		Virtual Method Slot: 5

		Parameter 0:
			Name: value
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
	Method: get_Node:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.SequenceGraphNode
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 7

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9AE00
		Ram Offset 0x181f9c000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceGraphNode
			Default Value: 