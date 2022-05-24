Type: Lidgren.Network.NetBuffer:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: c_readOverflowError
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: Trying to read past the buffer size - likely caused by mismatching Write/Reads, different size or order.

	Static Field: c_bufferSize
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 64

	Static Field: s_buffer
		Type: System.Object
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: c_overAllocateAmount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: s_readMethods
		Type: System.Collections.Generic.Dictionary`2<System.Type,System.Reflection.MethodInfo>
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: s_writeMethods
		Type: System.Collections.Generic.Dictionary`2<System.Type,System.Reflection.MethodInfo>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_data
		Type: System.Byte[]
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_bitLength
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_readPosition
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Method: PeekDataBuffer:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535

	Method: PeekBoolean:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0397DC30
		Ram Offset 0x18397e830
		Virtual Method Slot: 65535

	Method: PeekByte:
		Accessibility: Public
		Return Type: System.Byte
		File Offset 0x0397DC60
		Ram Offset 0x18397e860
		Virtual Method Slot: 65535

	Method: PeekSByte:
		Accessibility: Public
		Return Type: System.SByte
		File Offset 0x0397DC60
		Ram Offset 0x18397e860
		Virtual Method Slot: 65535

	Method: PeekByte:
		Accessibility: Public
		Return Type: System.Byte
		File Offset 0x0397DC80
		Ram Offset 0x18397e880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: PeekBytes:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x0397DC90
		Ram Offset 0x18397e890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBytes
			Type: System.Int32
			Default Value: 
	Method: PeekBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0397DD10
		Ram Offset 0x18397e910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: into
			Type: System.Byte[]
			Default Value: 
		Parameter 1:
			Name: offset
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: numberOfBytes
			Type: System.Int32
			Default Value: 
	Method: PeekInt16:
		Accessibility: Public
		Return Type: System.Int16
		File Offset 0x0397DF30
		Ram Offset 0x18397eb30
		Virtual Method Slot: 65535

	Method: PeekUInt16:
		Accessibility: Public
		Return Type: System.UInt16
		File Offset 0x0397DF30
		Ram Offset 0x18397eb30
		Virtual Method Slot: 65535

	Method: PeekInt32:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0397DF90
		Ram Offset 0x18397eb90
		Virtual Method Slot: 65535

	Method: PeekInt32:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0397DFB0
		Ram Offset 0x18397ebb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: PeekUInt32:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x0397DF90
		Ram Offset 0x18397eb90
		Virtual Method Slot: 65535

	Method: PeekUInt32:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x0397E290
		Ram Offset 0x18397ee90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: PeekUInt64:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x0397E090
		Ram Offset 0x18397ec90
		Virtual Method Slot: 65535

	Method: PeekInt64:
		Accessibility: Public
		Return Type: System.Int64
		File Offset 0x0397E090
		Ram Offset 0x18397ec90
		Virtual Method Slot: 65535

	Method: PeekUInt64:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x0397E010
		Ram Offset 0x18397ec10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: PeekInt64:
		Accessibility: Public
		Return Type: System.Int64
		File Offset 0x0397E010
		Ram Offset 0x18397ec10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: PeekFloat:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0397DE40
		Ram Offset 0x18397ea40
		Virtual Method Slot: 65535

	Method: PeekSingle:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0397E160
		Ram Offset 0x18397ed60
		Virtual Method Slot: 65535

	Method: PeekDouble:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x0397DD40
		Ram Offset 0x18397e940
		Virtual Method Slot: 65535

	Method: PeekString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0397E260
		Ram Offset 0x18397ee60
		Virtual Method Slot: 65535

	Method: ReadAllFields:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0397E2A0
		Ram Offset 0x18397eea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.Object
			Default Value: 
	Method: ReadAllFields:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0397E2B0
		Ram Offset 0x18397eeb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.Object
			Default Value: 
		Parameter 1:
			Name: flags
			Type: System.Reflection.BindingFlags
			Default Value: 
	Method: ReadAllProperties:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0397E4B0
		Ram Offset 0x18397f0b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.Object
			Default Value: 
	Method: ReadAllProperties:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0397E4C0
		Ram Offset 0x18397f0c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.Object
			Default Value: 
		Parameter 1:
			Name: flags
			Type: System.Reflection.BindingFlags
			Default Value: 
	Method: ReadBoolean:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0397E820
		Ram Offset 0x18397f420
		Virtual Method Slot: 65535

	Method: ReadByte:
		Accessibility: Public
		Return Type: System.Byte
		File Offset 0x0397E850
		Ram Offset 0x18397f450
		Virtual Method Slot: 65535

	Method: ReadByte:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0397E8B0
		Ram Offset 0x18397f4b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: System.Byte
			Default Value: 
	Method: ReadSByte:
		Accessibility: Public
		Return Type: System.SByte
		File Offset 0x0397E850
		Ram Offset 0x18397f450
		Virtual Method Slot: 65535

	Method: ReadByte:
		Accessibility: Public
		Return Type: System.Byte
		File Offset 0x0397E880
		Ram Offset 0x18397f480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: ReadBytes:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x0397E9D0
		Ram Offset 0x18397f5d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBytes
			Type: System.Int32
			Default Value: 
	Method: ReadBytes:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0397E910
		Ram Offset 0x18397f510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBytes
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: result
			Type: System.Byte[]
			Default Value: 
	Method: ReadBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0397EA50
		Ram Offset 0x18397f650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: into
			Type: System.Byte[]
			Default Value: 
		Parameter 1:
			Name: offset
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: numberOfBytes
			Type: System.Int32
			Default Value: 
	Method: ReadBits:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0397E750
		Ram Offset 0x18397f350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: into
			Type: System.Byte[]
			Default Value: 
		Parameter 1:
			Name: offset
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: ReadInt16:
		Accessibility: Public
		Return Type: System.Int16
		File Offset 0x0397EDA0
		Ram Offset 0x18397f9a0
		Virtual Method Slot: 65535

	Method: ReadUInt16:
		Accessibility: Public
		Return Type: System.UInt16
		File Offset 0x0397EDA0
		Ram Offset 0x18397f9a0
		Virtual Method Slot: 65535

	Method: ReadInt32:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0397EE90
		Ram Offset 0x18397fa90
		Virtual Method Slot: 65535

	Method: ReadInt32:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0397EEC0
		Ram Offset 0x18397fac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: System.Int32
			Default Value: 
	Method: ReadInt32:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0397EE10
		Ram Offset 0x18397fa10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: ReadUInt32:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x0397EE90
		Ram Offset 0x18397fa90
		Virtual Method Slot: 65535

	Method: ReadUInt32:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0397EEC0
		Ram Offset 0x18397fac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: System.UInt32
			Default Value: 
	Method: ReadUInt32:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x0397FAA0
		Ram Offset 0x1839806a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: ReadUInt64:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x0397EF20
		Ram Offset 0x18397fb20
		Virtual Method Slot: 65535

	Method: ReadInt64:
		Accessibility: Public
		Return Type: System.Int64
		File Offset 0x0397EF20
		Ram Offset 0x18397fb20
		Virtual Method Slot: 65535

	Method: ReadUInt64:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x0397FAD0
		Ram Offset 0x1839806d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: ReadInt64:
		Accessibility: Public
		Return Type: System.Int64
		File Offset 0x0397EF80
		Ram Offset 0x18397fb80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: ReadFloat:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0397EC70
		Ram Offset 0x18397f870
		Virtual Method Slot: 65535

	Method: ReadSingle:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0397F390
		Ram Offset 0x18397ff90
		Virtual Method Slot: 65535

	Method: ReadSingle:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0397F1A0
		Ram Offset 0x18397fda0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: System.Single
			Default Value: 
	Method: ReadDouble:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x0397EAA0
		Ram Offset 0x18397f6a0
		Virtual Method Slot: 65535

	Method: ReadVariableUInt32:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x0397FD30
		Ram Offset 0x183980930
		Virtual Method Slot: 65535

	Method: ReadVariableUInt32:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0397FCB0
		Ram Offset 0x1839808b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: System.UInt32
			Default Value: 
	Method: ReadVariableInt32:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0397FBB0
		Ram Offset 0x1839807b0
		Virtual Method Slot: 65535

	Method: ReadVariableInt64:
		Accessibility: Public
		Return Type: System.Int64
		File Offset 0x0397FC30
		Ram Offset 0x183980830
		Virtual Method Slot: 65535

	Method: ReadVariableUInt64:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x0397FDA0
		Ram Offset 0x1839809a0
		Virtual Method Slot: 65535

	Method: ReadSignedSingle:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0397F130
		Ram Offset 0x18397fd30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: ReadUnitSingle:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0397FB50
		Ram Offset 0x183980750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: ReadRangedSingle:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0397F0B0
		Ram Offset 0x18397fcb0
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
		File Offset 0x0397EFA0
		Ram Offset 0x18397fba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: min
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: max
			Type: System.Int32
			Default Value: 
	Method: ReadRangedInteger:
		Accessibility: Public
		Return Type: System.Int64
		File Offset 0x0397F030
		Ram Offset 0x18397fc30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: min
			Type: System.Int64
			Default Value: 
		Parameter 1:
			Name: max
			Type: System.Int64
			Default Value: 
	Method: ReadString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0397F780
		Ram Offset 0x183980380
		Virtual Method Slot: 65535

	Method: ReadString:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0397F560
		Ram Offset 0x183980160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: System.String
			Default Value: 
	Method: ReadTime:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x0397FA20
		Ram Offset 0x183980620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connection
			Type: Lidgren.Network.NetConnection
			Default Value: 
		Parameter 1:
			Name: highPrecision
			Type: System.Boolean
			Default Value: 
	Method: ReadIPEndPoint:
		Accessibility: Public
		Return Type: System.Net.IPEndPoint
		File Offset 0x0397EC80
		Ram Offset 0x18397f880
		Virtual Method Slot: 65535

	Method: SkipPadBits:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0397EF90
		Ram Offset 0x18397fb90
		Virtual Method Slot: 65535

	Method: ReadPadBits:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0397EF90
		Ram Offset 0x18397fb90
		Virtual Method Slot: 65535

	Method: SkipPadBits:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0397FE10
		Ram Offset 0x183980a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: WriteAllFields:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0397FE20
		Ram Offset 0x183980a20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ob
			Type: System.Object
			Default Value: 
	Method: WriteAllFields:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0397FE30
		Ram Offset 0x183980a30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ob
			Type: System.Object
			Default Value: 
		Parameter 1:
			Name: flags
			Type: System.Reflection.BindingFlags
			Default Value: 
	Method: WriteAllProperties:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03980350
		Ram Offset 0x183980f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ob
			Type: System.Object
			Default Value: 
	Method: WriteAllProperties:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03980110
		Ram Offset 0x183980d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ob
			Type: System.Object
			Default Value: 
		Parameter 1:
			Name: flags
			Type: System.Reflection.BindingFlags
			Default Value: 
	Method: EnsureBufferSize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0397DB00
		Ram Offset 0x18397e700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: InternalEnsureBufferSize:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0397DBA0
		Ram Offset 0x18397e7a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03981EA0
		Ram Offset 0x183982aa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03981130
		Ram Offset 0x183981d30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Byte
			Default Value: 
	Method: WriteAt:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03980720
		Ram Offset 0x183981320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: offset
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: source
			Type: System.Byte
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03981130
		Ram Offset 0x183981d30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.SByte
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03981BF0
		Ram Offset 0x1839827f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Byte
			Default Value: 
		Parameter 1:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03981680
		Ram Offset 0x183982280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Byte[]
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039812C0
		Ram Offset 0x183981ec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Byte[]
			Default Value: 
		Parameter 1:
			Name: offsetInBytes
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: numberOfBytes
			Type: System.Int32
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039819C0
		Ram Offset 0x1839825c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.UInt16
			Default Value: 
	Method: WriteAt:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03980480
		Ram Offset 0x183981080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: offset
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: source
			Type: System.UInt16
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039811F0
		Ram Offset 0x183981df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.UInt16
			Default Value: 
		Parameter 1:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039819C0
		Ram Offset 0x1839825c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Int16
			Default Value: 
	Method: WriteAt:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039805D0
		Ram Offset 0x1839811d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: offset
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: source
			Type: System.Int16
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039815C0
		Ram Offset 0x1839821c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Int32
			Default Value: 
	Method: WriteAt:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03980360
		Ram Offset 0x183980f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: offset
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: source
			Type: System.Int32
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039815C0
		Ram Offset 0x1839821c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.UInt32
			Default Value: 
	Method: WriteAt:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03980840
		Ram Offset 0x183981440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: offset
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: source
			Type: System.UInt32
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03981AB0
		Ram Offset 0x1839826b0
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
		File Offset 0x03981F60
		Ram Offset 0x183982b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03981500
		Ram Offset 0x183982100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.UInt64
			Default Value: 
	Method: WriteAt:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03980960
		Ram Offset 0x183981560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: offset
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: source
			Type: System.UInt64
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039818F0
		Ram Offset 0x1839824f0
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
		File Offset 0x03981500
		Ram Offset 0x183982100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Int64
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039818F0
		Ram Offset 0x1839824f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Int64
			Default Value: 
		Parameter 1:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03981DE0
		Ram Offset 0x1839829e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Single
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03981B80
		Ram Offset 0x183982780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Double
			Default Value: 
	Method: WriteVariableUInt32:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03980E10
		Ram Offset 0x183981a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: WriteVariableInt32:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03980DD0
		Ram Offset 0x1839819d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: WriteVariableInt64:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03980DF0
		Ram Offset 0x1839819f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int64
			Default Value: 
	Method: WriteVariableUInt64:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03980FA0
		Ram Offset 0x183981ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: WriteSignedSingle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03980CB0
		Ram Offset 0x1839818b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: WriteUnitSingle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03980DA0
		Ram Offset 0x1839819a0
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
		File Offset 0x03980C70
		Ram Offset 0x183981870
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
		File Offset 0x03980BE0
		Ram Offset 0x1839817e0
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
	Method: WriteRangedInteger:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03980AB0
		Ram Offset 0x1839816b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: min
			Type: System.Int64
			Default Value: 
		Parameter 1:
			Name: max
			Type: System.Int64
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Int64
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03981CC0
		Ram Offset 0x1839828c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.String
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039817B0
		Ram Offset 0x1839823b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: endPoint
			Type: System.Net.IPEndPoint
			Default Value: 
	Method: WriteTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03980CF0
		Ram Offset 0x1839818f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: highPrecision
			Type: System.Boolean
			Default Value: 
	Method: WriteTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03980D80
		Ram Offset 0x183981980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localTime
			Type: System.Double
			Default Value: 
		Parameter 1:
			Name: highPrecision
			Type: System.Boolean
			Default Value: 
	Method: WritePadBits:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03980A80
		Ram Offset 0x183981680
		Virtual Method Slot: 65535

	Method: WritePadBits:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03980AA0
		Ram Offset 0x1839816a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03981400
		Ram Offset 0x183982000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffer
			Type: Lidgren.Network.NetBuffer
			Default Value: 
	Method: get_Data:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535

	Method: set_Data:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x006664C0
		Ram Offset 0x1806670c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Byte[]
			Default Value: 
	Method: get_LengthBytes:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03982470
		Ram Offset 0x183983070
		Virtual Method Slot: 65535

	Method: set_LengthBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039824B0
		Ram Offset 0x1839830b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_LengthBits:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x005DA200
		Ram Offset 0x1805dae00
		Virtual Method Slot: 65535

	Method: set_LengthBits:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039824A0
		Ram Offset 0x1839830a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_Position:
		Accessibility: Public
		Return Type: System.Int64
		File Offset 0x03982490
		Ram Offset 0x183983090
		Virtual Method Slot: 65535

	Method: set_Position:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011386E0
		Ram Offset 0x1811392e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int64
			Default Value: 
	Method: get_PositionInBytes:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03982480
		Ram Offset 0x183983080
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03982050
		Ram Offset 0x183982c50
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
