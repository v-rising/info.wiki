Type: Lidgren.Network.NetRandom:
	Base Class: 
		System.Random

	Interfaces:

	Static Field: Instance
		Type: Lidgren.Network.NetRandom
		Offset in Defining Type: 0x8922A
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050C80A0
		Ram Offset 0x1850c92a0
		Virtual Method Slot: 65535

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050C7E80
		Ram Offset 0x1850c9080
		Virtual Method Slot: 9

		Parameter 0:
			Name: seed
			Type: System.UInt32
			Default Value: 
	Method: NextUInt32:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x050C7F20
		Ram Offset 0x1850c9120
		Virtual Method Slot: 10

	Method: Next:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x050C7F70
		Ram Offset 0x1850c9170
		Virtual Method Slot: 5

	Method: NextInt32:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x050C7F00
		Ram Offset 0x1850c9100
		Virtual Method Slot: 65535

	Method: NextDouble:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x050C7ED0
		Ram Offset 0x1850c90d0
		Virtual Method Slot: 8

	Method: Sample:
		Accessibility: Family
		Return Type: System.Double
		File Offset 0x050C7ED0
		Ram Offset 0x1850c90d0
		Virtual Method Slot: 4

	Method: Next:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x050C7FC0
		Ram Offset 0x1850c91c0
		Virtual Method Slot: 7

		Parameter 0:
			Name: maxValue
			Type: System.Int32
			Default Value: 
	Method: Next:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x050C7FF0
		Ram Offset 0x1850c91f0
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
		File Offset 0x050C8030
		Ram Offset 0x1850c9230
		Virtual Method Slot: 65535
