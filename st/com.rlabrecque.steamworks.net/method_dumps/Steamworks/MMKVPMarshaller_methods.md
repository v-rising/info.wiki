Type: MMKVPMarshaller


	Generated Pseudocode:

	Declaring Type: Steamworks.MMKVPMarshaller
	System.Void .ctor(Steamworks.MatchMakingKeyValuePair_t[] filters)

		base..ctor()

		if (filters != 0)

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'MatchMakingKeyValuePair_t' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Int32 int32 = System.Runtime.InteropServices.Marshal.SizeOf(typeFromHandle) //(Type t)

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'IntPtr' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Int32 int322 = System.Runtime.InteropServices.Marshal.SizeOf(typeFromHandle2) //(Type t)
		    System.Int32 length = filters.Length
		    System.Int32 local13 = length * int322

		    System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.AllocHGlobal(local13) //(Int32 cb)
		    this.m_pNativeArray = intPtr
		    System.Int32 length2 = filters.Length
		    System.Int32 local17 = length2 * int32

		    System.IntPtr intPtr2 = System.Runtime.InteropServices.Marshal.AllocHGlobal(local17) //(Int32 cb)
		    ulong local19 = 0
		    this.m_pArrayEntries = intPtr2
		    System.Int32 length3 = filters.Length

		    if (local19 < length3)
		        local19 += 2
		        local19 += local19

		        [instruction error - managed method being called is null]
		        local19 += local19

		        Unity.Collections.xxHash3.Write64LE(local19, local19) //(Void* addr, UInt64 value)

		        System.Runtime.InteropServices.Marshal.StructureToPtr<Steamworks.MatchMakingKeyValuePair_t>()
		        local19 += 1
		        local19 += int32
		    endif
            
		    System.IntPtr m_pNativeArray = this.m_pNativeArray
		    System.IntPtr m_pArrayEntries = this.m_pArrayEntries

		    System.Runtime.InteropServices.Marshal.WriteIntPtr(m_pNativeArray, m_pArrayEntries) //(IntPtr ptr, IntPtr val)
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: Steamworks.MMKVPMarshaller
	System.Void Finalize()
		ulong local2 = 0
		ulong local4 = 0
		System.IntPtr m_pArrayEntries = this.m_pArrayEntries

		System.Boolean boolean = System.IntPtr.op_Inequality(m_pArrayEntries, local4) //(IntPtr value1, IntPtr value2)

		if (boolean != False)
		    System.IntPtr m_pArrayEntries2 = this.m_pArrayEntries

		    System.Runtime.InteropServices.Marshal.FreeHGlobal(m_pArrayEntries2) //(IntPtr hglobal)
		endif
        
		ulong local10 = 0
		System.IntPtr m_pNativeArray = this.m_pNativeArray

		System.Boolean boolean2 = System.IntPtr.op_Inequality(m_pNativeArray, local10) //(IntPtr value1, IntPtr value2)

		if (boolean2 == False)
            goto INSN_183755CD6
        endif
		System.IntPtr m_pNativeArray2 = this.m_pNativeArray

		System.Runtime.InteropServices.Marshal.FreeHGlobal(m_pNativeArray2) //(IntPtr hglobal)

		INSN_183755CD6:

		[instruction error - managed method being called is null]

		if (constant17 != 0)
            goto INSN_183755D01
        endif
		return

		INSN_183755D01:



	Generated Pseudocode:

	Declaring Type: Steamworks.MMKVPMarshaller
	static System.IntPtr op_Implicit(Steamworks.MMKVPMarshaller that)
		System.IntPtr m_pNativeArray = that.m_pNativeArray
		return m_pNativeArray
		throw new System.NullReferenceException()


