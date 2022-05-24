Type: NetBitVector


	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBitVector
	System.Void .ctor(System.Int32 bitsCapacity)
		ulong local2 = 0

		base..ctor()
		this.m_capacity = bitsCapacity
		local2 += Int32[]
		System.Int32[] local3 = new System.Int32[local2]
		this.m_data = local3



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBitVector
	System.Int32 Count()
		System.Int32 m_numBitsSet = this.m_numBitsSet
		return m_numBitsSet



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBitVector
	System.Boolean Get(System.Int32 bitIndex)
		System.Int32[] m_data = this.m_data
		bitIndex += bitIndex
		bitIndex -= bitIndex
		System.Int64 local3 = 1
		return bitIndex
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBitVector
	System.Void Set(System.Int32 bitIndex, System.Boolean value)
		bitIndex += bitIndex
		bitIndex -= bitIndex
		System.Int32[] m_data = this.m_data

		if (value == False)
		    System.Int32 int32 = m_data[bitIndex]

		    if (bitIndex < m_data.Length)
		    endif
            
		    System.Int32 int322 = m_data[bitIndex]
		    m_data[0] = int322
		    return
		endif
        
		System.Int32 int323 = m_data[bitIndex]
		System.Int32 int324 = m_data[bitIndex]
		m_data[0] = int324
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBitVector
	System.Boolean get_Bit(System.Int32 index)
		System.Int32[] m_data = this.m_data
		index += index
		index -= index
		System.Int64 local3 = 1
		return index
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBitVector
	System.Void set_Bit(System.Int32 index, System.Boolean value)

		this.Set(index, value) //(Int32 bitIndex, Boolean value)
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBitVector
	System.Void Clear()
		System.Int32[] m_data = this.m_data
		System.Int32 length = m_data.Length
		ulong local4 = 0

		System.Array.Clear(m_data, local4, length) //(Array array, Int32 index, Int32 length)
		this.m_numBitsSet = 0
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBitVector
	System.String ToString()
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()
		System.Int64 local4 = 91

		System.Text.StringBuilder stringBuilder2 = stringBuilder.Append(local4) //(Char value)
		System.Int32 m_capacity = this.m_capacity
		ulong local8 = 0

		if (m_capacity > 0)
		    System.Int32[] m_data = this.m_data
		    m_capacity -= local8
		    m_capacity += local4
		    m_capacity -= local4
		    System.Int64 local10 = 1

		    System.Text.StringBuilder stringBuilder3 = stringBuilder.Append(local10) //(Char value)
		    System.Int32 m_capacity2 = this.m_capacity
		    local8 += 1
		endif
        
		System.Int64 local15 = 93

		System.Text.StringBuilder stringBuilder4 = stringBuilder.Append(local15) //(Char value)

		stringBuilder.GetObjectData()
		return constant9
		throw new System.NullReferenceException()


