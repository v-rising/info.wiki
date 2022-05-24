Type: NetBuffer


	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Byte[] PeekDataBuffer()
		System.Byte[] m_data = this.m_data
		return m_data



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Boolean PeekBoolean()
		System.Int32 m_readPosition = this.m_readPosition
		System.Byte[] m_data = this.m_data
		System.Int32 1 = 1

		System.Byte byte = Lidgren.Network.NetBitWriter.ReadByte(m_data, 1, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		System.Boolean local5 = byte != constant2
		return local5



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Byte PeekByte()
		System.Int32 m_readPosition = this.m_readPosition
		System.Byte[] m_data = this.m_data
		System.Int32 8 = 8

		System.Byte byte = Lidgren.Network.NetBitWriter.ReadByte(m_data, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		return byte



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.SByte PeekSByte()
		System.Int32 m_readPosition = this.m_readPosition
		System.Byte[] m_data = this.m_data
		System.Int32 8 = 8

		System.Byte byte = Lidgren.Network.NetBitWriter.ReadByte(m_data, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		return byte



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Byte PeekByte(System.Int32 numberOfBits)
		System.Int32 m_readPosition = this.m_readPosition
		System.Byte[] m_data = this.m_data

		System.Byte byte = Lidgren.Network.NetBitWriter.ReadByte(m_data, numberOfBits, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		return byte



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Byte[] PeekBytes(System.Int32 numberOfBytes)
		System.Byte[] local2 = new System.Byte[numberOfBytes]
		System.Int32 m_readPosition = this.m_readPosition
		System.Byte[] m_data = this.m_data
		ulong local5 = 0

		Lidgren.Network.NetBitWriter.ReadBytes(m_data, numberOfBytes, m_readPosition, local2, local5) //(Byte[] fromBuffer, Int32 numberOfBytes, Int32 readBitOffset, Byte[] destination, Int32 destinationByteOffset)
		return local2



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void PeekBytes(System.Byte[] into, System.Int32 offset, System.Int32 numberOfBytes)
		System.Int32 m_readPosition = this.m_readPosition
		System.Byte[] m_data = this.m_data

		Lidgren.Network.NetBitWriter.ReadBytes(m_data, numberOfBytes, m_readPosition, into, offset) //(Byte[] fromBuffer, Int32 numberOfBytes, Int32 readBitOffset, Byte[] destination, Int32 destinationByteOffset)
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Int16 PeekInt16()
		System.Byte[] m_data = this.m_data
		System.Int32 m_readPosition = this.m_readPosition
		System.Int32 8 = 8

		System.Byte byte = Lidgren.Network.NetBitWriter.ReadByte(m_data, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		System.Int32 8 = 8

		System.Byte byte2 = Lidgren.Network.NetBitWriter.ReadByte(m_data, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		return byte2



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.UInt16 PeekUInt16()
		System.Byte[] m_data = this.m_data
		System.Int32 m_readPosition = this.m_readPosition
		System.Int32 8 = 8

		System.Byte byte = Lidgren.Network.NetBitWriter.ReadByte(m_data, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		System.Int32 8 = 8

		System.Byte byte2 = Lidgren.Network.NetBitWriter.ReadByte(m_data, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		return byte2



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Int32 PeekInt32()
		System.Int32 m_readPosition = this.m_readPosition
		System.Byte[] m_data = this.m_data
		System.Int32 32 = 32

		System.UInt32 uInt32 = Lidgren.Network.NetBitWriter.ReadUInt32(m_data, 32, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		return uInt32



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Int32 PeekInt32(System.Int32 numberOfBits)
		System.Int32 m_readPosition = this.m_readPosition
		System.Byte[] m_data = this.m_data

		System.UInt32 uInt32 = Lidgren.Network.NetBitWriter.ReadUInt32(m_data, numberOfBits, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)

		if (numberOfBits != 32)
		    System.Int32 local6 = numberOfBits - 1
		    System.Int64 local7 = 1

		    if (uInt32 != local7)
		        local7 -= numberOfBits
		        System.Int64 local8 = 0xFFFFFFFF
		        return local8
		    endif
            
		    return uInt32



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.UInt32 PeekUInt32()
		System.Int32 m_readPosition = this.m_readPosition
		System.Byte[] m_data = this.m_data
		System.Int32 32 = 32

		System.UInt32 uInt32 = Lidgren.Network.NetBitWriter.ReadUInt32(m_data, 32, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		return uInt32



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.UInt32 PeekUInt32(System.Int32 numberOfBits)
		System.Int32 m_readPosition = this.m_readPosition
		System.Byte[] m_data = this.m_data

		System.UInt32 uInt32 = Lidgren.Network.NetBitWriter.ReadUInt32(m_data, numberOfBits, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		return uInt32



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.UInt64 PeekUInt64()
		System.Int32 m_readPosition = this.m_readPosition
		System.Byte[] m_data = this.m_data
		System.Int32 32 = 32

		System.UInt32 uInt32 = Lidgren.Network.NetBitWriter.ReadUInt32(m_data, 32, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		System.Byte[] m_data2 = this.m_data
		System.Int32 m_readPosition2 = this.m_readPosition
		System.Int32 8 = 8

		System.Byte byte = Lidgren.Network.NetBitWriter.ReadByte(m_data2, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		m_readPosition2 += 40
		m_readPosition = m_readPosition2
		System.Int32 8 = 8

		System.Byte byte2 = Lidgren.Network.NetBitWriter.ReadByte(m_data2, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		System.Int32 8 = 8

		System.Byte byte3 = Lidgren.Network.NetBitWriter.ReadByte(m_data2, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		System.Int32 8 = 8

		System.Byte byte4 = Lidgren.Network.NetBitWriter.ReadByte(m_data2, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		byte4 += uInt32
		return byte4



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Int64 PeekInt64()
		System.Int32 m_readPosition = this.m_readPosition
		System.Byte[] m_data = this.m_data
		System.Int32 32 = 32

		System.UInt32 uInt32 = Lidgren.Network.NetBitWriter.ReadUInt32(m_data, 32, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		System.Byte[] m_data2 = this.m_data
		System.Int32 m_readPosition2 = this.m_readPosition
		System.Int32 8 = 8

		System.Byte byte = Lidgren.Network.NetBitWriter.ReadByte(m_data2, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		m_readPosition2 += 40
		m_readPosition = m_readPosition2
		System.Int32 8 = 8

		System.Byte byte2 = Lidgren.Network.NetBitWriter.ReadByte(m_data2, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		System.Int32 8 = 8

		System.Byte byte3 = Lidgren.Network.NetBitWriter.ReadByte(m_data2, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		System.Int32 8 = 8

		System.Byte byte4 = Lidgren.Network.NetBitWriter.ReadByte(m_data2, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		byte4 += uInt32
		return byte4



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.UInt64 PeekUInt64(System.Int32 numberOfBits)
		System.Byte[] m_data = this.m_data
		System.Int32 m_readPosition = this.m_readPosition

		if (numberOfBits > 32)
		    System.Int32 32 = 32

		    System.UInt32 uInt32 = Lidgren.Network.NetBitWriter.ReadUInt32(m_data, 32, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		    System.Int32 m_readPosition2 = this.m_readPosition
		    System.Byte[] m_data2 = this.m_data
		    m_readPosition2 += 32

		    System.UInt32 uInt322 = Lidgren.Network.NetBitWriter.ReadUInt32(m_data2, 32, m_readPosition2) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		    return uInt322
		endif
        

		System.UInt32 uInt323 = Lidgren.Network.NetBitWriter.ReadUInt32(m_data, numberOfBits, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		return uInt323



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Int64 PeekInt64(System.Int32 numberOfBits)
		System.Byte[] m_data = this.m_data
		System.Int32 m_readPosition = this.m_readPosition

		if (numberOfBits > 32)
		    System.Int32 32 = 32

		    System.UInt32 uInt32 = Lidgren.Network.NetBitWriter.ReadUInt32(m_data, 32, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		    System.Int32 m_readPosition2 = this.m_readPosition
		    System.Byte[] m_data2 = this.m_data
		    m_readPosition2 += 32

		    System.UInt32 uInt322 = Lidgren.Network.NetBitWriter.ReadUInt32(m_data2, 32, m_readPosition2) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		    return uInt322
		endif
        

		System.UInt32 uInt323 = Lidgren.Network.NetBitWriter.ReadUInt32(m_data, numberOfBits, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		return uInt323



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Single PeekFloat()
		System.Int32 m_readPosition = this.m_readPosition

		if (m_readPosition != 7)
		    System.Byte[] local2 = new System.Byte[4]
		    System.Int32 m_readPosition2 = this.m_readPosition
		    ulong local4 = 0
		    System.Byte[] m_data = this.m_data
		    System.Int32 4 = 4

		    Lidgren.Network.NetBitWriter.ReadBytes(m_data, 4, m_readPosition2, local2, local4) //(Byte[] fromBuffer, Int32 numberOfBytes, Int32 readBitOffset, Byte[] destination, Int32 destinationByteOffset)
		else
		    System.Byte[] m_data2 = this.m_data
		endif
        

		System.Single single = System.BitConverter.ToSingle(m_data2, m_readPosition) //(Byte[] value, Int32 startIndex)
		return single



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Single PeekSingle()
		System.Int32 m_readPosition = this.m_readPosition

		if (m_readPosition != 7)
		    System.Byte[] local2 = new System.Byte[4]
		    System.Int32 m_readPosition2 = this.m_readPosition
		    System.Byte[] m_data = this.m_data
		    ulong local5 = 0
		    System.Int32 4 = 4

		    Lidgren.Network.NetBitWriter.ReadBytes(m_data, 4, m_readPosition2, local2, local5) //(Byte[] fromBuffer, Int32 numberOfBytes, Int32 readBitOffset, Byte[] destination, Int32 destinationByteOffset)
		    ulong local6 = 0

		    System.Single single = System.BitConverter.ToSingle(local2, local6) //(Byte[] value, Int32 startIndex)
		    return single
		endif
        
		System.Byte[] m_data2 = this.m_data

		System.Single single2 = System.BitConverter.ToSingle(m_data2, m_readPosition) //(Byte[] value, Int32 startIndex)
		return single2



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Double PeekDouble()
		System.Int32 m_readPosition = this.m_readPosition

		if (m_readPosition != 7)
		    System.Byte[] local2 = new System.Byte[8]
		    System.Int32 m_readPosition2 = this.m_readPosition
		    System.Byte[] m_data = this.m_data
		    ulong local5 = 0
		    System.Int32 8 = 8

		    Lidgren.Network.NetBitWriter.ReadBytes(m_data, 8, m_readPosition2, local2, local5) //(Byte[] fromBuffer, Int32 numberOfBytes, Int32 readBitOffset, Byte[] destination, Int32 destinationByteOffset)
		    ulong local6 = 0

		    System.Double double = System.BitConverter.ToDouble(local2, local6) //(Byte[] value, Int32 startIndex)
		    return double
		endif
        
		System.Byte[] m_data2 = this.m_data

		System.Double double2 = System.BitConverter.ToDouble(m_data2, m_readPosition) //(Byte[] value, Int32 startIndex)
		return double2



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.String PeekString()
		System.Int32 m_readPosition = this.m_readPosition

		System.String string = this.ReadString()
		this.m_readPosition = m_readPosition
		return string



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void ReadAllFields(System.Object target)
		System.Int32 54 = 54

		this.ReadAllFields(target, 54) //(Object target, BindingFlags flags)
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void ReadAllFields(System.Object target, System.Reflection.BindingFlags flags)
		System.Int32 local3 = flags.value__
		ulong local4 = 0

		System.Type type = target.GetType()

		System.Reflection.FieldInfo[] fields = type.GetFields()

		Lidgren.Network.NetUtility.SortMembersList(fields) //(MemberInfo[] list)
		System.Int32 length = fields.Length

		if (local4 < length)
		    System.Reflection.FieldInfo fieldInfo = fields[local4]
		    System.Collections.Generic.Dictionary`2<System.Type,System.Reflection.MethodInfo> s_readMethods = Lidgren.Network.NetBuffer.s_readMethods

		    System.Type fieldType = fieldInfo.FieldType

		    System.Boolean boolean = s_readMethods.TryGetValue(fieldType, local4) //(TKey key, TValue& value)

		    if (boolean != False)

		        System.Object object = local4.Invoke()

		        fieldInfo.SetValue(target, object) //(Object obj, Object value)
		    endif
            
		    local4 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void ReadAllProperties(System.Object target)
		System.Int32 54 = 54

		this.ReadAllProperties(target, 54) //(Object target, BindingFlags flags)
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void ReadAllProperties(System.Object target, System.Reflection.BindingFlags flags)
		System.Int32 local3 = flags.value__
		ulong local4 = 0

		System.Type type = target.GetType()

		System.Reflection.PropertyInfo[] properties = type.GetProperties()

		Lidgren.Network.NetUtility.SortMembersList(properties) //(MemberInfo[] list)
		System.Int32 length = properties.Length

		if (local4 < length)
		    System.Reflection.PropertyInfo propertyInfo = properties[local4]
		    System.Collections.Generic.Dictionary`2<System.Type,System.Reflection.MethodInfo> s_readMethods = Lidgren.Network.NetBuffer.s_readMethods

		    System.Type propertyType = propertyInfo.PropertyType

		    System.Boolean boolean = s_readMethods.TryGetValue(propertyType, local4) //(TKey key, TValue& value)

		    if (boolean != False)

		        System.Object object = local4.Invoke()

		        System.Reflection.MethodInfo setMethod = propertyInfo.GetSetMethod()
		        ulong local20 = 0

		        System.Boolean boolean2 = System.Reflection.MethodInfo.op_Inequality(setMethod, local20) //(MethodInfo left, MethodInfo right)

		        if (boolean2 != False)
		            System.Object[] local22 = new System.Object[1]
		            local22[0] = object

		            System.Object object2 = setMethod.Invoke(target, local22) //(Object obj, Object[] parameters)
		        endif
                
		        local4 += 1
		    endif
            
		    return
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Boolean ReadBoolean()
		System.Int32 m_readPosition = this.m_readPosition
		System.Byte[] m_data = this.m_data
		System.Int32 1 = 1

		System.Byte byte = Lidgren.Network.NetBitWriter.ReadByte(m_data, 1, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		System.Boolean local5 = byte != constant2
		return local5



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Byte ReadByte()
		System.Int32 m_readPosition = this.m_readPosition
		System.Byte[] m_data = this.m_data
		System.Int32 8 = 8

		System.Byte byte = Lidgren.Network.NetBitWriter.ReadByte(m_data, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		return byte



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Boolean ReadByte(System.Byte& result)
		System.Int32 m_bitLength = this.m_bitLength
		System.Int32 m_readPosition = this.m_readPosition
		m_bitLength -= m_readPosition
		System.Byte[] m_data = this.m_data
		System.Int32 8 = 8

		System.Byte byte = Lidgren.Network.NetBitWriter.ReadByte(m_data, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		result.m_value = byte
		System.Int64 local7 = 1
		return local7
		ulong local8 = 0
		return local8



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.SByte ReadSByte()
		System.Int32 m_readPosition = this.m_readPosition
		System.Byte[] m_data = this.m_data
		System.Int32 8 = 8

		System.Byte byte = Lidgren.Network.NetBitWriter.ReadByte(m_data, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		return byte



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Byte ReadByte(System.Int32 numberOfBits)
		System.Int32 m_readPosition = this.m_readPosition
		System.Byte[] m_data = this.m_data

		System.Byte byte = Lidgren.Network.NetBitWriter.ReadByte(m_data, numberOfBits, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		return byte



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Byte[] ReadBytes(System.Int32 numberOfBytes)
		System.Byte[] local2 = new System.Byte[numberOfBytes]
		System.Int32 m_readPosition = this.m_readPosition
		System.Byte[] m_data = this.m_data
		ulong local5 = 0

		Lidgren.Network.NetBitWriter.ReadBytes(m_data, numberOfBytes, m_readPosition, local2, local5) //(Byte[] fromBuffer, Int32 numberOfBytes, Int32 readBitOffset, Byte[] destination, Int32 destinationByteOffset)
		return local2



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Boolean ReadBytes(System.Int32 numberOfBytes, System.Byte[]& result)
		System.Int32 m_bitLength = this.m_bitLength
		m_bitLength += 7
		System.Byte[] local4 = new System.Byte[numberOfBytes]
		result.m_value = local4
		ulong local5 = 0
		System.Byte[] m_data = this.m_data

		Lidgren.Network.NetBitWriter.ReadBytes()
		ulong local9 = 0
		result.m_value = local9
		ulong local11 = 0
		return local11



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void ReadBytes(System.Byte[] into, System.Int32 offset, System.Int32 numberOfBytes)
		System.Int32 m_readPosition = this.m_readPosition
		System.Byte[] m_data = this.m_data

		Lidgren.Network.NetBitWriter.ReadBytes(m_data, numberOfBytes, m_readPosition, into, offset) //(Byte[] fromBuffer, Int32 numberOfBytes, Int32 readBitOffset, Byte[] destination, Int32 destinationByteOffset)
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void ReadBits(System.Byte[] into, System.Int32 offset, System.Int32 numberOfBits)
		System.Int32 m_readPosition = this.m_readPosition
		numberOfBits += into
		System.Byte[] m_data = this.m_data
		numberOfBits -= 

		Lidgren.Network.NetBitWriter.ReadBytes(m_data, numberOfBits, m_readPosition, into, offset) //(Byte[] fromBuffer, Int32 numberOfBytes, Int32 readBitOffset, Byte[] destination, Int32 destinationByteOffset)
		System.Int32 m_readPosition2 = this.m_readPosition
		m_readPosition2 += 
		this.m_readPosition = m_readPosition2

		if (numberOfBits > 0)
		    System.Byte[] m_data2 = this.m_data

		    System.Byte byte = Lidgren.Network.NetBitWriter.ReadByte(m_data2, numberOfBits, m_readPosition2) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		    m_data2[0] = byte
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Int16 ReadInt16()
		System.Byte[] m_data = this.m_data
		System.Int32 m_readPosition = this.m_readPosition
		System.Int32 8 = 8

		System.Byte byte = Lidgren.Network.NetBitWriter.ReadByte(m_data, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		System.Int32 8 = 8

		System.Byte byte2 = Lidgren.Network.NetBitWriter.ReadByte(m_data, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		return byte2



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.UInt16 ReadUInt16()
		System.Byte[] m_data = this.m_data
		System.Int32 m_readPosition = this.m_readPosition
		System.Int32 8 = 8

		System.Byte byte = Lidgren.Network.NetBitWriter.ReadByte(m_data, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		System.Int32 8 = 8

		System.Byte byte2 = Lidgren.Network.NetBitWriter.ReadByte(m_data, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		return byte2



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Int32 ReadInt32()
		System.Int32 m_readPosition = this.m_readPosition
		System.Byte[] m_data = this.m_data
		System.Int32 32 = 32

		System.UInt32 uInt32 = Lidgren.Network.NetBitWriter.ReadUInt32(m_data, 32, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		return uInt32



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Boolean ReadInt32(System.Int32& result)
		System.Int32 m_bitLength = this.m_bitLength
		System.Int32 m_readPosition = this.m_readPosition
		m_bitLength -= m_readPosition
		System.Byte[] m_data = this.m_data
		System.Int32 32 = 32

		System.UInt32 uInt32 = Lidgren.Network.NetBitWriter.ReadUInt32(m_data, 32, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		result.m_value = uInt32
		System.Int64 local7 = 1
		return local7
		ulong local8 = 0
		return local8



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Int32 ReadInt32(System.Int32 numberOfBits)
		System.Int32 m_readPosition = this.m_readPosition
		System.Byte[] m_data = this.m_data

		System.UInt32 uInt32 = Lidgren.Network.NetBitWriter.ReadUInt32(m_data, numberOfBits, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)

		if (numberOfBits != 32)
		    System.Int32 local6 = numberOfBits - 1
		    System.Int64 local7 = 1

		    if (uInt32 != local7)
		        local7 -= numberOfBits
		        System.Int64 local8 = 0xFFFFFFFF
		        return local8
		    endif
            
		    return uInt32



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.UInt32 ReadUInt32()
		System.Int32 m_readPosition = this.m_readPosition
		System.Byte[] m_data = this.m_data
		System.Int32 32 = 32

		System.UInt32 uInt32 = Lidgren.Network.NetBitWriter.ReadUInt32(m_data, 32, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		return uInt32



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Boolean ReadUInt32(System.UInt32& result)
		System.Int32 m_bitLength = this.m_bitLength
		System.Int32 m_readPosition = this.m_readPosition
		m_bitLength -= m_readPosition
		System.Byte[] m_data = this.m_data
		System.Int32 32 = 32

		System.UInt32 uInt32 = Lidgren.Network.NetBitWriter.ReadUInt32(m_data, 32, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		result.m_value = uInt32
		System.Int64 local7 = 1
		return local7
		ulong local8 = 0
		return local8



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.UInt32 ReadUInt32(System.Int32 numberOfBits)
		System.Int32 m_readPosition = this.m_readPosition
		System.Byte[] m_data = this.m_data

		System.UInt32 uInt32 = Lidgren.Network.NetBitWriter.ReadUInt32(m_data, numberOfBits, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		return uInt32



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.UInt64 ReadUInt64()
		System.Int32 m_readPosition = this.m_readPosition
		System.Byte[] m_data = this.m_data
		System.Int32 32 = 32

		System.UInt32 uInt32 = Lidgren.Network.NetBitWriter.ReadUInt32(m_data, 32, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		System.Int32 m_readPosition2 = this.m_readPosition
		System.Byte[] m_data2 = this.m_data
		System.Int32 32 = 32

		System.UInt32 uInt322 = Lidgren.Network.NetBitWriter.ReadUInt32(m_data2, 32, m_readPosition2) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		uInt322 += uInt32
		return uInt322



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Int64 ReadInt64()
		System.Int32 m_readPosition = this.m_readPosition
		System.Byte[] m_data = this.m_data
		System.Int32 32 = 32

		System.UInt32 uInt32 = Lidgren.Network.NetBitWriter.ReadUInt32(m_data, 32, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		System.Int32 m_readPosition2 = this.m_readPosition
		System.Byte[] m_data2 = this.m_data
		System.Int32 32 = 32

		System.UInt32 uInt322 = Lidgren.Network.NetBitWriter.ReadUInt32(m_data2, 32, m_readPosition2) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		uInt322 += uInt32
		return uInt322



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.UInt64 ReadUInt64(System.Int32 numberOfBits)
		System.Byte[] m_data = this.m_data
		System.Int32 m_readPosition = this.m_readPosition

		if (numberOfBits > 32)
		    System.Int32 32 = 32

		    System.UInt32 uInt32 = Lidgren.Network.NetBitWriter.ReadUInt32(m_data, 32, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		    System.Int32 m_readPosition2 = this.m_readPosition
		    System.Byte[] m_data2 = this.m_data
		    m_readPosition2 += 32

		    System.UInt32 uInt322 = Lidgren.Network.NetBitWriter.ReadUInt32(m_data2, 32, m_readPosition2) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		    return uInt322
		endif
        

		System.UInt32 uInt323 = Lidgren.Network.NetBitWriter.ReadUInt32(m_data, numberOfBits, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		return uInt323



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Int64 ReadInt64(System.Int32 numberOfBits)

		System.UInt64 uInt64 = this.ReadUInt64(numberOfBits) //(Int32 numberOfBits)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Single ReadFloat()

		System.Single single = this.ReadSingle()
		return single



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Single ReadSingle()
		System.Int32 m_readPosition = this.m_readPosition

		if (m_readPosition != 7)

		    System.Object object = System.Threading.Interlocked.Exchange()

		    if (object != 0)

		        if (object == 0)
                    goto INSN_1850B6BB5
                endif
		    else
		        System.Int64 local5 = 64
		        System.Byte[] local6 = new System.Byte[64]
		    endif
            
		    System.Int32 m_readPosition2 = this.m_readPosition
		    ulong local8 = 0
		    System.Byte[] m_data = this.m_data
		    System.Int32 4 = 4

		    Lidgren.Network.NetBitWriter.ReadBytes(m_data, 4, m_readPosition2, local6, local8) //(Byte[] fromBuffer, Int32 numberOfBytes, Int32 readBitOffset, Byte[] destination, Int32 destinationByteOffset)
		    ulong local11 = 0

		    System.Single single = System.BitConverter.ToSingle(local6, local11) //(Byte[] value, Int32 startIndex)
		    Lidgren.Network.NetBuffer.s_buffer = local6
		    return single
		endif
        
		System.Byte[] m_data2 = this.m_data

		System.Single single2 = System.BitConverter.ToSingle(m_data2, m_readPosition) //(Byte[] value, Int32 startIndex)
		return single2

		INSN_1850B6BB5:



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Boolean ReadSingle(System.Single& result)
		System.Int32 m_bitLength = this.m_bitLength
		System.Int32 m_readPosition = this.m_readPosition
		m_bitLength -= m_readPosition

		if (m_readPosition != 7)

		    System.Object object = System.Threading.Interlocked.Exchange()

		    if (object != 0)

		        if (object == 0)
                    goto INSN_1850B69E8
                endif
		    else
		        System.Int64 local7 = 64
		        System.Byte[] local8 = new System.Byte[64]
		    endif
            
		    System.Int32 m_readPosition2 = this.m_readPosition
		    ulong local10 = 0
		    System.Byte[] m_data = this.m_data
		    System.Int32 4 = 4

		    Lidgren.Network.NetBitWriter.ReadBytes(m_data, 4, m_readPosition2, local8, local10) //(Byte[] fromBuffer, Int32 numberOfBytes, Int32 readBitOffset, Byte[] destination, Int32 destinationByteOffset)
		    ulong local13 = 0

		    System.Single single = System.BitConverter.ToSingle(local8, local13) //(Byte[] value, Int32 startIndex)
		    result.m_value = single
		    Lidgren.Network.NetBuffer.s_buffer = local8
		    System.Int64 local15 = 1
		    return local15
		endif
        
		System.Byte[] m_data2 = this.m_data

		System.Single single2 = System.BitConverter.ToSingle(m_data2, m_readPosition) //(Byte[] value, Int32 startIndex)
		result.m_value = single2
		ulong local20 = 0
		result.m_value = local20
		return local20

		INSN_1850B69E8:



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Double ReadDouble()
		System.Int32 m_readPosition = this.m_readPosition

		if (m_readPosition != 7)

		    System.Object object = System.Threading.Interlocked.Exchange()

		    if (object != 0)

		        if (object == 0)
                    goto INSN_1850B62C5
                endif
		    else
		        System.Int64 local5 = 64
		        System.Byte[] local6 = new System.Byte[64]
		    endif
            
		    System.Int32 m_readPosition2 = this.m_readPosition
		    ulong local8 = 0
		    System.Byte[] m_data = this.m_data
		    System.Int32 8 = 8

		    Lidgren.Network.NetBitWriter.ReadBytes(m_data, 8, m_readPosition2, local6, local8) //(Byte[] fromBuffer, Int32 numberOfBytes, Int32 readBitOffset, Byte[] destination, Int32 destinationByteOffset)
		    ulong local11 = 0

		    System.Double double = System.BitConverter.ToDouble(local6, local11) //(Byte[] value, Int32 startIndex)
		    Lidgren.Network.NetBuffer.s_buffer = local6
		    return double
		endif
        
		System.Byte[] m_data2 = this.m_data

		System.Double double2 = System.BitConverter.ToDouble(m_data2, m_readPosition) //(Byte[] value, Int32 startIndex)
		return double2

		INSN_1850B62C5:



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.UInt32 ReadVariableUInt32()
		System.Int32 m_readPosition = this.m_readPosition
		ulong local2 = 0
		System.Int32 m_bitLength = this.m_bitLength
		m_bitLength -= m_readPosition
		System.Byte[] m_data = this.m_data
		System.Int32 8 = 8

		System.Byte byte = Lidgren.Network.NetBitWriter.ReadByte(m_data, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		local2 += 7
		return local2



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Boolean ReadVariableUInt32(System.UInt32& result)
		System.Int32 m_readPosition = this.m_readPosition
		ulong local3 = 0
		System.Int32 m_bitLength = this.m_bitLength
		m_bitLength -= m_readPosition
		System.Byte[] m_data = this.m_data
		System.Int32 8 = 8

		System.Byte byte = Lidgren.Network.NetBitWriter.ReadByte(m_data, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		System.Int32 m_readPosition2 = this.m_readPosition
		m_readPosition2 += 8
		this.m_readPosition = m_readPosition2
		local3 += 7
		ulong local10 = 0
		result.m_value = local3
		return local10



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Int32 ReadVariableInt32()
		System.Int32 m_readPosition = this.m_readPosition
		ulong local2 = 0
		System.Int32 m_bitLength = this.m_bitLength
		m_bitLength -= m_readPosition
		System.Byte[] m_data = this.m_data
		System.Int32 8 = 8

		System.Byte byte = Lidgren.Network.NetBitWriter.ReadByte(m_data, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		local2 += 7
		return local2



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Int64 ReadVariableInt64()
		System.Int32 m_readPosition = this.m_readPosition
		ulong local2 = 0
		System.Int32 m_bitLength = this.m_bitLength
		m_bitLength -= m_readPosition
		System.Byte[] m_data = this.m_data
		System.Int32 8 = 8

		System.Byte byte = Lidgren.Network.NetBitWriter.ReadByte(m_data, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		local2 += 7
		return local2



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.UInt64 ReadVariableUInt64()
		System.Int32 m_readPosition = this.m_readPosition
		ulong local2 = 0
		System.Int32 m_bitLength = this.m_bitLength
		m_bitLength -= m_readPosition
		System.Byte[] m_data = this.m_data
		System.Int32 8 = 8

		System.Byte byte = Lidgren.Network.NetBitWriter.ReadByte(m_data, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		local2 += 7
		return local2



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Single ReadSignedSingle(System.Int32 numberOfBits)
		System.Int32 m_readPosition = this.m_readPosition
		System.Byte[] m_data = this.m_data

		System.UInt32 uInt32 = Lidgren.Network.NetBitWriter.ReadUInt32(m_data, numberOfBits, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		ulong local6 = 0
		System.UInt32 local7 = uInt32 + 1
		return local6



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Single ReadUnitSingle(System.Int32 numberOfBits)
		System.Int32 m_readPosition = this.m_readPosition
		System.Byte[] m_data = this.m_data

		System.UInt32 uInt32 = Lidgren.Network.NetBitWriter.ReadUInt32(m_data, numberOfBits, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		ulong local6 = 0
		System.UInt32 local7 = uInt32 + 1
		return local6



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Single ReadRangedSingle(System.Single min, System.Single max, System.Int32 numberOfBits)
		System.Int32 m_readPosition = this.m_readPosition
		System.Byte[] m_data = this.m_data

		System.UInt32 uInt32 = Lidgren.Network.NetBitWriter.ReadUInt32(m_data, numberOfBits, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		ulong local8 = 0
		return local8



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Int32 ReadRangedInteger(System.Int32 min, System.Int32 max)
		max -= min

		[instruction error - managed method being called is null]
		System.Byte[] m_data = this.m_data

		System.UInt32 uInt32 = Lidgren.Network.NetBitWriter.ReadUInt32()
		uInt32 += min
		return uInt32



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Int64 ReadRangedInteger(System.Int64 min, System.Int64 max)
		max -= min

		System.Int32 int32 = Lidgren.Network.NetUtility.BitsToHoldUInt64(max) //(UInt64 value)

		System.UInt64 uInt64 = this.ReadUInt64(int32) //(Int32 numberOfBits)
		uInt64 += min
		return uInt64



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.String ReadString()
		System.Int32 m_readPosition = this.m_readPosition
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 m_bitLength = this.m_bitLength
		m_bitLength -= m_readPosition
		System.Byte[] m_data = this.m_data
		System.Int32 8 = 8

		System.Byte byte = Lidgren.Network.NetBitWriter.ReadByte(m_data, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		System.Int32 m_readPosition2 = this.m_readPosition
		m_readPosition2 += 8
		local3 += 7
		this.m_readPosition = m_readPosition2

		if (local2 > 0)
		    System.Int32 m_bitLength2 = this.m_bitLength
		    m_bitLength2 -= m_readPosition2

		    if (m_readPosition2 != 7)

		        if (local2 > 64)

		            System.Byte[] byteArray = this.ReadBytes(local2) //(Int32 numberOfBytes)
		            ulong local12 = 0

		            System.Text.Encoding uTF8 = System.Text.Encoding.UTF8
		            System.Int32 length = byteArray.Length
		            return uTF8
		        endif
                

		        System.Object object = System.Threading.Interlocked.Exchange()

		        if (object != 0)
                    goto INSN_1850B6F61
                endif
		        System.Byte[] local20 = new System.Byte[0]

		        INSN_1850B6F61:
		        System.Int32 m_readPosition3 = this.m_readPosition
		        System.Byte[] m_data2 = this.m_data

		        Lidgren.Network.NetBitWriter.ReadBytes(m_data2, local2, m_readPosition3, local20, local24) //(Byte[] fromBuffer, Int32 numberOfBytes, Int32 readBitOffset, Byte[] destination, Int32 destinationByteOffset)
		        ulong local25 = 0

		        System.Text.Encoding uTF82 = System.Text.Encoding.UTF8
		        Lidgren.Network.NetBuffer.s_buffer = local20
		        return uTF82
		    endif
            
		    ulong local29 = 0

		    System.Text.Encoding uTF83 = System.Text.Encoding.UTF8
		    System.Int32 m_readPosition4 = this.m_readPosition
		    System.Byte[] m_data3 = this.m_data

		    System.String string = uTF83.GetString(m_data3, m_readPosition4, local2) //(Byte[] bytes, Int32 index, Int32 count)
		    return string
		    ulong local35 = 0
		    return local35
		endif
        
		System.String empty = System.String.Empty
		return empty
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Boolean ReadString(System.String& result)
		System.Int32 m_readPosition = this.m_readPosition
		ulong local3 = 0
		System.Int32 m_bitLength = this.m_bitLength
		m_bitLength -= m_readPosition
		System.Byte[] m_data = this.m_data
		System.Int32 8 = 8

		System.Byte byte = Lidgren.Network.NetBitWriter.ReadByte(m_data, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		System.Int32 m_readPosition2 = this.m_readPosition
		m_readPosition2 += 8
		this.m_readPosition = m_readPosition2
		local3 += 7

		if (local3 != 0)
		    System.Int32 m_bitLength2 = this.m_bitLength
		    m_bitLength2 -= m_readPosition2

		    if (m_readPosition2 != 7)
		        System.Int32 m_bitLength3 = this.m_bitLength
		        System.Int32 m_readPosition3 = this.m_readPosition
		        m_bitLength3 -= m_readPosition3
		        m_bitLength3 += 7
		        System.Byte[] local12 = new System.Byte[local3]
		        System.Int32 m_readPosition4 = this.m_readPosition
		        System.Byte[] m_data2 = this.m_data

		        Lidgren.Network.NetBitWriter.ReadBytes(m_data2, local3, m_readPosition4, local12, local3) //(Byte[] fromBuffer, Int32 numberOfBytes, Int32 readBitOffset, Byte[] destination, Int32 destinationByteOffset)
		        ulong local15 = 0

		        System.Text.Encoding uTF8 = System.Text.Encoding.UTF8
		        System.Int32 length = local12.Length
		        result. = uTF8
		        System.String empty = System.String.Empty
		        result. = empty
		        ulong local23 = 0
		        return local23
		    endif
            
		    ulong local24 = 0

		    System.Text.Encoding uTF82 = System.Text.Encoding.UTF8
		    result. = uTF82
		endif
        
		System.String empty2 = System.String.Empty
		result. = empty2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Double ReadTime(Lidgren.Network.NetConnection connection, System.Boolean highPrecision)

		if (highPrecision != False)

		    System.Double double = this.ReadDouble()
		else

		    System.Single single = this.ReadSingle()
		endif
        

		if (connection == 0)
            goto INSN_1850B70C0
        endif
		return single

		INSN_1850B70C0:
		Lidgren.Network.NetException netException = new Lidgren.Network.NetException()

		netException..ctor("Cannot call ReadTime() on message without a connected sender (ie. unconnected messages)") //(String message)



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Net.IPEndPoint ReadIPEndPoint()
		System.Int32 m_readPosition = this.m_readPosition
		System.Byte[] m_data = this.m_data
		System.Int32 8 = 8

		System.Byte byte = Lidgren.Network.NetBitWriter.ReadByte(m_data, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)

		System.Byte[] byteArray = this.ReadBytes(byte) //(Int32 numberOfBytes)
		System.Byte[] m_data2 = this.m_data
		System.Int32 m_readPosition2 = this.m_readPosition
		System.Int32 8 = 8

		System.Byte byte2 = Lidgren.Network.NetBitWriter.ReadByte(m_data2, 8, m_readPosition2) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		System.Int32 8 = 8

		System.Byte byte3 = Lidgren.Network.NetBitWriter.ReadByte(m_data2, 8, m_readPosition2) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)

		System.Net.IPAddress iPAddress = Lidgren.Network.NetUtility.CreateAddressFromBytes(byteArray) //(Byte[] bytes)
		System.Net.IPEndPoint iPEndPoint = new System.Net.IPEndPoint()

		iPEndPoint..ctor(iPAddress, byte3) //(IPAddress address, Int32 port)
		return iPEndPoint



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void SkipPadBits()
		System.Int32 m_readPosition = this.m_readPosition
		m_readPosition += 7
		this.m_readPosition = m_readPosition
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void ReadPadBits()
		System.Int32 m_readPosition = this.m_readPosition
		m_readPosition += 7
		this.m_readPosition = m_readPosition
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void SkipPadBits(System.Int32 numberOfBits)
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void WriteAllFields(System.Object ob)
		System.Int32 54 = 54

		this.WriteAllFields(ob, 54) //(Object ob, BindingFlags flags)
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void WriteAllFields(System.Object ob, System.Reflection.BindingFlags flags)
		System.Int32 local3 = flags.value__
		ulong local4 = 0

		System.Type type = ob.GetType()

		System.Reflection.FieldInfo[] fields = type.GetFields()

		Lidgren.Network.NetUtility.SortMembersList(fields) //(MemberInfo[] list)
		System.Int32 length = fields.Length

		if (local4 < length)
		    System.Reflection.FieldInfo fieldInfo = fields[local4]

		    System.Object value = fieldInfo.GetValue(ob) //(Object obj)
		    System.Collections.Generic.Dictionary`2<System.Type,System.Reflection.MethodInfo> s_writeMethods = Lidgren.Network.NetBuffer.s_writeMethods

		    System.Type fieldType = fieldInfo.FieldType

		    System.Boolean boolean = s_writeMethods.TryGetValue(fieldType, local4) //(TKey key, TValue& value)

		    if (boolean == False)
                goto INSN_1850B76BE
            endif
		    System.Object[] local15 = new System.Object[1]
		    local15[0] = value

		    System.Object object = local4.Invoke(this, local15) //(Object obj, Object[] parameters)
		    local4 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()

		INSN_1850B76BE:

		System.DateTime dateTime = local3.System.IConvertible.ToDateTime()

		if (dateTime == 0)
            goto INSN_1850B770F
        endif
		throw new System.NullReferenceException()

		INSN_1850B770F:

		System.String string = System.String.Concat()
		Lidgren.Network.NetException netException = new Lidgren.Network.NetException()

		netException..ctor(string) //(String message)



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void WriteAllProperties(System.Object ob)
		System.Int32 54 = 54

		this.WriteAllProperties(ob, 54) //(Object ob, BindingFlags flags)
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void WriteAllProperties(System.Object ob, System.Reflection.BindingFlags flags)
		System.Int32 local3 = flags.value__
		ulong local4 = 0

		System.Type type = ob.GetType()

		System.Reflection.PropertyInfo[] properties = type.GetProperties()

		Lidgren.Network.NetUtility.SortMembersList(properties) //(MemberInfo[] list)
		System.Int32 length = properties.Length

		if (local4 < length)
		    System.Reflection.PropertyInfo propertyInfo = properties[local4]

		    System.Reflection.MethodInfo getMethod = propertyInfo.GetGetMethod()
		    ulong local14 = 0

		    System.Boolean boolean = System.Reflection.MethodInfo.op_Inequality(getMethod, local14) //(MethodInfo left, MethodInfo right)

		    if (boolean != False)

		        System.Object object = getMethod.Invoke()
		        System.Collections.Generic.Dictionary`2<System.Type,System.Reflection.MethodInfo> s_writeMethods = Lidgren.Network.NetBuffer.s_writeMethods

		        System.Type propertyType = propertyInfo.PropertyType

		        System.Boolean boolean2 = s_writeMethods.TryGetValue(propertyType, local4) //(TKey key, TValue& value)

		        if (boolean2 != False)
		            System.Object[] local22 = new System.Object[1]
		            local22[0] = object

		            System.Object object2 = local4.Invoke(this, local22) //(Object obj, Object[] parameters)
		        endif
                
		        local4 += 1
		    endif
            
		    return
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void EnsureBufferSize(System.Int32 numberOfBits)
		System.Byte[] m_data = this.m_data

		if (m_data != 0)

		    if (m_data.Length < numberOfBits)
		        numberOfBits += 4

		        System.Array.Resize<System.Byte>()
		        return
		    endif
            
		    numberOfBits += 4
		    System.Byte[] local3 = new System.Byte[numberOfBits]
		    this.m_data = local3
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void InternalEnsureBufferSize(System.Int32 numberOfBits)
		System.Byte[] m_data = this.m_data

		if (m_data != 0)

		    if (m_data.Length < numberOfBits)

		        System.Array.Resize<System.Byte>()
		        return
		    endif
            
		    System.Byte[] local3 = new System.Byte[numberOfBits]
		    this.m_data = local3
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void Write(System.Boolean value)
		System.Byte[] m_data = this.m_data

		if (m_data != 0)

		    if (m_data.Length < value)

		        System.Array.Resize<System.Byte>()
		    else
		        System.Byte[] local4 = new System.Byte[value]
		        this.m_data = local4
		    endif
            
		    System.Int32 m_bitLength = this.m_bitLength
		    System.Int64 local6 = 1
		    System.Byte[] m_data2 = this.m_data

		    Lidgren.Network.NetBitWriter.WriteByte(value, local6, m_data2, m_bitLength) //(Byte source, Int32 numberOfBits, Byte[] destination, Int32 destBitOffset)
		    return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void Write(System.Byte source)
		System.Byte[] m_data = this.m_data

		if (m_data != 0)

		    if (m_data.Length < source)

		        System.Array.Resize<System.Byte>()
		    else
		        System.Byte[] local4 = new System.Byte[source]
		        this.m_data = local4
		    endif
            
		    System.Int32 m_bitLength = this.m_bitLength
		    System.Int64 local6 = 8
		    System.Byte[] m_data2 = this.m_data

		    Lidgren.Network.NetBitWriter.WriteByte(source, local6, m_data2, m_bitLength) //(Byte source, Int32 numberOfBits, Byte[] destination, Int32 destBitOffset)
		    return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void WriteAt(System.Int32 offset, System.Byte source)
		System.Int32 m_bitLength = this.m_bitLength

		System.Int32 int32 = System.Math.Max(m_bitLength, offset) //(Int32 val1, Int32 val2)
		System.Byte[] m_data = this.m_data

		if (m_data != 0)

		    if (m_data.Length < offset)
		        offset += 4

		        System.Array.Resize<System.Byte>()
		    else
		        offset += 4
		        System.Byte[] local7 = new System.Byte[offset]
		        this.m_data = local7
		    endif
            
		    System.Byte[] m_data2 = this.m_data
		    System.Int64 local9 = 8

		    Lidgren.Network.NetBitWriter.WriteByte(source, local9, m_data2, offset) //(Byte source, Int32 numberOfBits, Byte[] destination, Int32 destBitOffset)
		    this.m_bitLength = int32
		    return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void Write(System.SByte source)
		System.Byte[] m_data = this.m_data

		if (m_data != 0)

		    if (m_data.Length < source)

		        System.Array.Resize<System.Byte>()
		    else
		        System.Byte[] local4 = new System.Byte[source]
		        this.m_data = local4
		    endif
            
		    System.Int32 m_bitLength = this.m_bitLength
		    System.Int64 local6 = 8
		    System.Byte[] m_data2 = this.m_data

		    Lidgren.Network.NetBitWriter.WriteByte(source, local6, m_data2, m_bitLength) //(Byte source, Int32 numberOfBits, Byte[] destination, Int32 destBitOffset)
		    return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void Write(System.Byte source, System.Int32 numberOfBits)
		System.Int32 m_bitLength = this.m_bitLength
		System.Byte[] m_data = this.m_data
		source += m_bitLength

		if (m_data != 0)

		    if (m_data.Length < source)

		        System.Array.Resize<System.Byte>()
		    else
		        System.Byte[] local5 = new System.Byte[source]
		        this.m_data = local5
		    endif
            
		    System.Int32 m_bitLength2 = this.m_bitLength
		    System.Byte[] m_data2 = this.m_data

		    Lidgren.Network.NetBitWriter.WriteByte(source, numberOfBits, m_data2, m_bitLength2) //(Byte source, Int32 numberOfBits, Byte[] destination, Int32 destBitOffset)
		    return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void Write(System.Byte[] source)

		if (source != 0)
		    System.Int32 length = source.Length
		    System.Byte[] m_data = this.m_data
		    source += length

		    if (m_data != 0)

		        if (m_data.Length < source)

		            System.Array.Resize<System.Byte>()
		        else
		            System.Byte[] local5 = new System.Byte[source]
		            this.m_data = local5
		        endif
                
		        System.Int32 m_bitLength = this.m_bitLength
		        ulong local7 = 0
		        System.Byte[] m_data2 = this.m_data
		        System.Int32 length2 = source.Length

		        Lidgren.Network.NetBitWriter.WriteBytes(source, local7, length2, m_data2, m_bitLength) //(Byte[] source, Int32 sourceByteOffset, Int32 numberOfBytes, Byte[] destination, Int32 destBitOffset)
		        return
		    endif
            
		    System.ArgumentNullException argumentNullException = new System.ArgumentNullException()

		    argumentNullException..ctor("source") //(String paramName)



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void Write(System.Byte[] source, System.Int32 offsetInBytes, System.Int32 numberOfBytes)

		if (source != 0)
		    System.Int32 m_bitLength = this.m_bitLength
		    System.Byte[] m_data = this.m_data
		    source += m_bitLength

		    if (m_data != 0)

		        if (m_data.Length < source)

		            System.Array.Resize<System.Byte>()
		        else
		            System.Byte[] local6 = new System.Byte[source]
		            this.m_data = local6
		        endif
                
		        System.Int32 m_bitLength2 = this.m_bitLength
		        offsetInBytes = numberOfBytes
		        System.Byte[] m_data2 = this.m_data

		        Lidgren.Network.NetBitWriter.WriteBytes(source, offsetInBytes, offsetInBytes, m_data2, m_bitLength2) //(Byte[] source, Int32 sourceByteOffset, Int32 numberOfBytes, Byte[] destination, Int32 destBitOffset)
		        return
		    endif
            
		    System.ArgumentNullException argumentNullException = new System.ArgumentNullException()

		    argumentNullException..ctor("source") //(String paramName)



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void Write(System.UInt16 source)
		System.Byte[] m_data = this.m_data

		if (m_data != 0)

		    if (m_data.Length < source)

		        System.Array.Resize<System.Byte>()
		    else
		        System.Byte[] local4 = new System.Byte[source]
		        this.m_data = local4
		    endif
            
		    System.Byte[] m_data2 = this.m_data
		    System.Int32 m_bitLength = this.m_bitLength
		    System.Int64 local8 = 8

		    Lidgren.Network.NetBitWriter.WriteByte(source, local8, m_data2, m_bitLength) //(Byte source, Int32 numberOfBits, Byte[] destination, Int32 destBitOffset)
		    System.Int64 local10 = 8

		    Lidgren.Network.NetBitWriter.WriteByte(source, local10, m_data2, m_bitLength) //(Byte source, Int32 numberOfBits, Byte[] destination, Int32 destBitOffset)
		    return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void WriteAt(System.Int32 offset, System.UInt16 source)
		System.Int32 m_bitLength = this.m_bitLength

		System.Int32 int32 = System.Math.Max(m_bitLength, offset) //(Int32 val1, Int32 val2)
		System.Byte[] m_data = this.m_data

		if (m_data != 0)

		    if (m_data.Length < offset)
		        offset += 4

		        System.Array.Resize<System.Byte>()
		    else
		        offset += 4
		        System.Byte[] local7 = new System.Byte[offset]
		        this.m_data = local7
		    endif
            
		    System.Byte[] m_data2 = this.m_data
		    System.Int64 local10 = 8

		    Lidgren.Network.NetBitWriter.WriteByte(source, local10, m_data2, offset) //(Byte source, Int32 numberOfBits, Byte[] destination, Int32 destBitOffset)
		    System.Int64 local12 = 8

		    Lidgren.Network.NetBitWriter.WriteByte(source, local12, m_data2, offset) //(Byte source, Int32 numberOfBits, Byte[] destination, Int32 destBitOffset)
		    this.m_bitLength = int32
		    return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void Write(System.UInt16 source, System.Int32 numberOfBits)
		System.Int32 m_bitLength = this.m_bitLength
		System.Byte[] m_data = this.m_data
		source += m_bitLength

		if (m_data != 0)

		    if (m_data.Length < source)

		        System.Array.Resize<System.Byte>()
		    else
		        System.Byte[] local5 = new System.Byte[source]
		        this.m_data = local5
		    endif
            
		    System.Int32 m_bitLength2 = this.m_bitLength
		    System.Byte[] m_data2 = this.m_data

		    Lidgren.Network.NetBitWriter.WriteUInt16(source, numberOfBits, m_data2, m_bitLength2) //(UInt16 source, Int32 numberOfBits, Byte[] destination, Int32 destinationBitOffset)
		    return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void Write(System.Int16 source)
		System.Byte[] m_data = this.m_data

		if (m_data != 0)

		    if (m_data.Length < source)

		        System.Array.Resize<System.Byte>()
		    else
		        System.Byte[] local4 = new System.Byte[source]
		        this.m_data = local4
		    endif
            
		    System.Byte[] m_data2 = this.m_data
		    System.Int32 m_bitLength = this.m_bitLength
		    System.Int64 local8 = 8

		    Lidgren.Network.NetBitWriter.WriteByte(source, local8, m_data2, m_bitLength) //(Byte source, Int32 numberOfBits, Byte[] destination, Int32 destBitOffset)
		    System.Int64 local10 = 8

		    Lidgren.Network.NetBitWriter.WriteByte(source, local10, m_data2, m_bitLength) //(Byte source, Int32 numberOfBits, Byte[] destination, Int32 destBitOffset)
		    return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void WriteAt(System.Int32 offset, System.Int16 source)
		System.Int32 m_bitLength = this.m_bitLength

		System.Int32 int32 = System.Math.Max(m_bitLength, offset) //(Int32 val1, Int32 val2)
		System.Byte[] m_data = this.m_data

		if (m_data != 0)

		    if (m_data.Length < offset)
		        offset += 4

		        System.Array.Resize<System.Byte>()
		    else
		        offset += 4
		        System.Byte[] local7 = new System.Byte[offset]
		        this.m_data = local7
		    endif
            
		    System.Byte[] m_data2 = this.m_data
		    System.Int64 local10 = 8

		    Lidgren.Network.NetBitWriter.WriteByte(source, local10, m_data2, offset) //(Byte source, Int32 numberOfBits, Byte[] destination, Int32 destBitOffset)
		    System.Int64 local12 = 8

		    Lidgren.Network.NetBitWriter.WriteByte(source, local12, m_data2, offset) //(Byte source, Int32 numberOfBits, Byte[] destination, Int32 destBitOffset)
		    this.m_bitLength = int32
		    return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void Write(System.Int32 source)
		System.Byte[] m_data = this.m_data

		if (m_data != 0)

		    if (m_data.Length < source)
		        source += 4

		        System.Array.Resize<System.Byte>()
		    else
		        source += 4
		        System.Byte[] local4 = new System.Byte[source]
		        this.m_data = local4
		    endif
            
		    System.Int32 m_bitLength = this.m_bitLength
		    System.Int64 local6 = 32
		    System.Byte[] m_data2 = this.m_data

		    System.Int32 int32 = Lidgren.Network.NetBitWriter.WriteUInt32(source, local6, m_data2, m_bitLength) //(UInt32 source, Int32 numberOfBits, Byte[] destination, Int32 destinationBitOffset)
		    return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void WriteAt(System.Int32 offset, System.Int32 source)
		System.Int32 m_bitLength = this.m_bitLength

		System.Int32 int32 = System.Math.Max(m_bitLength, offset) //(Int32 val1, Int32 val2)
		System.Byte[] m_data = this.m_data

		if (m_data != 0)

		    if (m_data.Length < offset)
		        offset += 4

		        System.Array.Resize<System.Byte>()
		    else
		        offset += 4
		        System.Byte[] local7 = new System.Byte[offset]
		        this.m_data = local7
		    endif
            
		    System.Byte[] m_data2 = this.m_data
		    System.Int64 local9 = 32

		    System.Int32 int322 = Lidgren.Network.NetBitWriter.WriteUInt32(source, local9, m_data2, offset) //(UInt32 source, Int32 numberOfBits, Byte[] destination, Int32 destinationBitOffset)
		    this.m_bitLength = int32
		    return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void Write(System.UInt32 source)
		System.Byte[] m_data = this.m_data

		if (m_data != 0)

		    if (m_data.Length < source)
		        source += 4

		        System.Array.Resize<System.Byte>()
		    else
		        source += 4
		        System.Byte[] local4 = new System.Byte[source]
		        this.m_data = local4
		    endif
            
		    System.Int32 m_bitLength = this.m_bitLength
		    System.Int64 local6 = 32
		    System.Byte[] m_data2 = this.m_data

		    System.Int32 int32 = Lidgren.Network.NetBitWriter.WriteUInt32(source, local6, m_data2, m_bitLength) //(UInt32 source, Int32 numberOfBits, Byte[] destination, Int32 destinationBitOffset)
		    return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void WriteAt(System.Int32 offset, System.UInt32 source)
		System.Int32 m_bitLength = this.m_bitLength

		System.Int32 int32 = System.Math.Max(m_bitLength, offset) //(Int32 val1, Int32 val2)
		System.Byte[] m_data = this.m_data

		if (m_data != 0)

		    if (m_data.Length < offset)
		        offset += 4

		        System.Array.Resize<System.Byte>()
		    else
		        offset += 4
		        System.Byte[] local7 = new System.Byte[offset]
		        this.m_data = local7
		    endif
            
		    System.Byte[] m_data2 = this.m_data
		    System.Int64 local9 = 32

		    System.Int32 int322 = Lidgren.Network.NetBitWriter.WriteUInt32(source, local9, m_data2, offset) //(UInt32 source, Int32 numberOfBits, Byte[] destination, Int32 destinationBitOffset)
		    this.m_bitLength = int32
		    return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void Write(System.UInt32 source, System.Int32 numberOfBits)
		System.Int32 m_bitLength = this.m_bitLength
		System.Byte[] m_data = this.m_data
		source += m_bitLength

		if (m_data != 0)

		    if (m_data.Length < source)
		        source += 4

		        System.Array.Resize<System.Byte>()
		    else
		        source += 4
		        System.Byte[] local5 = new System.Byte[source]
		        this.m_data = local5
		    endif
            
		    System.Int32 m_bitLength2 = this.m_bitLength
		    System.Byte[] m_data2 = this.m_data

		    System.Int32 int32 = Lidgren.Network.NetBitWriter.WriteUInt32(source, numberOfBits, m_data2, m_bitLength2) //(UInt32 source, Int32 numberOfBits, Byte[] destination, Int32 destinationBitOffset)
		    return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void Write(System.Int32 source, System.Int32 numberOfBits)
		System.Int32 m_bitLength = this.m_bitLength
		System.Byte[] m_data = this.m_data
		source += m_bitLength

		if (m_data != 0)

		    if (m_data.Length < source)
		        source += 4

		        System.Array.Resize<System.Byte>()
		    else
		        source += 4
		        System.Byte[] local5 = new System.Byte[source]
		        this.m_data = local5
		    endif
            

		    if (numberOfBits == 32)
                goto INSN_1850B9687
            endif
		    System.Int32 local6 = numberOfBits - 1

		    INSN_1850B9687:
		    System.Int32 m_bitLength2 = this.m_bitLength
		    System.Byte[] m_data2 = this.m_data
		    local6 = source

		    System.Int32 int32 = Lidgren.Network.NetBitWriter.WriteUInt32(local6, numberOfBits, m_data2, m_bitLength2) //(UInt32 source, Int32 numberOfBits, Byte[] destination, Int32 destinationBitOffset)
		    return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void Write(System.UInt64 source)
		System.Byte[] m_data = this.m_data

		if (m_data != 0)

		    if (m_data.Length < source)

		        System.Array.Resize<System.Byte>()
		    else
		        System.Byte[] local4 = new System.Byte[source]
		        this.m_data = local4
		    endif
            
		    System.Int32 m_bitLength = this.m_bitLength
		    System.Int64 local6 = 64
		    System.Byte[] m_data2 = this.m_data

		    System.Int32 int32 = Lidgren.Network.NetBitWriter.WriteUInt64(source, local6, m_data2, m_bitLength) //(UInt64 source, Int32 numberOfBits, Byte[] destination, Int32 destinationBitOffset)
		    return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void WriteAt(System.Int32 offset, System.UInt64 source)
		System.Int32 m_bitLength = this.m_bitLength

		System.Int32 int32 = System.Math.Max(m_bitLength, offset) //(Int32 val1, Int32 val2)
		System.Byte[] m_data = this.m_data

		if (m_data != 0)

		    if (m_data.Length < offset)
		        offset += 4

		        System.Array.Resize<System.Byte>()
		    else
		        offset += 4
		        System.Byte[] local7 = new System.Byte[offset]
		        this.m_data = local7
		    endif
            
		    System.Byte[] m_data2 = this.m_data
		    System.Int64 local9 = 64

		    System.Int32 int322 = Lidgren.Network.NetBitWriter.WriteUInt64(source, local9, m_data2, offset) //(UInt64 source, Int32 numberOfBits, Byte[] destination, Int32 destinationBitOffset)
		    this.m_bitLength = int32
		    return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void Write(System.UInt64 source, System.Int32 numberOfBits)
		System.Int32 m_bitLength = this.m_bitLength
		System.Byte[] m_data = this.m_data
		source += m_bitLength

		if (m_data != 0)

		    if (m_data.Length < source)

		        System.Array.Resize<System.Byte>()
		    else
		        System.Byte[] local5 = new System.Byte[source]
		        this.m_data = local5
		    endif
            
		    System.Int32 m_bitLength2 = this.m_bitLength
		    System.Byte[] m_data2 = this.m_data

		    System.Int32 int32 = Lidgren.Network.NetBitWriter.WriteUInt64(source, numberOfBits, m_data2, m_bitLength2) //(UInt64 source, Int32 numberOfBits, Byte[] destination, Int32 destinationBitOffset)
		    return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void Write(System.Int64 source)
		System.Byte[] m_data = this.m_data

		if (m_data != 0)

		    if (m_data.Length < source)
		        source += 4

		        System.Array.Resize<System.Byte>()
		    else
		        source += 4
		        System.Byte[] local4 = new System.Byte[source]
		        this.m_data = local4
		    endif
            
		    System.Int32 m_bitLength = this.m_bitLength
		    System.Int64 local6 = 64
		    System.Byte[] m_data2 = this.m_data

		    System.Int32 int32 = Lidgren.Network.NetBitWriter.WriteUInt64(source, local6, m_data2, m_bitLength) //(UInt64 source, Int32 numberOfBits, Byte[] destination, Int32 destinationBitOffset)
		    return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void Write(System.Int64 source, System.Int32 numberOfBits)
		System.Int32 m_bitLength = this.m_bitLength
		System.Byte[] m_data = this.m_data
		source += m_bitLength

		if (m_data != 0)

		    if (m_data.Length < source)
		        source += 4

		        System.Array.Resize<System.Byte>()
		    else
		        source += 4
		        System.Byte[] local5 = new System.Byte[source]
		        this.m_data = local5
		    endif
            
		    System.Int32 m_bitLength2 = this.m_bitLength
		    System.Byte[] m_data2 = this.m_data

		    System.Int32 int32 = Lidgren.Network.NetBitWriter.WriteUInt64(source, numberOfBits, m_data2, m_bitLength2) //(UInt64 source, Int32 numberOfBits, Byte[] destination, Int32 destinationBitOffset)
		    return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void Write(System.Single source)
		System.Byte[] m_data = this.m_data

		if (m_data != 0)

		    if (m_data.Length < )
		         += 4

		        System.Array.Resize<System.Byte>()
		    else
		         += 4
		          = new [0]
		        this.m_data = m_data
		    endif
            
		    System.Int32 m_bitLength = this.m_bitLength
		    System.Int64 local5 = 32
		    System.Byte[] m_data2 = this.m_data

		    System.Int32 int32 = Lidgren.Network.NetBitWriter.WriteUInt32(source, local5, m_data2, m_bitLength) //(UInt32 source, Int32 numberOfBits, Byte[] destination, Int32 destinationBitOffset)
		    return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void Write(System.Double source)

		System.Byte[] bytes = System.BitConverter.GetBytes(source) //(Double value)

		this.Write(bytes) //(Byte[] source)
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Int32 WriteVariableUInt32(System.UInt32 value)
		ulong local3 = 0
		System.Int64 local4 = 1
		System.Byte[] m_data = this.m_data

		if (m_data != 0)

		    if (m_data.Length < value)
		        value += 4

		        System.Array.Resize<System.Byte>()
		    else
		        value += 4
		        System.Byte[] local6 = new System.Byte[value]
		        this.m_data = local6
		    endif
            
		    System.Int32 m_bitLength = this.m_bitLength
		    System.Byte[] m_data2 = this.m_data
		    System.Int64 local9 = 8

		    Lidgren.Network.NetBitWriter.WriteByte(value, local9, m_data2, m_bitLength) //(Byte source, Int32 numberOfBits, Byte[] destination, Int32 destBitOffset)
		    System.Int32 m_bitLength2 = this.m_bitLength
		    local4 += 1
		    m_bitLength2 += 8
		    this.m_bitLength = m_bitLength2

		    if (value < 128)
		    endwhile
            
		    goto INSN_1850B84DD
            
		    System.Byte[] m_data3 = this.m_data

		    if (m_data3 == 0)
                goto INSN_1850B85AF
            endif

		    if (m_data3.Length >= local9)
                goto INSN_1850B85CE
            endif
		    local9 += 4

		    System.Array.Resize<System.Byte>()

		    INSN_1850B85AF:
		    local9 += 4
		    System.Byte[] local12 = new System.Byte[8]
		    this.m_data = local12

		    INSN_1850B85CE:
		    System.Int32 m_bitLength3 = this.m_bitLength
		    System.Int64 local14 = 8
		    System.Byte[] m_data4 = this.m_data

		    Lidgren.Network.NetBitWriter.WriteByte(value, local14, m_data4, m_bitLength3) //(Byte source, Int32 numberOfBits, Byte[] destination, Int32 destBitOffset)
		    return local4



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Int32 WriteVariableInt32(System.Int32 value)
		value += value

		System.Int32 int32 = this.WriteVariableUInt32(value) //(UInt32 value)
		return int32



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Int32 WriteVariableInt64(System.Int64 value)
		value += value

		System.Int32 int32 = this.WriteVariableUInt64(value) //(UInt64 value)
		return int32



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Int32 WriteVariableUInt64(System.UInt64 value)
		ulong local3 = 0
		System.Int64 local4 = 1
		System.Byte[] m_data = this.m_data

		if (m_data != 0)

		    if (m_data.Length < value)

		        System.Array.Resize<System.Byte>()
		    else
		        System.Byte[] local6 = new System.Byte[value]
		        this.m_data = local6
		    endif
            
		    System.Int32 m_bitLength = this.m_bitLength
		    System.Byte[] m_data2 = this.m_data
		    System.Int64 local9 = 8

		    Lidgren.Network.NetBitWriter.WriteByte(value, local9, m_data2, m_bitLength) //(Byte source, Int32 numberOfBits, Byte[] destination, Int32 destBitOffset)
		    System.Int32 m_bitLength2 = this.m_bitLength
		    local4 += 1
		    m_bitLength2 += 8
		    this.m_bitLength = m_bitLength2

		    if (value < 128)
		    endwhile
            
		    goto INSN_1850B866F
            
		    System.Byte[] m_data3 = this.m_data

		    if (m_data3 == 0)
                goto INSN_1850B8743
            endif

		    if (m_data3.Length >= local9)
                goto INSN_1850B8762
            endif
		    local9 += 4

		    System.Array.Resize<System.Byte>()

		    INSN_1850B8743:
		    local9 += 4
		    System.Byte[] local12 = new System.Byte[8]
		    this.m_data = local12

		    INSN_1850B8762:
		    System.Int32 m_bitLength3 = this.m_bitLength
		    System.Int64 local14 = 8
		    System.Byte[] m_data4 = this.m_data

		    Lidgren.Network.NetBitWriter.WriteByte(value, local14, m_data4, m_bitLength3) //(Byte source, Int32 numberOfBits, Byte[] destination, Int32 destBitOffset)
		    return local4



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void WriteSignedSingle(System.Single value, System.Int32 numberOfBits)
		System.Single local4 = value * 0.5

		this.Write(1, numberOfBits) //(UInt32 source, Int32 numberOfBits)
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void WriteUnitSingle(System.Single value, System.Int32 numberOfBits)

		this.Write(1, numberOfBits) //(UInt32 source, Int32 numberOfBits)
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void WriteRangedSingle(System.Single value, System.Single min, System.Single max, System.Int32 numberOfBits)

		this.Write()
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Int32 WriteRangedInteger(System.Int32 min, System.Int32 max, System.Int32 value)
		max -= min

		[instruction error - managed method being called is null]
		value -= min

		this.Write()
		return NetUtility



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Int32 WriteRangedInteger(System.Int64 min, System.Int64 max, System.Int64 value)
		max -= min
		ulong local4 = 0

		System.Int32 int32 = Lidgren.Network.NetUtility.BitsToHoldUInt64(max) //(UInt64 value)
		value -= min
		System.Byte[] m_data = this.m_data
		local4 += int32

		if (m_data != 0)

		    if (m_data.Length < local4)
		        local4 += 4

		        System.Array.Resize<System.Byte>()
		    else
		        local4 += 4
		        System.Byte[] local8 = new System.Byte[local4]
		        this.m_data = local8
		    endif
            
		    System.Int32 m_bitLength = this.m_bitLength
		    System.Byte[] m_data2 = this.m_data

		    System.Int32 int322 = Lidgren.Network.NetBitWriter.WriteUInt64(value, int32, m_data2, m_bitLength) //(UInt64 source, Int32 numberOfBits, Byte[] destination, Int32 destinationBitOffset)
		    int322 = int32
		    return int322



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void Write(System.String source)

		[instruction error - managed method being called is null]

		if ( == 0)
		    ulong local3 = 0

		    System.Text.Encoding uTF8 = System.Text.Encoding.UTF8

		    System.Byte[] bytes = uTF8.GetBytes(source) //(String s)
		    System.Int32 length = bytes.Length
		    System.Byte[] m_data = this.m_data

		    if (m_data != 0)

		        if (m_data.Length < length)
		            length += 4

		            System.Array.Resize<System.Byte>()
		        else
		            length += 4
		            System.Byte[] local9 = new System.Byte[length]
		            this.m_data = local9
		        endif
                
		        System.Int32 length2 = bytes.Length

		        System.Int32 int32 = this.WriteVariableUInt32(length2) //(UInt32 value)

		        this.Write(bytes) //(Byte[] source)
		        return
		    endif
            
		    ulong local15 = 0

		    System.Int32 int322 = this.WriteVariableUInt32(local15) //(UInt32 value)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void Write(System.Net.IPEndPoint endPoint)
		System.Net.IPAddress m_Address = endPoint.m_Address

		System.Byte[] addressBytes = m_Address.GetAddressBytes()
		System.Int32 length = addressBytes.Length

		this.Write(length) //(Byte source)

		this.Write(addressBytes) //(Byte[] source)
		System.Int32 m_Port = endPoint.m_Port
		System.Byte[] m_data = this.m_data

		if (m_data != 0)

		    if (m_data.Length < addressBytes)

		        System.Array.Resize<System.Byte>()
		    else
		        System.Byte[] local11 = new System.Byte[addressBytes]
		        this.m_data = local11
		    endif
            
		    System.Byte[] m_data2 = this.m_data
		    System.Int32 m_bitLength = this.m_bitLength
		    System.Int64 local15 = 8

		    Lidgren.Network.NetBitWriter.WriteByte(m_Port, local15, m_data2, m_bitLength) //(Byte source, Int32 numberOfBits, Byte[] destination, Int32 destBitOffset)
		    System.Int64 local17 = 8

		    Lidgren.Network.NetBitWriter.WriteByte(m_Port, local17, m_data2, m_bitLength) //(Byte source, Int32 numberOfBits, Byte[] destination, Int32 destBitOffset)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void WriteTime(System.Boolean highPrecision)
		ulong local2 = 0

		System.Double now = Lidgren.Network.NetTime.Now

		if (highPrecision == False)
		    ulong local5 = 0

		    this.Write(local5) //(Single source)
		    return
		endif
        

		this.Write(now) //(Double source)
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void WriteTime(System.Double localTime, System.Boolean highPrecision)

		if (highPrecision == False)

		    this.Write(localTime) //(Single source)
		    return
		endif
        

		this.Write(localTime) //(Double source)
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void WritePadBits()
		System.Int32 m_bitLength = this.m_bitLength
		m_bitLength += 7
		this.m_bitLength = m_bitLength

		this.EnsureBufferSize(m_bitLength) //(Int32 numberOfBits)
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void WritePadBits(System.Int32 numberOfBits)
		System.Int32 m_bitLength = this.m_bitLength

		this.EnsureBufferSize(m_bitLength) //(Int32 numberOfBits)
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void Write(Lidgren.Network.NetBuffer buffer)
		System.Int32 m_bitLength = buffer.m_bitLength
		m_bitLength += 7
		System.Byte[] m_data = this.m_data

		if (m_data != 0)

		    if (m_data.Length < buffer)

		        System.Array.Resize<System.Byte>()
		    else
		        System.Byte[] local5 = new System.Byte[buffer]
		        this.m_data = local5
		    endif
            
		    System.Int32 m_bitLength2 = buffer.m_bitLength
		    ulong local7 = 0
		    System.Byte[] m_data2 = buffer.m_data
		    m_bitLength2 += 7

		    this.Write(m_data2, local7, m_bitLength2) //(Byte[] source, Int32 offsetInBytes, Int32 numberOfBytes)
		    System.Int32 m_bitLength3 = buffer.m_bitLength

		    if (m_data.Length >= buffer)
                goto INSN_1850B8B4C
            endif
		    m_bitLength3 += 1

		    INSN_1850B8B4C:

		    if (m_bitLength3 == 0)
                goto INSN_1850B8B56
            endif
		    m_bitLength3 += 18446744073709551608

		    INSN_1850B8B56:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Byte[] get_Data()
		System.Byte[] m_data = this.m_data
		return m_data



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void set_Data(System.Byte[] value)
		this.m_data = value



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Int32 get_LengthBytes()
		System.Int32 m_bitLength = this.m_bitLength
		m_bitLength += 7
		return m_bitLength



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void set_LengthBytes(System.Int32 value)
		this.m_bitLength = value

		this.InternalEnsureBufferSize(value) //(Int32 numberOfBits)
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Int32 get_LengthBits()
		System.Int32 m_bitLength = this.m_bitLength
		return m_bitLength



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void set_LengthBits(System.Int32 value)
		this.m_bitLength = value

		this.InternalEnsureBufferSize(value) //(Int32 numberOfBits)
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Int64 get_Position()
		System.Int32 m_readPosition = this.m_readPosition
		return m_readPosition



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void set_Position(System.Int64 value)
		this.m_readPosition = value
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Int32 get_PositionInBytes()
		System.Int32 m_readPosition = this.m_readPosition
		m_readPosition += il2cppMethodInfo
		return m_readPosition



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	static System.Void .cctor()
		System.Collections.Generic.Dictionary`2<System.Type,System.Reflection.MethodInfo> dictionary = new System.Collections.Generic.Dictionary`2<System.Type,System.Reflection.MethodInfo>()

		dictionary..ctor()
		 += 8
		Lidgren.Network.NetBuffer.s_buffer = dictionary

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'NetIncomingMessage' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Reflection.MethodInfo[] methods = typeFromHandle.GetMethods()
		ulong local5 = 0
		System.Int32 length = methods.Length

		if (local5 < length)
		    System.Reflection.MethodInfo methodInfo = methods[local5]

		    System.Reflection.ParameterInfo[] parameters = methodInfo.GetParameters()

		    if (parameters.Length == local5)

		        System.String name = methodInfo.Name
		        System.Int32 2 = 2

		        System.Boolean boolean = name.StartsWith("Read", 2) //(String value, StringComparison comparisonType)

		        if (boolean != False)

		            System.String name2 = methodInfo.Name
		            System.Int32 4 = 4

		            System.String string = name2.Substring(4) //(Int32 startIndex)

		            System.Type returnType = methodInfo.ReturnType

		            System.String name3 = returnType.Name

		            System.Boolean boolean2 = System.String.Equals(string, name3) //(String a, String b)

		            if (boolean2 != False)
		                System.Collections.Generic.Dictionary`2<System.Type,System.Reflection.MethodInfo> s_readMethods = Lidgren.Network.NetBuffer.s_readMethods

		                System.Type returnType2 = methodInfo.ReturnType
		                throw new System.NullReferenceException()
		            endif
                    
		            local5 += 1
		        endif
                
		        System.Collections.Generic.Dictionary`2<System.Type,System.Reflection.MethodInfo> dictionary2 = new System.Collections.Generic.Dictionary`2<System.Type,System.Reflection.MethodInfo>()

		        dictionary2..ctor()
		         += 16
		        Lidgren.Network.NetBuffer.s_buffer = dictionary2

		        System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'NetOutgoingMessage' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        System.Reflection.MethodInfo[] methods2 = typeFromHandle2.GetMethods()
		        System.Int32 length2 = methods2.Length

		        if (local5 >= length2)
                    goto INSN_1850B9A9A
                endif
		        System.Reflection.MethodInfo methodInfo2 = methods2[local5]

		        System.String name4 = methodInfo2.Name
		        System.Int32 2 = 2

		        System.Boolean boolean3 = name4.Equals("Write", 2) //(String value, StringComparison comparisonType)

		        if (boolean3 == False)
                    goto INSN_1850B9A91
                endif

		        System.Reflection.ParameterInfo[] parameters2 = methodInfo2.GetParameters()

		        if (parameters2.Length != 1)
                    goto INSN_1850B9A91
                endif
		        System.Reflection.ParameterInfo local33 = parameters2[0]
		        System.Collections.Generic.Dictionary`2<System.Type,System.Reflection.MethodInfo> s_writeMethods = Lidgren.Network.NetBuffer.s_writeMethods

		        System.Type parameterType = local33.ParameterType
		        throw new System.NullReferenceException()

		        INSN_1850B9A91:
		        local5 += 1

		        INSN_1850B9A9A:
		        return
		        throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBuffer
	System.Void .ctor()

		base..ctor()
		return


