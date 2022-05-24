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
		File Offset 0x007047B0
		Ram Offset 0x1807053b0
		Virtual Method Slot: 65535

	Method: get_LengthBytes:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04510590
		Ram Offset 0x184511190
		Virtual Method Slot: 65535

	Method: get_LengthBits:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x004BFA40
		Ram Offset 0x1804c0640
		Virtual Method Slot: 65535

	Method: set_LengthBits:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D7E250
		Ram Offset 0x180d7ee50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: BufferOverflowCheck:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0450F270
		Ram Offset 0x18450fe70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x045104E0
		Ram Offset 0x1845110e0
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
		File Offset 0x045103A0
		Ram Offset 0x184510fa0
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
		File Offset 0x045102B0
		Ram Offset 0x184510eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0450FF60
		Ram Offset 0x184510b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Byte
			Default Value: 
	Method: WriteFixedString32:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0450F640
		Ram Offset 0x184510240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: Unity.Collections.FixedString32
			Default Value: 
	Method: WriteFixedString64:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0450F6E0
		Ram Offset 0x1845102e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: Unity.Collections.FixedString64
			Default Value: 
	Method: WriteFixedString128:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0450F5F0
		Ram Offset 0x1845101f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: Unity.Collections.FixedString128
			Default Value: 
	Method: WriteFixedString512:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0450F690
		Ram Offset 0x184510290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: Unity.Collections.FixedString512
			Default Value: 
	Method: WriteFixedString:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0450F730
		Ram Offset 0x184510330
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
		File Offset 0x0450FBF0
		Ram Offset 0x1845107f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: Unity.Collections.NativeArray`1<System.Byte>
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0450FDE0
		Ram Offset 0x1845109e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.UInt16
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04510050
		Ram Offset 0x184510c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Int32
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04510050
		Ram Offset 0x184510c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.UInt32
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04510120
		Ram Offset 0x184510d20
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
		File Offset 0x0450FF00
		Ram Offset 0x184510b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.UInt64
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x045100B0
		Ram Offset 0x184510cb0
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
		File Offset 0x0450FF00
		Ram Offset 0x184510b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Int64
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0450FB90
		Ram Offset 0x184510790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Single
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0450FD80
		Ram Offset 0x184510980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Double
			Default Value: 
	Method: WriteVariableUInt32:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0450FA50
		Ram Offset 0x184510650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: WriteVariableInt32:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0450FA30
		Ram Offset 0x184510630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: WriteSignedSingle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0450F9A0
		Ram Offset 0x1845105a0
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
		File Offset 0x0450F8F0
		Ram Offset 0x1845104f0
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
		File Offset 0x0450F860
		Ram Offset 0x184510460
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
		File Offset 0x04510180
		Ram Offset 0x184510d80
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
		File Offset 0x0450F840
		Ram Offset 0x184510440
		Virtual Method Slot: 65535

	Method: WriteArray:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028FA0F0
		Ram Offset 0x1828facf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: Unity.Collections.NativeArray`1<T>
			Default Value: 
	Method: WriteBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0450F530
		Ram Offset 0x184510130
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
		File Offset 0x0450F3F0
		Ram Offset 0x18450fff0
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