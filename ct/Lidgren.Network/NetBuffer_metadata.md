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
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 65535

	Method: PeekBoolean:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x050B40A0
		Ram Offset 0x1850b52a0
		Virtual Method Slot: 65535

	Method: PeekByte:
		Accessibility: Public
		Return Type: System.Byte
		File Offset 0x050B40D0
		Ram Offset 0x1850b52d0
		Virtual Method Slot: 65535

	Method: PeekSByte:
		Accessibility: Public
		Return Type: System.SByte
		File Offset 0x050B40D0
		Ram Offset 0x1850b52d0
		Virtual Method Slot: 65535

	Method: PeekByte:
		Accessibility: Public
		Return Type: System.Byte
		File Offset 0x050B40F0
		Ram Offset 0x1850b52f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: PeekBytes:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x050B4100
		Ram Offset 0x1850b5300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBytes
			Type: System.Int32
			Default Value: 
	Method: PeekBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B4180
		Ram Offset 0x1850b5380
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
		File Offset 0x050B43A0
		Ram Offset 0x1850b55a0
		Virtual Method Slot: 65535

	Method: PeekUInt16:
		Accessibility: Public
		Return Type: System.UInt16
		File Offset 0x050B43A0
		Ram Offset 0x1850b55a0
		Virtual Method Slot: 65535

	Method: PeekInt32:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x050B4400
		Ram Offset 0x1850b5600
		Virtual Method Slot: 65535

	Method: PeekInt32:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x050B4420
		Ram Offset 0x1850b5620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: PeekUInt32:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x050B4400
		Ram Offset 0x1850b5600
		Virtual Method Slot: 65535

	Method: PeekUInt32:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x050B4700
		Ram Offset 0x1850b5900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: PeekUInt64:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x050B4500
		Ram Offset 0x1850b5700
		Virtual Method Slot: 65535

	Method: PeekInt64:
		Accessibility: Public
		Return Type: System.Int64
		File Offset 0x050B4500
		Ram Offset 0x1850b5700
		Virtual Method Slot: 65535

	Method: PeekUInt64:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x050B4480
		Ram Offset 0x1850b5680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: PeekInt64:
		Accessibility: Public
		Return Type: System.Int64
		File Offset 0x050B4480
		Ram Offset 0x1850b5680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: PeekFloat:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x050B42B0
		Ram Offset 0x1850b54b0
		Virtual Method Slot: 65535

	Method: PeekSingle:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x050B45D0
		Ram Offset 0x1850b57d0
		Virtual Method Slot: 65535

	Method: PeekDouble:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x050B41B0
		Ram Offset 0x1850b53b0
		Virtual Method Slot: 65535

	Method: PeekString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x050B46D0
		Ram Offset 0x1850b58d0
		Virtual Method Slot: 65535

	Method: ReadAllFields:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B4710
		Ram Offset 0x1850b5910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.Object
			Default Value: 
	Method: ReadAllFields:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B4720
		Ram Offset 0x1850b5920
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
		File Offset 0x050B4920
		Ram Offset 0x1850b5b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.Object
			Default Value: 
	Method: ReadAllProperties:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B4930
		Ram Offset 0x1850b5b30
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
		File Offset 0x050B4C90
		Ram Offset 0x1850b5e90
		Virtual Method Slot: 65535

	Method: ReadByte:
		Accessibility: Public
		Return Type: System.Byte
		File Offset 0x050B4CC0
		Ram Offset 0x1850b5ec0
		Virtual Method Slot: 65535

	Method: ReadByte:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x050B4D20
		Ram Offset 0x1850b5f20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: System.Byte
			Default Value: 
	Method: ReadSByte:
		Accessibility: Public
		Return Type: System.SByte
		File Offset 0x050B4CC0
		Ram Offset 0x1850b5ec0
		Virtual Method Slot: 65535

	Method: ReadByte:
		Accessibility: Public
		Return Type: System.Byte
		File Offset 0x050B4CF0
		Ram Offset 0x1850b5ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: ReadBytes:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x050B4E40
		Ram Offset 0x1850b6040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBytes
			Type: System.Int32
			Default Value: 
	Method: ReadBytes:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x050B4D80
		Ram Offset 0x1850b5f80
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
		File Offset 0x050B4EC0
		Ram Offset 0x1850b60c0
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
		File Offset 0x050B4BC0
		Ram Offset 0x1850b5dc0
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
		File Offset 0x050B5210
		Ram Offset 0x1850b6410
		Virtual Method Slot: 65535

	Method: ReadUInt16:
		Accessibility: Public
		Return Type: System.UInt16
		File Offset 0x050B5210
		Ram Offset 0x1850b6410
		Virtual Method Slot: 65535

	Method: ReadInt32:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x050B5300
		Ram Offset 0x1850b6500
		Virtual Method Slot: 65535

	Method: ReadInt32:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x050B5330
		Ram Offset 0x1850b6530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: System.Int32
			Default Value: 
	Method: ReadInt32:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x050B5280
		Ram Offset 0x1850b6480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: ReadUInt32:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x050B5300
		Ram Offset 0x1850b6500
		Virtual Method Slot: 65535

	Method: ReadUInt32:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x050B5330
		Ram Offset 0x1850b6530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: System.UInt32
			Default Value: 
	Method: ReadUInt32:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x050B5F10
		Ram Offset 0x1850b7110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: ReadUInt64:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x050B5390
		Ram Offset 0x1850b6590
		Virtual Method Slot: 65535

	Method: ReadInt64:
		Accessibility: Public
		Return Type: System.Int64
		File Offset 0x050B5390
		Ram Offset 0x1850b6590
		Virtual Method Slot: 65535

	Method: ReadUInt64:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x050B5F40
		Ram Offset 0x1850b7140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: ReadInt64:
		Accessibility: Public
		Return Type: System.Int64
		File Offset 0x050B53F0
		Ram Offset 0x1850b65f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: ReadFloat:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x050B50E0
		Ram Offset 0x1850b62e0
		Virtual Method Slot: 65535

	Method: ReadSingle:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x050B5800
		Ram Offset 0x1850b6a00
		Virtual Method Slot: 65535

	Method: ReadSingle:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x050B5610
		Ram Offset 0x1850b6810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: System.Single
			Default Value: 
	Method: ReadDouble:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x050B4F10
		Ram Offset 0x1850b6110
		Virtual Method Slot: 65535

	Method: ReadVariableUInt32:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x050B61A0
		Ram Offset 0x1850b73a0
		Virtual Method Slot: 65535

	Method: ReadVariableUInt32:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x050B6120
		Ram Offset 0x1850b7320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: System.UInt32
			Default Value: 
	Method: ReadVariableInt32:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x050B6020
		Ram Offset 0x1850b7220
		Virtual Method Slot: 65535

	Method: ReadVariableInt64:
		Accessibility: Public
		Return Type: System.Int64
		File Offset 0x050B60A0
		Ram Offset 0x1850b72a0
		Virtual Method Slot: 65535

	Method: ReadVariableUInt64:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x050B6210
		Ram Offset 0x1850b7410
		Virtual Method Slot: 65535

	Method: ReadSignedSingle:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x050B55A0
		Ram Offset 0x1850b67a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: ReadUnitSingle:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x050B5FC0
		Ram Offset 0x1850b71c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: ReadRangedSingle:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x050B5520
		Ram Offset 0x1850b6720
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
		File Offset 0x050B5410
		Ram Offset 0x1850b6610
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
		File Offset 0x050B54A0
		Ram Offset 0x1850b66a0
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
		File Offset 0x050B5BF0
		Ram Offset 0x1850b6df0
		Virtual Method Slot: 65535

	Method: ReadString:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x050B59D0
		Ram Offset 0x1850b6bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: System.String
			Default Value: 
	Method: ReadTime:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x050B5E90
		Ram Offset 0x1850b7090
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
		File Offset 0x050B50F0
		Ram Offset 0x1850b62f0
		Virtual Method Slot: 65535

	Method: SkipPadBits:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B5400
		Ram Offset 0x1850b6600
		Virtual Method Slot: 65535

	Method: ReadPadBits:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B5400
		Ram Offset 0x1850b6600
		Virtual Method Slot: 65535

	Method: SkipPadBits:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B6280
		Ram Offset 0x1850b7480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: WriteAllFields:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B6290
		Ram Offset 0x1850b7490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ob
			Type: System.Object
			Default Value: 
	Method: WriteAllFields:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B62A0
		Ram Offset 0x1850b74a0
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
		File Offset 0x050B67C0
		Ram Offset 0x1850b79c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ob
			Type: System.Object
			Default Value: 
	Method: WriteAllProperties:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B6580
		Ram Offset 0x1850b7780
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
		File Offset 0x050B3F70
		Ram Offset 0x1850b5170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: InternalEnsureBufferSize:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x050B4010
		Ram Offset 0x1850b5210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B8310
		Ram Offset 0x1850b9510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B75A0
		Ram Offset 0x1850b87a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Byte
			Default Value: 
	Method: WriteAt:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B6B90
		Ram Offset 0x1850b7d90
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
		File Offset 0x050B75A0
		Ram Offset 0x1850b87a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.SByte
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B8060
		Ram Offset 0x1850b9260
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
		File Offset 0x050B7AF0
		Ram Offset 0x1850b8cf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Byte[]
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B7730
		Ram Offset 0x1850b8930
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
		File Offset 0x050B7E30
		Ram Offset 0x1850b9030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.UInt16
			Default Value: 
	Method: WriteAt:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B68F0
		Ram Offset 0x1850b7af0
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
		File Offset 0x050B7660
		Ram Offset 0x1850b8860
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
		File Offset 0x050B7E30
		Ram Offset 0x1850b9030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Int16
			Default Value: 
	Method: WriteAt:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B6A40
		Ram Offset 0x1850b7c40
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
		File Offset 0x050B7A30
		Ram Offset 0x1850b8c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Int32
			Default Value: 
	Method: WriteAt:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B67D0
		Ram Offset 0x1850b79d0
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
		File Offset 0x050B7A30
		Ram Offset 0x1850b8c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.UInt32
			Default Value: 
	Method: WriteAt:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B6CB0
		Ram Offset 0x1850b7eb0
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
		File Offset 0x050B7F20
		Ram Offset 0x1850b9120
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
		File Offset 0x050B83D0
		Ram Offset 0x1850b95d0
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
		File Offset 0x050B7970
		Ram Offset 0x1850b8b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.UInt64
			Default Value: 
	Method: WriteAt:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B6DD0
		Ram Offset 0x1850b7fd0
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
		File Offset 0x050B7D60
		Ram Offset 0x1850b8f60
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
		File Offset 0x050B7970
		Ram Offset 0x1850b8b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Int64
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B7D60
		Ram Offset 0x1850b8f60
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
		File Offset 0x050B8250
		Ram Offset 0x1850b9450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Single
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B7FF0
		Ram Offset 0x1850b91f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Double
			Default Value: 
	Method: WriteVariableUInt32:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x050B7280
		Ram Offset 0x1850b8480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: WriteVariableInt32:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x050B7240
		Ram Offset 0x1850b8440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: WriteVariableInt64:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x050B7260
		Ram Offset 0x1850b8460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int64
			Default Value: 
	Method: WriteVariableUInt64:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x050B7410
		Ram Offset 0x1850b8610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: WriteSignedSingle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B7120
		Ram Offset 0x1850b8320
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
		File Offset 0x050B7210
		Ram Offset 0x1850b8410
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
		File Offset 0x050B70E0
		Ram Offset 0x1850b82e0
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
		File Offset 0x050B7050
		Ram Offset 0x1850b8250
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
		File Offset 0x050B6F20
		Ram Offset 0x1850b8120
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
		File Offset 0x050B8130
		Ram Offset 0x1850b9330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.String
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B7C20
		Ram Offset 0x1850b8e20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: endPoint
			Type: System.Net.IPEndPoint
			Default Value: 
	Method: WriteTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B7160
		Ram Offset 0x1850b8360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: highPrecision
			Type: System.Boolean
			Default Value: 
	Method: WriteTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B71F0
		Ram Offset 0x1850b83f0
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
		File Offset 0x050B6EF0
		Ram Offset 0x1850b80f0
		Virtual Method Slot: 65535

	Method: WritePadBits:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B6F10
		Ram Offset 0x1850b8110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numberOfBits
			Type: System.Int32
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B7870
		Ram Offset 0x1850b8a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffer
			Type: Lidgren.Network.NetBuffer
			Default Value: 
	Method: get_Data:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 65535

	Method: set_Data:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81A60
		Ram Offset 0x180c82c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Byte[]
			Default Value: 
	Method: get_LengthBytes:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x050B88E0
		Ram Offset 0x1850b9ae0
		Virtual Method Slot: 65535

	Method: set_LengthBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B8920
		Ram Offset 0x1850b9b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_LengthBits:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00CCBA00
		Ram Offset 0x180cccc00
		Virtual Method Slot: 65535

	Method: set_LengthBits:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B8910
		Ram Offset 0x1850b9b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_Position:
		Accessibility: Public
		Return Type: System.Int64
		File Offset 0x050B8900
		Ram Offset 0x1850b9b00
		Virtual Method Slot: 65535

	Method: set_Position:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FF6BE0
		Ram Offset 0x180ff7de0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int64
			Default Value: 
	Method: get_PositionInBytes:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x050B88F0
		Ram Offset 0x1850b9af0
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050B84C0
		Ram Offset 0x1850b96c0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
