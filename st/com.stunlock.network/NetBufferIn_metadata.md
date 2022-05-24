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
		File Offset 0x007047B0
		Ram Offset 0x1807053b0
		Virtual Method Slot: 65535

	Method: get_LengthBytes:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0450F250
		Ram Offset 0x18450fe50
		Virtual Method Slot: 65535

	Method: get_LengthBits:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x004C2320
		Ram Offset 0x1804c2f20
		Virtual Method Slot: 65535

	Method: get_Position:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0022CC70
		Ram Offset 0x18022d870
		Virtual Method Slot: 65535

	Method: set_Position:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DE1AF0
		Ram Offset 0x180de26f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_PositionInBytes:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0450F260
		Ram Offset 0x18450fe60
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0450F240
		Ram Offset 0x18450fe40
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
		File Offset 0x0450E270
		Ram Offset 0x18450ee70
		Virtual Method Slot: 65535

	Method: ReadByte:
		Accessibility: Public
		Return Type: System.Byte
		File Offset 0x0450E300
		Ram Offset 0x18450ef00
		Virtual Method Slot: 65535

	Method: ReadBytes:
		Accessibility: Public
		Return Type: Unity.Collections.NativeArray`1<System.Byte>
		File Offset 0x0450E610
		Ram Offset 0x18450f210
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
		File Offset 0x0450E3A0
		Ram Offset 0x18450efa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBytes
			Type: System.Int32
			Default Value: 
	Method: ReadBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0450E510
		Ram Offset 0x18450f110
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
		File Offset 0x0450E8B0
		Ram Offset 0x18450f4b0
		Virtual Method Slot: 65535

	Method: ReadFixedString64:
		Accessibility: Public
		Return Type: Unity.Collections.FixedString64
		File Offset 0x0450EA30
		Ram Offset 0x18450f630
		Virtual Method Slot: 65535

	Method: ReadFixedString128:
		Accessibility: Public
		Return Type: Unity.Collections.FixedString128
		File Offset 0x0450E7E0
		Ram Offset 0x18450f3e0
		Virtual Method Slot: 65535

	Method: ReadFixedString512:
		Accessibility: Public
		Return Type: Unity.Collections.FixedString512
		File Offset 0x0450E940
		Ram Offset 0x18450f540
		Virtual Method Slot: 65535

	Method: ReadFixedString:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0450EAE0
		Ram Offset 0x18450f6e0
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
		File Offset 0x0450EEE0
		Ram Offset 0x18450fae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tempAllocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: ReadBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0450E5B0
		Ram Offset 0x18450f1b0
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
		File Offset 0x0450F050
		Ram Offset 0x18450fc50
		Virtual Method Slot: 65535

	Method: ReadInt32:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0450EC00
		Ram Offset 0x18450f800
		Virtual Method Slot: 65535

	Method: ReadUInt32:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x0450EC00
		Ram Offset 0x18450f800
		Virtual Method Slot: 65535

	Method: ReadUInt32:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x0450F090
		Ram Offset 0x18450fc90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: ReadUInt64:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x0450EC40
		Ram Offset 0x18450f840
		Virtual Method Slot: 65535

	Method: ReadInt64:
		Accessibility: Public
		Return Type: System.Int64
		File Offset 0x0450EC40
		Ram Offset 0x18450f840
		Virtual Method Slot: 65535

	Method: ReadUInt64:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x0450F0E0
		Ram Offset 0x18450fce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: ReadFloat:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0450EBF0
		Ram Offset 0x18450f7f0
		Virtual Method Slot: 65535

	Method: ReadSingle:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0450EE60
		Ram Offset 0x18450fa60
		Virtual Method Slot: 65535

	Method: ReadDouble:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x0450E6E0
		Ram Offset 0x18450f2e0
		Virtual Method Slot: 65535

	Method: ReadVariableUInt32:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x0450F1E0
		Ram Offset 0x18450fde0
		Virtual Method Slot: 65535

	Method: ReadVariableInt32:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0450F170
		Ram Offset 0x18450fd70
		Virtual Method Slot: 65535

	Method: ReadSignedSingle:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0450EDE0
		Ram Offset 0x18450f9e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: ReadRangedSingle:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0450ED40
		Ram Offset 0x18450f940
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
		File Offset 0x0450ECD0
		Ram Offset 0x18450f8d0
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
		File Offset 0x0450ECC0
		Ram Offset 0x18450f8c0
		Virtual Method Slot: 65535

	Method: ReadArray:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028FA010
		Ram Offset 0x1828fac10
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
		File Offset 0x0450E130
		Ram Offset 0x18450ed30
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