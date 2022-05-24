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
		File Offset 0x0452EF10
		Ram Offset 0x18452fb10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
	Method: Hash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0452F020
		Ram Offset 0x18452fc20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: stream
			Type: System.IO.Stream
			Default Value: 
	Method: rotl32:
		Accessibility: Private
		Return Type: System.UInt32
		File Offset 0x02599E30
		Ram Offset 0x18259aa30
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
		File Offset 0x02599E00
		Ram Offset 0x18259aa00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: h
			Type: System.UInt32
			Default Value: 