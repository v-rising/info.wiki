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
		File Offset 0x0397CD10
		Ram Offset 0x18397d910
		Virtual Method Slot: 65535

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0397CC60
		Ram Offset 0x18397d860
		Virtual Method Slot: 9

		Parameter 0:
			Name: seed
			Type: System.UInt32
			Default Value: 
	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0397CC50
		Ram Offset 0x18397d850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: seed
			Type: System.UInt64
			Default Value: 
	Method: NextUInt32:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x0397CC70
		Ram Offset 0x18397d870
		Virtual Method Slot: 10

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0397CCB0
		Ram Offset 0x18397d8b0
		Virtual Method Slot: 65535
