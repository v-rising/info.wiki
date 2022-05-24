Type: NetBufferOut


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferOut
	Unity.Collections.NativeArray`1<System.Byte> get_Data()
		this.m_data = constant1
		return this



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferOut
	System.Int32 get_LengthBytes()
		System.Int32 m_bitLength = this.m_bitLength
		m_bitLength += 7
		return m_bitLength



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferOut
	System.Int32 get_LengthBits()
		System.Int32 m_bitLength = this.m_bitLength
		return m_bitLength



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferOut
	System.Void set_LengthBits(System.Int32 value)
		this.m_bitLength = value
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferOut
	System.Boolean BufferOverflowCheck(System.Int32 numberOfBits)

		if (constant1 == 0)
		endif
        

		System.Boolean isCreated = this.IsCreated

		if (isCreated == False)
            goto INSN_18450FFD5
        endif
		numberOfBits += 7
		ulong local3 = 0
		return local3

		System.Boolean isCreated2 = this.IsCreated

		if (isCreated2 != False)
            goto INSN_18450FF25
        endif
		System.Int64 local5 = 1
		return local5

		INSN_18450FF25:

		if ( >= numberOfBits)
            goto INSN_18450FF87
        endif
		System.Int32 1 = 1

		System.Int32 int32 = System.Math.Max()
		 += int32

		INSN_18450FF87:

		if ( == int32)
            goto INSN_18450FFBE
        endif

		.Resize()

		Unity.Collections.NativeArray`1<T> nativeArray = .AsArray()

		INSN_18450FFBE:
		ulong local10 = 0
		return local10

		INSN_18450FFD5:
		System.Int64 local11 = 1
		return local11



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferOut
	System.Void .ctor(Unity.Collections.NativeArray`1<System.Byte> buffer, System.Int32 bitsOffset)

		System.Boolean isCreated = buffer.IsCreated

		if (isCreated != False)
		    ulong local4 = 0
		    this.m_sourceList = local4
		    this.m_sourceList.m_DeprecatedAllocator = local4
		    this.m_bitLength = bitsOffset
		    this.m_data = constant6
		    return
		endif
        
		System.ArgumentNullException argumentNullException = new System.ArgumentNullException()

		argumentNullException..ctor()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferOut
	System.Void .ctor(Unity.Collections.NativeList`1<System.Byte> buffer, System.Int32 bitsOffset)

		System.Boolean isCreated = buffer.IsCreated

		if (isCreated != False)

		    System.Int32 length = buffer.Length

		    System.Int32 capacity = buffer.Capacity

		    if (length != capacity)

		        System.Int32 capacity2 = buffer.Capacity

		        buffer.Resize(capacity2, 1) //(Int32 length, NativeArrayOptions options)
		    endif
            
		    this.m_sourceList = constant15

		    Unity.Collections.NativeArray`1<T> nativeArray = .AsArray()
		    this.m_bitLength = bitsOffset
		    this.m_data = constant19
		    return
		endif
        
		System.ArgumentNullException argumentNullException = new System.ArgumentNullException()

		argumentNullException..ctor()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferOut
	System.Void Write(System.Boolean value)
		System.Int32 m_bitLength = this.m_bitLength
		m_bitLength += 1

		System.Boolean boolean = this.BufferOverflowCheck(m_bitLength) //(Int32 numberOfBits)

		if (boolean == False)
		    System.Int32 m_bitLength2 = this.m_bitLength
		    System.Int64 local7 = 8
		    local7 -= m_bitLength2
		    System.Int64 local8 = 255
		    System.UInt32 local9 = local7 - 1
		    m_bitLength2.m_value = m_bitLength2
		    m_bitLength2. = local8
		    local6 -= local9
		    m_bitLength2.m_value = local8
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferOut
	System.Void Write(System.Byte source)
		System.Int32 m_bitLength = this.m_bitLength
		m_bitLength += 8

		System.Boolean boolean = this.BufferOverflowCheck(m_bitLength) //(Int32 numberOfBits)

		if (boolean == False)
		    System.Int32 m_bitLength2 = this.m_bitLength
		    System.Int64 local7 = 8
		    local7 -= m_bitLength2
		    System.Int64 local8 = 255
		    m_bitLength2.m_value = m_bitLength2
		    m_bitLength2. = source
		    local6 -= 
		    m_bitLength2.m_value = local8
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferOut
	System.Void WriteFixedString32(Unity.Collections.FixedString32 text)
		ulong local2 = 0

		[instruction error - managed method being called is null]

		this.WriteFixedString()
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferOut
	System.Void WriteFixedString64(Unity.Collections.FixedString64 text)
		ulong local2 = 0

		[instruction error - managed method being called is null]

		this.WriteFixedString()
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferOut
	System.Void WriteFixedString128(Unity.Collections.FixedString128 text)
		ulong local2 = 0

		[instruction error - managed method being called is null]

		this.WriteFixedString()
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferOut
	System.Void WriteFixedString512(Unity.Collections.FixedString512 text)
		ulong local2 = 0

		[instruction error - managed method being called is null]

		this.WriteFixedString()
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferOut
	System.Void WriteFixedString(System.Byte* firstByteInBuffer, System.Int32 utf8ByteCount, System.Int32 maxByteCount)
		maxByteCount = utf8ByteCount
		utf8ByteCount = maxByteCount
		ulong local5 = 0

		System.Int32 int32 = this.WriteRangedInteger(local5, utf8ByteCount, maxByteCount) //(Int32 min, Int32 max, Int32 value)
		System.Int32 m_bitLength = this.m_bitLength
		m_bitLength += 7
		this.m_bitLength = m_bitLength

		System.Boolean boolean = this.BufferOverflowCheck(m_bitLength) //(Int32 numberOfBits)
		System.Int32 m_bitLength2 = this.m_bitLength
		m_bitLength2 += maxByteCount

		System.Boolean boolean2 = this.BufferOverflowCheck(m_bitLength2) //(Int32 numberOfBits)

		if (boolean2 == False)
		    System.Int32 m_bitLength3 = this.m_bitLength
		    m_bitLength3 += 7
		    maxByteCount = utf8ByteCount

		    Unity.Collections.NativeSlice`1<System.Byte> nativeSlice = Unity.Collections.NativeSliceExtensions.Slice<System.Byte>()

		    System.Void* unsafePtr = Unity.Collections.LowLevel.Unsafe.NativeSliceUnsafeUtility.GetUnsafePtr<System.Byte>()
		    m_bitLength3 = utf8ByteCount

		    Unity.Collections.LowLevel.Unsafe.UnsafeUtility.MemCpy()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferOut
	System.Void Write(Unity.Collections.NativeArray`1<System.Byte> source)
		System.Int32 m_Length = source.m_Length
		System.Int32 m_bitLength = this.m_bitLength
		ulong local4 = 0
		m_bitLength += 

		System.Boolean boolean = this.BufferOverflowCheck(m_bitLength) //(Int32 numberOfBits)

		if (boolean == False)
		    System.Int32 m_bitLength2 = this.m_bitLength
		    m_bitLength2 += 1

		    if (m_bitLength2 != 0)
		        System.Int64 local9 = 8
		        local9 -= m_bitLength2

		        if (m_Length <= 0)
                    goto INSN_184510950
                endif
		        m_bitLength = m_bitLength2
		        local8 -= m_bitLength
		        local8 -= local7
		        System.Int32 local11 = m_bitLength2 + 1
		        local11. = local4
		        local11.m_value = local4

		        if (m_Length == 0)
		        else

		            Unity.Collections.NativeArray`1.Copy()
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferOut
	System.Void Write(System.UInt16 source)
		System.Int32 m_bitLength = this.m_bitLength
		m_bitLength += 16

		System.Boolean boolean = this.BufferOverflowCheck(m_bitLength) //(Int32 numberOfBits)

		if (boolean == False)
		    System.Int32 m_bitLength2 = this.m_bitLength
		    System.Int64 local7 = 8
		    local7 -= m_bitLength2
		    System.Int64 local8 = 255
		    m_bitLength2.m_value = local8
		    local8. = source
		    System.Int64 local9 = 8
		    local9 -= 
		    local6. = local8

		    Stunlock.Network.NetBitWriter.WriteByte()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferOut
	System.Void Write(System.Int32 source)
		System.Int32 m_bitLength = this.m_bitLength
		m_bitLength += 32

		System.Boolean boolean = this.BufferOverflowCheck(m_bitLength) //(Int32 numberOfBits)

		if (boolean == False)

		    System.Int32 int32 = Stunlock.Network.NetBitWriter.WriteUInt32()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferOut
	System.Void Write(System.UInt32 source)
		System.Int32 m_bitLength = this.m_bitLength
		m_bitLength += 32

		System.Boolean boolean = this.BufferOverflowCheck(m_bitLength) //(Int32 numberOfBits)

		if (boolean == False)

		    System.Int32 int32 = Stunlock.Network.NetBitWriter.WriteUInt32()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferOut
	System.Void Write(System.UInt32 source, System.Int32 numberOfBits)
		System.Int32 m_bitLength = this.m_bitLength
		m_bitLength += numberOfBits

		System.Boolean boolean = this.BufferOverflowCheck(m_bitLength) //(Int32 numberOfBits)

		if (boolean == False)
		    m_bitLength = numberOfBits

		    System.Int32 int32 = Stunlock.Network.NetBitWriter.WriteUInt32()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferOut
	System.Void Write(System.UInt64 source)
		System.Int32 m_bitLength = this.m_bitLength
		m_bitLength += 64

		System.Boolean boolean = this.BufferOverflowCheck(m_bitLength) //(Int32 numberOfBits)

		if (boolean == False)

		    System.Int32 int32 = Stunlock.Network.NetBitWriter.WriteUInt64()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferOut
	System.Void Write(System.UInt64 source, System.Int32 numberOfBits)
		System.Int32 m_bitLength = this.m_bitLength
		m_bitLength += numberOfBits

		System.Boolean boolean = this.BufferOverflowCheck(m_bitLength) //(Int32 numberOfBits)

		if (boolean == False)
		    m_bitLength = numberOfBits

		    System.Int32 int32 = Stunlock.Network.NetBitWriter.WriteUInt64()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferOut
	System.Void Write(System.Int64 source)
		System.Int32 m_bitLength = this.m_bitLength
		m_bitLength += 64

		System.Boolean boolean = this.BufferOverflowCheck(m_bitLength) //(Int32 numberOfBits)

		if (boolean == False)

		    System.Int32 int32 = Stunlock.Network.NetBitWriter.WriteUInt64()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferOut
	System.Void Write(System.Single source)
		System.Int32 m_bitLength = this.m_bitLength
		m_bitLength += 32

		System.Boolean boolean = this.BufferOverflowCheck(m_bitLength) //(Int32 numberOfBits)

		if (boolean == False)

		    System.Int32 int32 = Stunlock.Network.NetBitWriter.WriteUInt32()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferOut
	System.Void Write(System.Double source)
		System.Int32 m_bitLength = this.m_bitLength
		m_bitLength += 64

		System.Boolean boolean = this.BufferOverflowCheck(m_bitLength) //(Int32 numberOfBits)

		if (boolean == False)

		    System.Int32 int32 = Stunlock.Network.NetBitWriter.WriteUInt64()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferOut
	System.Int32 WriteVariableUInt32(System.UInt32 value)
		System.Int64 local2 = 1
		System.Int32 m_bitLength = this.m_bitLength
		m_bitLength += 8

		System.Boolean boolean = this.BufferOverflowCheck(m_bitLength) //(Int32 numberOfBits)

		if (boolean == False)
		    System.Int32 m_bitLength2 = this.m_bitLength
		    System.Int64 local8 = 8
		    local8 -= m_bitLength2
		    m_bitLength2.m_value = m_bitLength2
		    m_bitLength2. = value
		    System.Int64 local11 = 8
		    local11 -= local7
		    System.Int64 local12 = 255
		    local7. = local12
		endif
        
		local2 += 1

		if (value < 128)

		    this.Write(value) //(Byte source)
		    return local2



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferOut
	System.Int32 WriteVariableInt32(System.Int32 value)
		value += value

		System.Int32 int32 = this.WriteVariableUInt32(value) //(UInt32 value)
		return int32



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferOut
	System.Void WriteSignedSingle(System.Single value, System.Int32 numberOfBits)
		System.Int32 m_bitLength = this.m_bitLength
		m_bitLength += numberOfBits

		System.Boolean boolean = this.BufferOverflowCheck(m_bitLength) //(Int32 numberOfBits)

		if (boolean == False)
		    System.Single local10 = value * 0.5

		    System.Int32 int32 = Stunlock.Network.NetBitWriter.WriteUInt32()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferOut
	System.Void WriteRangedSingle(System.Single value, System.Single min, System.Single max, System.Int32 numberOfBits)
		System.Int32 m_bitLength = this.m_bitLength
		m_bitLength += constant1

		System.Boolean boolean = this.BufferOverflowCheck(m_bitLength) //(Int32 numberOfBits)

		if (boolean == False)

		    System.Int32 int32 = Stunlock.Network.NetBitWriter.WriteUInt32()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferOut
	System.Int32 WriteRangedInteger(System.Int32 min, System.Int32 max, System.Int32 value)
		max -= min
		System.Int64 local4 = 1
		local4 += 1
		System.Int32 m_bitLength = this.m_bitLength
		m_bitLength += local4

		System.Boolean boolean = this.BufferOverflowCheck(m_bitLength) //(Int32 numberOfBits)

		if (boolean == False)
		    value -= min

		    System.Int32 int32 = Stunlock.Network.NetBitWriter.WriteUInt32()
		endif
        
		return local4



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferOut
	System.Void Write(System.String source, Unity.Collections.Allocator tempAllocator)
		System.Int32 local3 = tempAllocator.value__
		ulong local4 = 0

		[instruction error - managed method being called is null]

		if (local4 == 0)
		    ulong local6 = 0

		    System.Text.Encoding uTF8 = System.Text.Encoding.UTF8

		    System.Byte[] bytes = uTF8.GetBytes(source) //(String s)

		    ..ctor()
		    local4 += 1

		    System.Boolean boolean = this.BufferOverflowCheck()

		    if (boolean == False)

		        System.Int32 int32 = this.WriteVariableUInt32(local4) //(UInt32 value)

		        this.Write(local4) //(NativeArray`1 source)
		    endif
            
		    throw new System.MissingMethodException()
		    return
		endif
        
		ulong local17 = 0

		this.Write(local17) //(Byte source)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferOut
	System.Void WritePadBits()
		System.Int32 m_bitLength = this.m_bitLength
		m_bitLength += 7
		this.m_bitLength = m_bitLength

		System.Boolean boolean = this.BufferOverflowCheck(m_bitLength) //(Int32 numberOfBits)
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferOut
	System.Void WriteArray(Unity.Collections.NativeArray`1<T> data)

		this.WriteBytes()
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferOut
	System.Void WriteBytes(System.Void* data, System.Int32 bytesToWrite)
		System.Int32 m_bitLength = this.m_bitLength
		m_bitLength += 7
		this.m_bitLength = m_bitLength

		System.Boolean boolean = this.BufferOverflowCheck(m_bitLength) //(Int32 numberOfBits)
		System.Int32 m_bitLength2 = this.m_bitLength
		m_bitLength2 += 

		System.Boolean boolean2 = this.BufferOverflowCheck(m_bitLength2) //(Int32 numberOfBits)

		if (boolean2 == False)

		    System.Void* unsafePtr = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafePtr<System.Byte>()
		    System.Int32 m_bitLength3 = this.m_bitLength
		    m_bitLength3 += 7
		    m_bitLength3 += unsafePtr

		    Unity.Collections.LowLevel.Unsafe.UnsafeUtility.MemCpy()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBufferOut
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


