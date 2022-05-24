Type: Lidgren.Network.NetBitWriter:
	Base Class: 
		System.Object

	Interfaces:

	Method: ReadByte:
		Accessibility: Public
		Return Type: System.Byte
		File Offset 0x050B35E0
		Ram Offset 0x1850b47e0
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
		File Offset 0x050B36F0
		Ram Offset 0x1850b48f0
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
		File Offset 0x050B39C0
		Ram Offset 0x1850b4bc0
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
		File Offset 0x050B3B00
		Ram Offset 0x1850b4d00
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
		File Offset 0x050B3830
		Ram Offset 0x1850b4a30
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
		File Offset 0x050B38C0
		Ram Offset 0x1850b4ac0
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
		File Offset 0x050B3CA0
		Ram Offset 0x1850b4ea0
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
		File Offset 0x050B3D20
		Ram Offset 0x1850b4f20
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
		File Offset 0x050B3DF0
		Ram Offset 0x1850b4ff0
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