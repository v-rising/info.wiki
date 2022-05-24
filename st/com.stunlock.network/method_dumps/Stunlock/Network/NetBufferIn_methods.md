Type: NetBufferIn


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	Unity.Collections.NativeArray`1<System.Byte> get_Data()
		this.m_data = constant1
		return this



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	System.Int32 get_LengthBytes()
		System.Int32 m_bitLength = this.m_bitLength
		m_bitLength += 7
		return m_bitLength



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	System.Int32 get_LengthBits()
		System.Int32 m_bitLength = this.m_bitLength
		return m_bitLength



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	System.Int32 get_Position()
		System.Int32 m_readPosition = this.m_readPosition
		return m_readPosition



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	System.Void set_Position(System.Int32 value)
		this.m_readPosition = value
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	System.Int32 get_PositionInBytes()
		System.Int32 m_readPosition = this.m_readPosition
		m_readPosition += il2cppMethodInfo
		return m_readPosition



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	System.Void .ctor(Unity.Collections.NativeArray`1<System.Byte> buffer, System.Int32 bitsToRead, System.Int32 readPosition)
		this.m_bitLength = bitsToRead
		this.m_readPosition = readPosition
		this.m_data = constant1
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	System.Boolean ReadBoolean()
		System.Int32 m_readPosition = this.m_readPosition
		m_readPosition -= 
		m_readPosition += 18446744073709551609
		System.Int64 local2 = 8
		System.Int64 local3 = 255
		local2 -= m_readPosition
		System.Int64 local4 = 1
		local4 -= m_readPosition
		System.Int32 local5 = m_readPosition + 1
		this.m_readPosition = local5
		System.Boolean local6 = local3 != 0
		return local6



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	System.Byte ReadByte()
		System.Int32 m_readPosition = this.m_readPosition
		m_readPosition -= 
		System.Int64 local3 = 8
		System.Int64 local4 = 255
		local3 -= m_readPosition
		this.m_readPosition = local3
		return local4
		this.m_readPosition = local3
		return m_readPosition
		this.m_readPosition = local3
		return local2



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	Unity.Collections.NativeArray`1<System.Byte> ReadBytes(System.Int32 numberOfBytes, Unity.Collections.Allocator allocator)
		System.Int32 local3 = allocator.value__
		ulong local4 = 0
		numberOfBytes = local3

		..ctor()
		  = numberOfBytes.
		ulong local7 = 0
		numberOfBytes = local3

		Stunlock.Network.NetBitWriter.ReadBytes()
		this.m_data = local4
		return this



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	System.Byte[] ReadBytes(System.Int32 numberOfBytes)
		System.Byte[] local2 = new System.Byte[numberOfBytes]
		System.Int32 m_readPosition = this.m_readPosition
		ulong local4 = 0
		numberOfBytes = m_readPosition
		m_readPosition -= 
		 -= m_readPosition
		 += 8

		if (numberOfBytes > 0)
		    System.Int32 local7 = numberOfBytes + 1
		    local4 += 1
		    local4 += 1
		    local4. = constant9

		    Unity.Collections.NativeArray`1.Copy()
		endif
        
		return local2
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	System.Void ReadBytes(System.Void* data, System.Int32 bytesToRead)
		System.Int32 m_readPosition = this.m_readPosition
		m_readPosition += 7
		this.m_readPosition = m_readPosition

		System.Void* unsafePtr = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafePtr<System.Byte>()
		System.Int32 m_readPosition2 = this.m_readPosition
		m_readPosition2 += GetUnsafePtr
		m_readPosition2 += unsafePtr

		Unity.Collections.LowLevel.Unsafe.UnsafeUtility.MemCpy()
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	Unity.Collections.FixedString32 ReadFixedString32()
		ulong local1 = 0
		ulong local3 = 0

		[instruction error - managed method being called is null]

		il2cppMethodInfo.ReadFixedString()

		[instruction error - managed method being called is null]
		this.m_data = local1
		this.m_bitLength = local1
		return this



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	Unity.Collections.FixedString64 ReadFixedString64()
		. = 0
		ulong local2 = 0

		[instruction error - managed method being called is null]

		il2cppMethodInfo.ReadFixedString()

		[instruction error - managed method being called is null]
		this.m_data = 0
		this.m_bitLength = 0
		this. = 0
		this. = 0
		return this



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	Unity.Collections.FixedString128 ReadFixedString128()
		ulong local3 = 0

		[instruction error - managed method being called is null]

		il2cppMethodInfo.ReadFixedString()

		[instruction error - managed method being called is null]
		this.m_data = 0
		this.m_bitLength = 0
		this. = 0
		this. = 0
		this. = 0
		this. = 0
		this. = 0
		this. = 0
		return this



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	Unity.Collections.FixedString512 ReadFixedString512()
		ulong local4 = 0

		[instruction error - managed method being called is null]

		il2cppMethodInfo.ReadFixedString()

		[instruction error - managed method being called is null]
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	System.Void ReadFixedString(System.Byte* firstByteInBuffer, System.Int32& utf8ByteCount, System.Int32 maxByteCount)
		System.Int64 local4 = 1
		local4 += 1

		System.UInt32 uInt32 = Stunlock.Network.NetBitWriter.ReadUInt32()
		this.m_readPosition = local7
		utf8ByteCount.m_value = uInt32
		System.Int32 m_readPosition = this.m_readPosition
		m_readPosition += 7
		this.m_readPosition = m_readPosition

		Unity.Collections.NativeSlice`1<System.Byte> nativeSlice = Unity.Collections.NativeSliceExtensions.Slice<System.Byte>()

		System.Void* unsafeReadOnlyPtr = Unity.Collections.LowLevel.Unsafe.NativeSliceUnsafeUtility.GetUnsafeReadOnlyPtr<System.Byte>()

		Unity.Collections.LowLevel.Unsafe.UnsafeUtility.MemCpy()
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	System.String ReadString(Unity.Collections.Allocator tempAllocator)
		. = 18446744073709551614
		System.Int32 local2 = tempAllocator.value__
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 m_bitLength = this.m_bitLength

		System.Byte byte = this.ReadByte()
		local4 += 7

		if (local4 != 0)

		    Unity.Collections.NativeArray`1<System.Byte> nativeArray = .ReadBytes()
		    ulong local10 = 0

		    System.Text.Encoding uTF8 = System.Text.Encoding.UTF8

		    System.Byte[] byteArray = .ToArray()

		    System.String string = uTF8.GetString(byteArray) //(Byte[] bytes)
		    throw new System.MissingMethodException()

		    if (constant16 != 0)
                goto INSN_18450FC38
            endif
		else
		endif
        
		return ""
		throw new System.NullReferenceException()

		INSN_18450FC38:



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	System.Void ReadBytes(Unity.Collections.NativeArray`1<System.Byte> into, System.Int32 offset, System.Int32 numberOfBytes)
		. = 0

		Stunlock.Network.NetBitWriter.ReadBytes()
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	System.UInt16 ReadUInt16()
		System.Int32 16 = 16

		System.UInt16 uInt16 = Stunlock.Network.NetBitWriter.ReadUInt16()
		this.m_readPosition = 16
		return uInt16



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	System.Int32 ReadInt32()
		System.Int32 32 = 32

		System.UInt32 uInt32 = Stunlock.Network.NetBitWriter.ReadUInt32()
		this.m_readPosition = 32
		return uInt32



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	System.UInt32 ReadUInt32()
		System.Int32 32 = 32

		System.UInt32 uInt32 = Stunlock.Network.NetBitWriter.ReadUInt32()
		this.m_readPosition = 32
		return uInt32



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	System.UInt32 ReadUInt32(System.Int32 numberOfBits)

		System.UInt32 uInt32 = Stunlock.Network.NetBitWriter.ReadUInt32()
		this.m_readPosition = numberOfBits
		return uInt32



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	System.UInt64 ReadUInt64()
		System.Int32 m_readPosition = this.m_readPosition
		System.Int32 32 = 32

		System.UInt32 uInt32 = Stunlock.Network.NetBitWriter.ReadUInt32()
		m_readPosition += 32
		this.m_readPosition = m_readPosition
		System.Int32 32 = 32

		System.UInt32 uInt322 = Stunlock.Network.NetBitWriter.ReadUInt32()
		this.m_readPosition = local6
		uInt322 += uInt32
		return uInt322



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	System.Int64 ReadInt64()
		System.Int32 m_readPosition = this.m_readPosition
		System.Int32 32 = 32

		System.UInt32 uInt32 = Stunlock.Network.NetBitWriter.ReadUInt32()
		m_readPosition += 32
		this.m_readPosition = m_readPosition
		System.Int32 32 = 32

		System.UInt32 uInt322 = Stunlock.Network.NetBitWriter.ReadUInt32()
		this.m_readPosition = local6
		uInt322 += uInt32
		return uInt322



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	System.UInt64 ReadUInt64(System.Int32 numberOfBits)

		if (numberOfBits > 32)
		    numberOfBits += 18446744073709551584

		    System.UInt32 uInt32 = Stunlock.Network.NetBitWriter.ReadUInt32()
		    System.Int32 32 = 32

		    System.UInt32 uInt322 = Stunlock.Network.NetBitWriter.ReadUInt32()
		else

		    System.UInt32 uInt323 = Stunlock.Network.NetBitWriter.ReadUInt32()
		endif
        
		this.m_readPosition = local4
		return uInt323



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	System.Single ReadFloat()

		System.Single single = this.ReadSingle()
		return single



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	System.Single ReadSingle()
		System.Int32 m_readPosition = this.m_readPosition

		if (m_readPosition != 7)
		    System.Int32 32 = 32

		    System.UInt32 uInt32 = Stunlock.Network.NetBitWriter.ReadUInt32()
		else
		endif
        
		this.m_readPosition = 
		return m_readPosition



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	System.Double ReadDouble()
		System.Int32 m_readPosition = this.m_readPosition

		if (m_readPosition != 7)
		    System.Int32 32 = 32

		    System.UInt32 uInt32 = Stunlock.Network.NetBitWriter.ReadUInt32()
		    m_readPosition += 32
		    this.m_readPosition = m_readPosition
		    System.Int32 32 = 32

		    System.UInt32 uInt322 = Stunlock.Network.NetBitWriter.ReadUInt32()
		    uInt322 += uInt32
		    this.m_readPosition = local6
		    return constant5
		endif
        
		this.m_readPosition = 
		return 



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	System.UInt32 ReadVariableUInt32()
		ulong local1 = 0
		System.Int32 m_bitLength = this.m_bitLength

		System.Byte byte = this.ReadByte()
		local1 += 7
		return local1



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	System.Int32 ReadVariableInt32()
		ulong local1 = 0
		System.Int32 m_bitLength = this.m_bitLength

		System.Byte byte = this.ReadByte()
		local1 += 7
		return local1



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	System.Single ReadSignedSingle(System.Int32 numberOfBits)
		System.Int32 m_readPosition = this.m_readPosition

		System.UInt32 uInt32 = Stunlock.Network.NetBitWriter.ReadUInt32()
		ulong local6 = 0
		this.m_readPosition = m_readPosition
		System.UInt32 local7 = uInt32 + 1
		return local6



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	System.Single ReadRangedSingle(System.Single min, System.Single max, System.Int32 numberOfBits)

		System.UInt32 uInt32 = Stunlock.Network.NetBitWriter.ReadUInt32()
		ulong local8 = 0
		this.m_readPosition = numberOfBits
		return local8



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	System.Int32 ReadRangedInteger(System.Int32 min, System.Int32 max)
		max -= min
		System.Int64 local3 = 1
		local3 += 1
		max = local4

		System.UInt32 uInt32 = Stunlock.Network.NetBitWriter.ReadUInt32()
		uInt32 += min
		this.m_readPosition = local6
		return uInt32



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	System.Void ReadPadBits()
		System.Int32 m_readPosition = this.m_readPosition
		m_readPosition += 7
		this.m_readPosition = m_readPosition
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	System.Void ReadArray(Unity.Collections.NativeArray`1<T> elements, System.Int32 count)

		this.ReadPadBits()
		Unity.Collections.NativeArray`1<T> local6 = elements * count

		System.Void* unsafeReadOnlyPtr = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafeReadOnlyPtr<System.Byte>()

		System.Int32 positionInBytes = this.PositionInBytes
		positionInBytes += unsafeReadOnlyPtr
		System.Void* local11 = local6.m_Buffer

		Unity.Collections.LowLevel.Unsafe.UnsafeUtility.MemCpy()
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferIn
	System.UInt32 HashData(System.Int32 startByte, System.Int32 lengthBytes, System.UInt32 seed)

		if (lengthBytes != 0)
		    System.Int32 m_bitLength = this.m_bitLength
		    m_bitLength += 7

		    System.Void* unsafeReadOnlyPtr = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafeReadOnlyPtr<System.Byte>()

		    System.UInt32 uInt32 = Unity.Mathematics.math.hash()
		else
		    ulong local9 = 0
		endif
        
		return local9
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor("Invalid Length") //(String message)


