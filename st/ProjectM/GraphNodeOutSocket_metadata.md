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
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 6

	Method: SetGuidOverride:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x006664C0
		Ram Offset 0x1806670c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.String
			Default Value: 
	Method: get_SocketType:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.BlackboardRegisterType
		File Offset 0x005DA200
		Ram Offset 0x1805dae00
		Virtual Method Slot: 4

	Method: set_SocketType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005DA210
		Ram Offset 0x1805dae10
		Virtual Method Slot: 5

		Parameter 0:
			Name: value
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
	Method: get_Node:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.SequenceGraphNode
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 7

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0486F760
		Ram Offset 0x184870360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceGraphNode
			Default Value: 