Type: ProjectM.Sequencer.SocketNamesAttribute:
	Base Class: 
		System.Attribute

	Interfaces:

	Field: _SocketNames
		Type: System.Collections.Generic.List`1<System.String>
		Offset in Defining Type: 0x10
		Has Default: False

	Method: get_SocketNames:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.String>
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E27AD0
		Ram Offset 0x181e28cd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: socketNames
			Type: System.String[]
			Default Value: 
	Method: GetSocketName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01E27A40
		Ram Offset 0x181e28c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 