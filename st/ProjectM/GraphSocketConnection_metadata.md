Type: ProjectM.Sequencer.GraphSocketConnection:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: _NodeGuid
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _SocketGuid
		Type: System.String
		Offset in Defining Type: 0x8
		Has Default: False

	Method: get_NodeGuid:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00704680
		Ram Offset 0x180705280
		Virtual Method Slot: 65535

	Method: get_SocketGuid:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00DB49C0
		Ram Offset 0x180db55c0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01EC4150
		Ram Offset 0x181ec4d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: socketGuid
			Type: System.String
			Default Value: 
	Method: get_IsEmpty:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0486FB20
		Ram Offset 0x184870720
		Virtual Method Slot: 65535

	Method: get_Empty:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.GraphSocketConnection
		File Offset 0x0486FAE0
		Ram Offset 0x1848706e0
		Virtual Method Slot: 65535

	Method: Is:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0486F810
		Ram Offset 0x184870410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: socketGuid
			Type: System.String
			Default Value: 
	Method: SocketIs:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0486F860
		Ram Offset 0x184870460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: socketGuid
			Type: System.String
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0486F870
		Ram Offset 0x184870470
		Virtual Method Slot: 3
