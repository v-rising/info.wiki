Type: ProjectM.MurMurHash3:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: seed
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 144

	Method: Hash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x05E72540
		Ram Offset 0x185e73740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
	Method: Hash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x05E72650
		Ram Offset 0x185e73850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: stream
			Type: System.IO.Stream
			Default Value: 
	Method: rotl32:
		Accessibility: Private
		Return Type: System.UInt32
		File Offset 0x03F43490
		Ram Offset 0x183f44690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: r
			Type: System.Byte
			Default Value: 
	Method: fmix:
		Accessibility: Private
		Return Type: System.UInt32
		File Offset 0x03F43460
		Ram Offset 0x183f44660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: h
			Type: System.UInt32
			Default Value: 