Type: Lidgren.Network.MWCRandom:
	Base Class: 
		Lidgren.Network.NetRandom

	Interfaces:

	Static Field: Instance
		Type: Lidgren.Network.MWCRandom
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_w
		Type: System.UInt32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_z
		Type: System.UInt32
		Offset in Defining Type: 0x24
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B3180
		Ram Offset 0x1850b4380
		Virtual Method Slot: 65535

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B30D0
		Ram Offset 0x1850b42d0
		Virtual Method Slot: 9

		Parameter 0:
			Name: seed
			Type: System.UInt32
			Default Value: 
	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B30C0
		Ram Offset 0x1850b42c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: seed
			Type: System.UInt64
			Default Value: 
	Method: NextUInt32:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x050B30E0
		Ram Offset 0x1850b42e0
		Virtual Method Slot: 10

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050B3120
		Ram Offset 0x1850b4320
		Virtual Method Slot: 65535
