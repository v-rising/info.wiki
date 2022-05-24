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
		File Offset 0x00D94890
		Ram Offset 0x180d95a90
		Virtual Method Slot: 65535

	Method: get_SocketGuid:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00D2CE90
		Ram Offset 0x180d2e090
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D2BAA0
		Ram Offset 0x180d2cca0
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
		File Offset 0x01F9B1C0
		Ram Offset 0x181f9c3c0
		Virtual Method Slot: 65535

	Method: get_Empty:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.GraphSocketConnection
		File Offset 0x01F9B180
		Ram Offset 0x181f9c380
		Virtual Method Slot: 65535

	Method: Is:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01F9AEB0
		Ram Offset 0x181f9c0b0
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
		File Offset 0x01F9AF00
		Ram Offset 0x181f9c100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: socketGuid
			Type: System.String
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01F9AF10
		Ram Offset 0x181f9c110
		Virtual Method Slot: 3
