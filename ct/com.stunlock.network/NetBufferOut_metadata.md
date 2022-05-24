Type: Stunlock.Network.NetBufferOut:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: m_data
		Type: Unity.Collections.NativeArray`1<System.Byte>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_sourceList
		Type: Unity.Collections.NativeList`1<System.Byte>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_bitLength
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_Data:
		Accessibility: Public
		Return Type: Unity.Collections.NativeArray`1<System.Byte>
		File Offset 0x00D0EBC0
		Ram Offset 0x180d0fdc0
		Virtual Method Slot: 65535

	Method: get_LengthBytes:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x05E53ED0
		Ram Offset 0x185e550d0
		Virtual Method Slot: 65535

	Method: get_LengthBits:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00D29A80
		Ram Offset 0x180d2ac80
		Virtual Method Slot: 65535

	Method: set_LengthBits:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D7A390
		Ram Offset 0x180d7b590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: BufferOverflowCheck:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05E52BB0
		Ram Offset 0x185e53db0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E53E20
		Ram Offset 0x185e55020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffer
			Type: Unity.Collections.NativeArray`1<System.Byte>
			Default Value: 
		Parameter 1:
			Name: bitsOffset
			Type: System.Int32
			Default Value: 0
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E53CE0
		Ram Offset 0x185e54ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffer
			Type: Unity.Collections.NativeList`1<System.Byte>
			Default Value: 
		Parameter 1:
			Name: bitsOffset
			Type: System.Int32
			Default Value: 0
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E53BF0
		Ram Offset 0x185e54df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E538A0
		Ram Offset 0x185e54aa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Byte
			Default Value: 
	Method: WriteFixedString32:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E52F80
		Ram Offset 0x185e54180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: Unity.Collections.FixedString32
			Default Value: 
	Method: WriteFixedString64:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E53020
		Ram Offset 0x185e54220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: Unity.Collections.FixedString64
			Default Value: 
	Method: WriteFixedString128:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E52F30
		Ram Offset 0x185e54130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: Unity.Collections.FixedString128
			Default Value: 
	Method: WriteFixedString512:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E52FD0
		Ram Offset 0x185e541d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: Unity.Collections.FixedString512
			Default Value: 
	Method: WriteFixedString:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05E53070
		Ram Offset 0x185e54270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: firstByteInBuffer
			Type: System.Byte*
			Default Value: 
		Parameter 1:
			Name: utf8ByteCount
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: maxByteCount
			Type: System.Int32
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E53530
		Ram Offset 0x185e54730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: Unity.Collections.NativeArray`1<System.Byte>
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E53720
		Ram Offset 0x185e54920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.UInt16
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E53990
		Ram Offset 0x185e54b90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Int32
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E53990
		Ram Offset 0x185e54b90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.UInt32
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E53A60
		Ram Offset 0x185e54c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E53840
		Ram Offset 0x185e54a40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.UInt64
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E539F0
		Ram Offset 0x185e54bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.UInt64
			Default Value: 
		Parameter 1:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E53840
		Ram Offset 0x185e54a40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Int64
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E534D0
		Ram Offset 0x185e546d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Single
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E536C0
		Ram Offset 0x185e548c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Double
			Default Value: 
	Method: WriteVariableUInt32:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x05E53390
		Ram Offset 0x185e54590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: WriteVariableInt32:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x05E53370
		Ram Offset 0x185e54570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: WriteSignedSingle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E532E0
		Ram Offset 0x185e544e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: WriteRangedSingle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E53230
		Ram Offset 0x185e54430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: min
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: max
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: WriteRangedInteger:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x05E531A0
		Ram Offset 0x185e543a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: min
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: max
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E53AC0
		Ram Offset 0x185e54cc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: tempAllocator
			Type: Unity.Collections.Allocator
			Default Value: 2
	Method: WritePadBits:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E53180
		Ram Offset 0x185e54380
		Virtual Method Slot: 65535

	Method: WriteArray:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04007A10
		Ram Offset 0x184008c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: Unity.Collections.NativeArray`1<T>
			Default Value: 
	Method: WriteBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E52E70
		Ram Offset 0x185e54070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.Void*
			Default Value: 
		Parameter 1:
			Name: bytesToWrite
			Type: System.Int32
			Default Value: 
	Method: HashData:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x05E52D30
		Ram Offset 0x185e53f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: startByte
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: lengthBytes
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: seed
			Type: System.UInt32
			Default Value: 0