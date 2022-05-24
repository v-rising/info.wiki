Type: DataHashExtensions


	Generated Pseudocode:

	Declaring Type: MagicaCloth.DataHashExtensions
	static System.Int32 GetDataHash(System.Object data)

		if (data != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0
		    ulong local3 = 0

		    if (data == 0)

		        System.Int32 hashCode = data.GetHashCode()
		        hashCode += 932781045
		        return hashCode
		    endif
            
		    ulong local6 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality()

		    if (boolean != False)
                goto INSN_183B0EB69
            endif
		    System.Int64 local8 = 0x17B30D93
		    return local8

		    INSN_183B0EB69:
		      = local6.
		      = local6.

		    if ( != Transform)
                goto INSN_183B0EB9E
            endif

		    INSN_183B0EB9E:
		    ulong local10 = 0

		    if (constant23 != 0)
                goto INSN_183B0ECD9
            endif

		    if (constant23 != 0)
                goto INSN_183B0ED0B
            endif

		    if (constant23 != 0)
                goto INSN_183B0EC03
            endif

		    System.Int32 hashCode2 = data.GetHashCode()
		    hashCode2 += 932781045
		    return hashCode2

		    INSN_183B0EC03:

		    System.Int32 vertexCount = .vertexCount

		    System.Int32 dataHash = MagicaCloth.DataHashExtensions.GetDataHash(vertexCount) //(Object data)

		    System.Int32[] triangles = .triangles
		    System.Int32 length = triangles.Length

		    System.Int32 dataHash2 = MagicaCloth.DataHashExtensions.GetDataHash(triangles) //(Object data)

		    System.Int32 subMeshCount = .subMeshCount

		    System.Int32 dataHash3 = MagicaCloth.DataHashExtensions.GetDataHash(subMeshCount) //(Object data)

		    System.Boolean isReadable = .isReadable
		    ulong local27 = 0

		    System.Int32 dataHash4 = MagicaCloth.DataHashExtensions.GetDataHash(isReadable) //(Object data)
		    dataHash4 += dataHash3
		    dataHash4 += dataHash2
		    dataHash4 += dataHash
		    return dataHash4

		    INSN_183B0ECD9:
		      = local27.

		    if ( != Transform)
                goto INSN_183B0ECF0
            endif

		    INSN_183B0ECF0:
		    ulong local30 = 0

		    INSN_183B0ED0B:

		    System.String name = local30.name

		    System.Object object = name.Clone()
		    return object
		endif
        
		System.Int64 local34 = 0x17B30D93
		return local34
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.DataHashExtensions
	static System.Int32 GetDataHash(MagicaCloth.IDataHash data)
		ulong local1 = 0

		if (local1 < local2)
		    local1 += local1
		    local1 += 1
		endif
        

		System.Int32 dataHash = data.GetDataHash()
		return dataHash
		 += IDataHash
		dataHash += 312
		dataHash += constant5
		  = dataHash.

		System.Int32 dataHash2 = data.GetDataHash()
		return dataHash2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.DataHashExtensions
	static System.Int32 GetDataHash(T[] data)
		ulong local1 = 0

		if (data != 0)
		    System.Int32 length = data.Length

		    if (local1 < length)
		        System.Int64 local3 = local1 * 31
		        T t = data[local1]

		        if (local1 == 0)

		            System.Int32 dataHash = MagicaCloth.DataHashExtensions.GetDataHash()
		            local3 += dataHash
		            local1 += 1
		        endif
                
		        local3 += local1
		        local1 += 1
		    endif
            
		    return local1
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.DataHashExtensions
	static System.Int32 GetDataHash(System.Collections.Generic.List`1<T> data)
		ulong local2 = 0

		if (data != 0)

		    [instruction error - managed method being called is null]

		    if (IDisposable != 0)
		        System.Int64 local3 = local2 * 31

		        if (IDisposable == 0)

		            System.Int32 dataHash = MagicaCloth.DataHashExtensions.GetDataHash()
		            local3 += dataHash
		        endif
                
		        local3 += IDisposable
		    endif
            
		    ulong local8 = 0
		      = local2.

		    if ( != 1)
                goto INSN_1826C204C
            endif

		    INSN_1826C204C:
		      = data.

		    if (local8 >= data)
                goto INSN_1826C2086
            endif
		      = data.
		    local8 += local8

		    if ( == IDisposable)
                goto INSN_1826C20AC
            endif
		    local8 += 1

		    INSN_1826C2086:
		      = local8.

		    if (local7 != 0)
                goto INSN_1826C20D1
            endif

		    INSN_1826C20AC:
		     += constant18
		    local8 += 312
		    local8 += data
		endif
        
		return local2

		INSN_1826C20D1:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.DataHashExtensions
	static System.Int32 GetDataCountHash(T[] data)

		if (data != 0)
		    System.Int32 length = data.Length

		    System.Int32 dataHash = MagicaCloth.DataHashExtensions.GetDataHash(length) //(Object data)
		    return dataHash
		endif
        
		return 0x17B30D93



	Generated Pseudocode:

	Declaring Type: MagicaCloth.DataHashExtensions
	static System.Int32 GetDataCountHash(System.Collections.Generic.List`1<T> data)

		if (data != 0)

		    System.Int32 dataHash = MagicaCloth.DataHashExtensions.GetDataHash()
		    return dataHash
		endif
        
		return 0x17B30D93



	Generated Pseudocode:

	Declaring Type: MagicaCloth.DataHashExtensions
	static System.UInt64 GetVectorDataHash(UnityEngine.Vector3 v)
		System.Single single = v.z
		ulong local2 = 0

		[instruction error - managed method being called is null]
		  = single.
		System.Int64 local4 = 0xE094B323
		single += local4
		System.Int64 local6 = 0x9B13B92D
		System.Int64 local7 = local5 * 0x4ABF0813
		System.Int32 local8 = local2 * local6
		local7 += local8
		System.Int64 local9 = 0x86068063
		System.Single local10 = single * local9
		System.Int64 local11 = 0xD75513F9
		local11 += local7
		local11 += local10
		return local11


