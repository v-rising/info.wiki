Type: Stunlock.Network.NetBufferIn:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: m_data
		Type: Unity.Collections.NativeArray`1<System.Byte>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_bitLength
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_readPosition
		Type: System.Int32
		Offset in Defining Type: 0x14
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
		File Offset 0x05E52B90
		Ram Offset 0x185e53d90
		Virtual Method Slot: 65535

	Method: get_LengthBits:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C71E00
		Ram Offset 0x180c73000
		Virtual Method Slot: 65535

	Method: get_Position:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C71F00
		Ram Offset 0x180c73100
		Virtual Method Slot: 65535

	Method: set_Position:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DCC630
		Ram Offset 0x180dcd830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_PositionInBytes:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x05E52BA0
		Ram Offset 0x185e53da0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E52B80
		Ram Offset 0x185e53d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffer
			Type: Unity.Collections.NativeArray`1<System.Byte>
			Default Value: 
		Parameter 1:
			Name: bitsToRead
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: readPosition
			Type: System.Int32
			Default Value: 0
	Method: ReadBoolean:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05E51BB0
		Ram Offset 0x185e52db0
		Virtual Method Slot: 65535

	Method: ReadByte:
		Accessibility: Public
		Return Type: System.Byte
		File Offset 0x05E51C40
		Ram Offset 0x185e52e40
		Virtual Method Slot: 65535

	Method: ReadBytes:
		Accessibility: Public
		Return Type: Unity.Collections.NativeArray`1<System.Byte>
		File Offset 0x05E51F50
		Ram Offset 0x185e53150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBytes
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: ReadBytes:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x05E51CE0
		Ram Offset 0x185e52ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBytes
			Type: System.Int32
			Default Value: 
	Method: ReadBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E51E50
		Ram Offset 0x185e53050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.Void*
			Default Value: 
		Parameter 1:
			Name: bytesToRead
			Type: System.Int32
			Default Value: 
	Method: ReadFixedString32:
		Accessibility: Public
		Return Type: Unity.Collections.FixedString32
		File Offset 0x05E521F0
		Ram Offset 0x185e533f0
		Virtual Method Slot: 65535

	Method: ReadFixedString64:
		Accessibility: Public
		Return Type: Unity.Collections.FixedString64
		File Offset 0x05E52370
		Ram Offset 0x185e53570
		Virtual Method Slot: 65535

	Method: ReadFixedString128:
		Accessibility: Public
		Return Type: Unity.Collections.FixedString128
		File Offset 0x05E52120
		Ram Offset 0x185e53320
		Virtual Method Slot: 65535

	Method: ReadFixedString512:
		Accessibility: Public
		Return Type: Unity.Collections.FixedString512
		File Offset 0x05E52280
		Ram Offset 0x185e53480
		Virtual Method Slot: 65535

	Method: ReadFixedString:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05E52420
		Ram Offset 0x185e53620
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
	Method: ReadString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x05E52820
		Ram Offset 0x185e53a20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tempAllocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: ReadBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E51EF0
		Ram Offset 0x185e530f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: into
			Type: Unity.Collections.NativeArray`1<System.Byte>
			Default Value: 
		Parameter 1:
			Name: offset
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: numberOfBytes
			Type: System.Int32
			Default Value: 
	Method: ReadUInt16:
		Accessibility: Public
		Return Type: System.UInt16
		File Offset 0x05E52990
		Ram Offset 0x185e53b90
		Virtual Method Slot: 65535

	Method: ReadInt32:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x05E52540
		Ram Offset 0x185e53740
		Virtual Method Slot: 65535

	Method: ReadUInt32:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x05E52540
		Ram Offset 0x185e53740
		Virtual Method Slot: 65535

	Method: ReadUInt32:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x05E529D0
		Ram Offset 0x185e53bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: ReadUInt64:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x05E52580
		Ram Offset 0x185e53780
		Virtual Method Slot: 65535

	Method: ReadInt64:
		Accessibility: Public
		Return Type: System.Int64
		File Offset 0x05E52580
		Ram Offset 0x185e53780
		Virtual Method Slot: 65535

	Method: ReadUInt64:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x05E52A20
		Ram Offset 0x185e53c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: ReadFloat:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x05E52530
		Ram Offset 0x185e53730
		Virtual Method Slot: 65535

	Method: ReadSingle:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x05E527A0
		Ram Offset 0x185e539a0
		Virtual Method Slot: 65535

	Method: ReadDouble:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x05E52020
		Ram Offset 0x185e53220
		Virtual Method Slot: 65535

	Method: ReadVariableUInt32:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x05E52B20
		Ram Offset 0x185e53d20
		Virtual Method Slot: 65535

	Method: ReadVariableInt32:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x05E52AB0
		Ram Offset 0x185e53cb0
		Virtual Method Slot: 65535

	Method: ReadSignedSingle:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x05E52720
		Ram Offset 0x185e53920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: ReadRangedSingle:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x05E52680
		Ram Offset 0x185e53880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: min
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: max
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: ReadRangedInteger:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x05E52610
		Ram Offset 0x185e53810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: min
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: max
			Type: System.Int32
			Default Value: 
	Method: ReadPadBits:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E52600
		Ram Offset 0x185e53800
		Virtual Method Slot: 65535

	Method: ReadArray:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04007930
		Ram Offset 0x184008b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: elements
			Type: Unity.Collections.NativeArray`1<T>
			Default Value: 
		Parameter 1:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: HashData:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x05E51A70
		Ram Offset 0x185e52c70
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