Type: Stunlock.Network.NetBitWriter:
	Base Class: 
		System.Object

	Interfaces:

	Method: ReadByte:
		Accessibility: Public
		Return Type: System.Byte
		File Offset 0x0450CB30
		Ram Offset 0x18450d730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromBuffer
			Type: Unity.Collections.NativeArray`1<System.Byte>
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
		File Offset 0x0450CBD0
		Ram Offset 0x18450d7d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromBuffer
			Type: Unity.Collections.NativeArray`1<System.Byte>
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
			Type: Unity.Collections.NativeArray`1<System.Byte>
			Default Value: 
		Parameter 4:
			Name: destinationByteOffset
			Type: System.Int32
			Default Value: 
	Method: ReadBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0450CCF0
		Ram Offset 0x18450d8f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromBuffer
			Type: Unity.Collections.NativeArray`1<System.Byte>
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
		File Offset 0x0450D410
		Ram Offset 0x18450e010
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
			Type: Unity.Collections.NativeArray`1<System.Byte>
			Default Value: 
		Parameter 3:
			Name: destBitOffset
			Type: System.Int32
			Default Value: 
	Method: WriteBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0450D4F0
		Ram Offset 0x18450e0f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: Unity.Collections.NativeArray`1<System.Byte>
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
			Type: Unity.Collections.NativeArray`1<System.Byte>
			Default Value: 
		Parameter 4:
			Name: destBitOffset
			Type: System.Int32
			Default Value: 
	Method: ReadUInt16:
		Accessibility: Public
		Return Type: System.UInt16
		File Offset 0x0450CE10
		Ram Offset 0x18450da10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromBuffer
			Type: Unity.Collections.NativeArray`1<System.Byte>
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
		File Offset 0x0450D030
		Ram Offset 0x18450dc30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromBuffer
			Type: Unity.Collections.NativeArray`1<System.Byte>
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
		File Offset 0x0450D630
		Ram Offset 0x18450e230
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
			Type: Unity.Collections.NativeArray`1<System.Byte>
			Default Value: 
		Parameter 3:
			Name: destinationBitOffset
			Type: System.Int32
			Default Value: 
	Method: WriteUInt32:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0450D750
		Ram Offset 0x18450e350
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
			Type: Unity.Collections.NativeArray`1<System.Byte>
			Default Value: 
		Parameter 3:
			Name: destinationBitOffset
			Type: System.Int32
			Default Value: 
	Method: WriteUInt64:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0450DAB0
		Ram Offset 0x18450e6b0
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
			Type: Unity.Collections.NativeArray`1<System.Byte>
			Default Value: 
		Parameter 3:
			Name: destinationBitOffset
			Type: System.Int32
			Default Value: 