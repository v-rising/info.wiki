Type: Lidgren.Network.NetRandom:
	Base Class: 
		System.Random

	Interfaces:

	Static Field: Instance
		Type: Lidgren.Network.NetRandom
		Offset in Defining Type: 0x7517AF4
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03991C40
		Ram Offset 0x183992840
		Virtual Method Slot: 65535

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03991A20
		Ram Offset 0x183992620
		Virtual Method Slot: 9

		Parameter 0:
			Name: seed
			Type: System.UInt32
			Default Value: 
	Method: NextUInt32:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x03991AC0
		Ram Offset 0x1839926c0
		Virtual Method Slot: 10

	Method: Next:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03991B10
		Ram Offset 0x183992710
		Virtual Method Slot: 5

	Method: NextInt32:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03991AA0
		Ram Offset 0x1839926a0
		Virtual Method Slot: 65535

	Method: NextDouble:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x03991A70
		Ram Offset 0x183992670
		Virtual Method Slot: 8

	Method: Sample:
		Accessibility: Family
		Return Type: System.Double
		File Offset 0x03991A70
		Ram Offset 0x183992670
		Virtual Method Slot: 4

	Method: Next:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03991B60
		Ram Offset 0x183992760
		Virtual Method Slot: 7

		Parameter 0:
			Name: maxValue
			Type: System.Int32
			Default Value: 
	Method: Next:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03991B90
		Ram Offset 0x183992790
		Virtual Method Slot: 6

		Parameter 0:
			Name: minValue
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: maxValue
			Type: System.Int32
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03991BD0
		Ram Offset 0x1839927d0
		Virtual Method Slot: 65535
