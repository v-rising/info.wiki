Type: Stunlock.Network.NetBitWriter:
	Base Class: 
		System.Object

	Interfaces:

	Method: ReadByte:
		Accessibility: Public
		Return Type: System.Byte
		File Offset 0x05E50470
		Ram Offset 0x185e51670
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
		File Offset 0x05E50510
		Ram Offset 0x185e51710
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
		File Offset 0x05E50630
		Ram Offset 0x185e51830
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
		File Offset 0x05E50D50
		Ram Offset 0x185e51f50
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
		File Offset 0x05E50E30
		Ram Offset 0x185e52030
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
		File Offset 0x05E50750
		Ram Offset 0x185e51950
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
		File Offset 0x05E50970
		Ram Offset 0x185e51b70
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
		File Offset 0x05E50F70
		Ram Offset 0x185e52170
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
		File Offset 0x05E51090
		Ram Offset 0x185e52290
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
		File Offset 0x05E513F0
		Ram Offset 0x185e525f0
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