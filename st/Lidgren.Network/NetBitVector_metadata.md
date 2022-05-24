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
		File Offset 0x0397D0F0
		Ram Offset 0x18397dcf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bitsCapacity
			Type: System.Int32
			Default Value: 
	Method: Count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x004BFA40
		Ram Offset 0x1804c0640
		Virtual Method Slot: 65535

	Method: Get:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0397CE80
		Ram Offset 0x18397da80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bitIndex
			Type: System.Int32
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0397CEE0
		Ram Offset 0x18397dae0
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
		File Offset 0x0397CE80
		Ram Offset 0x18397da80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: set_Bit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0397D160
		Ram Offset 0x18397dd60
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
		File Offset 0x0397CE40
		Ram Offset 0x18397da40
		Virtual Method Slot: 65535

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0397CFD0
		Ram Offset 0x18397dbd0
		Virtual Method Slot: 3
