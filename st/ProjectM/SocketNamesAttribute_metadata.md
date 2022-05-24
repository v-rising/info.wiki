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
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047E1EC0
		Ram Offset 0x1847e2ac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: socketNames
			Type: System.String[]
			Default Value: 
	Method: GetSocketName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x047E1E30
		Ram Offset 0x1847e2a30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 