Type: Lidgren.Network.NetBitVector:
	Base Class: 
		System.Object

	Interfaces:

	Field: m_capacity
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_data
		Type: System.Int32[]
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_numBitsSet
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B3560
		Ram Offset 0x1850b4760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bitsCapacity
			Type: System.Int32
			Default Value: 
	Method: Count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00D29A80
		Ram Offset 0x180d2ac80
		Virtual Method Slot: 65535

	Method: Get:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x050B32F0
		Ram Offset 0x1850b44f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bitIndex
			Type: System.Int32
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B3350
		Ram Offset 0x1850b4550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bitIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_Bit:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x050B32F0
		Ram Offset 0x1850b44f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: set_Bit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B35D0
		Ram Offset 0x1850b47d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Clear:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B32B0
		Ram Offset 0x1850b44b0
		Virtual Method Slot: 65535

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x050B3440
		Ram Offset 0x1850b4640
		Virtual Method Slot: 3
