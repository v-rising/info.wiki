Type: Lidgren.Network.NetBitWriter:
	Base Class: 
		System.Object

	Interfaces:

	Method: ReadByte:
		Accessibility: Public
		Return Type: System.Byte
		File Offset 0x0397D170
		Ram Offset 0x18397dd70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromBuffer
			Type: System.Byte[]
			Default Value: 
		Parameter 1:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: readBitOffset
			Type: System.Int32
			Default Value: 
	Method: ReadBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0397D280
		Ram Offset 0x18397de80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromBuffer
			Type: System.Byte[]
			Default Value: 
		Parameter 1:
			Name: numberOfBytes
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: readBitOffset
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: destination
			Type: System.Byte[]
			Default Value: 
		Parameter 4:
			Name: destinationByteOffset
			Type: System.Int32
			Default Value: 
	Method: WriteByte:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0397D550
		Ram Offset 0x18397e150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Byte
			Default Value: 
		Parameter 1:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: destination
			Type: System.Byte[]
			Default Value: 
		Parameter 3:
			Name: destBitOffset
			Type: System.Int32
			Default Value: 
	Method: WriteBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0397D690
		Ram Offset 0x18397e290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Byte[]
			Default Value: 
		Parameter 1:
			Name: sourceByteOffset
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: numberOfBytes
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: destination
			Type: System.Byte[]
			Default Value: 
		Parameter 4:
			Name: destBitOffset
			Type: System.Int32
			Default Value: 
	Method: ReadUInt16:
		Accessibility: Public
		Return Type: System.UInt16
		File Offset 0x0397D3C0
		Ram Offset 0x18397dfc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromBuffer
			Type: System.Byte[]
			Default Value: 
		Parameter 1:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: readBitOffset
			Type: System.Int32
			Default Value: 
	Method: ReadUInt32:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x0397D450
		Ram Offset 0x18397e050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromBuffer
			Type: System.Byte[]
			Default Value: 
		Parameter 1:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: readBitOffset
			Type: System.Int32
			Default Value: 
	Method: WriteUInt16:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0397D830
		Ram Offset 0x18397e430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.UInt16
			Default Value: 
		Parameter 1:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: destination
			Type: System.Byte[]
			Default Value: 
		Parameter 3:
			Name: destinationBitOffset
			Type: System.Int32
			Default Value: 
	Method: WriteUInt32:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0397D8B0
		Ram Offset 0x18397e4b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: destination
			Type: System.Byte[]
			Default Value: 
		Parameter 3:
			Name: destinationBitOffset
			Type: System.Int32
			Default Value: 
	Method: WriteUInt64:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0397D980
		Ram Offset 0x18397e580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.UInt64
			Default Value: 
		Parameter 1:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: destination
			Type: System.Byte[]
			Default Value: 
		Parameter 3:
			Name: destinationBitOffset
			Type: System.Int32
			Default Value: 