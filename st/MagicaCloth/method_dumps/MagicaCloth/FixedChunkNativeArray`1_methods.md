Type: FixedChunkNativeArray`1


	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedChunkNativeArray`1
	System.Void .ctor()
		System.Collections.Generic.List`1<MagicaCloth.ChunkData> local1 = new System.Collections.Generic.List`1<MagicaCloth.ChunkData>()

		local1..ctor()
		local1. = local1
		System.Collections.Generic.List`1<MagicaCloth.ChunkData> local2 = new System.Collections.Generic.List`1<MagicaCloth.ChunkData>()

		local2..ctor()
		local2. = local2
		ulong local3 = 0
		this.emptyElement = 64

		base..ctor()
		T local4 = this.emptyElement
		ulong local5 = 0

		..ctor()
		this.nativeArray0 = local5



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedChunkNativeArray`1
	System.Void Dispose()

		[instruction error - managed method being called is null]

		if (constant4 != 0)
		    throw new System.MissingMethodException()
		endif
        

		[instruction error - managed method being called is null]

		if (constant13 == 0)
            goto INSN_184F4B889
        endif
		throw new System.MissingMethodException()

		INSN_184F4B889:
		  = this.
		ulong local3 = 0
		this.nativeLength = local3
		this. = local3

		.Clear()
		  = this.

		.Clear()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedChunkNativeArray`1
	System.Void SetEmptyElement(T empty)
		this. = empty
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedChunkNativeArray`1
	MagicaCloth.ChunkData AddChunk(System.Int32 length)
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0
		  = length.
		System.Int32 32 = 32

		while (local4 < )
		    ulong local5 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		      = local2.

		    if (local2 < il2cppMethodInfo)
		          = length.
		        local3 += 1
		         += 16
		        local4 = local3
		    endwhile
            
		    goto INSN_184F4A859
            
		      = length.
		    length -= il2cppMethodInfo

		    local3.RemoveAt(local3) //(Int32 index)
		      = length.
		    local2 += 1
		    length. = local2
		    local2 += il2cppMethodInfo

		    local3.set_Item()
		      = length.

		    local3.Add(local3) //(T item)
		    this. = 
		    return this

		    INSN_184F4A859:
		      = length.
		      = length.
		    this += 1
		    length. = this
		      = length.

		    local3.Add(local3) //(T item)
		      = length.
		    local3 += il2cppMethodInfo
		    length. = local3
		      = length.

		    if (constant21 >= local3)
                goto INSN_184F4A827
            endif

		    System.Int32 int32 = UnityEngine.Mathf.Min()
		     += int32
		      = int32.

		    ..ctor()
		      = length.
		      = int32.
		      = int32.
		    throw new System.MissingMethodException()
		    length. = 
		      = length.
		    length. = local10
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedChunkNativeArray`1
	MagicaCloth.ChunkData Add(T data)
		  = .
		this. = 
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedChunkNativeArray`1
	System.Void RemoveChunk(System.Int32 chunkNo)
		  = this.
		ulong local2 = 0
		System.Int64 local3 = 32

		while (local2 < )
		    ulong local4 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		      = this.

		    if (local2 != chunkNo)
		        local2 += 1
		        local3 += 16
		    endwhile
            
		    goto INSN_184F4CF09
            
		    ulong local5 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		      = this.
		    local2 += 2
		    local2 += local2

		    local5.RemoveAt(local2) //(Int32 index)
		    Unity.Collections.NativeArray`1<T> nativeArray0 = this.nativeArray0
		      = this.
		      = local5.
		      = this.
		    ulong local7 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    local2 += local3
		     += constant13

		    if (constant20 != RemoveAt)

		        if (constant21 != constant20)
		            local2 += 1
		            local3 += 16
		        else
		              = this.
		             += constant21

		            .RemoveAt(local2) //(Int32 index)
		        else
		              = this.

		            .RemoveAt(local2) //(Int32 index)
		        endif
                
		          = this.

		        if (constant13 == 0)
		        endwhile
                
		        goto INSN_184F4CEEA
                

		        INSN_184F4CEEA:

		        .Add()

		        INSN_184F4CF09:
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedChunkNativeArray`1
	System.Void RemoveChunk(MagicaCloth.ChunkData chunk)

		base.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedChunkNativeArray`1
	System.Void Fill(MagicaCloth.ChunkData chunk, T data)
		Unity.Collections.NativeArray`1<T> nativeArray0 = this.nativeArray0

		MagicaCloth.NativeArrayExtension.SetValue()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedChunkNativeArray`1
	System.Int32 get_Length()
		System.Int32 nativeLength = this.nativeLength
		return nativeLength



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedChunkNativeArray`1
	System.Int32 get_ChunkCount()
		  = this.
		return 
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedChunkNativeArray`1
	System.Int32 get_Count()
		ulong local2 = 0
		ulong local3 = 0
		  = this.

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		T current = enumerator.current

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		endif
        
		ulong local9 = 0

		if (local9 >= MoveNext)
            goto INSN_184F54606
        endif
		local9 += local9
		local9 += 1

		INSN_184F54606:
		  = local9.

		if (local8 != 0)
            goto INSN_184F5465C
        endif
		 += constant19
		local9 += 312
		local9 += Enumerator
		return local3
		throw new System.NullReferenceException()

		INSN_184F5465C:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedChunkNativeArray`1
	T get_Item(System.Int32 index)
		Unity.Collections.NativeArray`1<T> nativeArray0 = this.nativeArray0
		return nativeArray0



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedChunkNativeArray`1
	System.Void set_Item(System.Int32 index, T value)
		Unity.Collections.NativeArray`1<T> nativeArray0 = this.nativeArray0
		nativeArray0.m_Buffer = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedChunkNativeArray`1
	Unity.Collections.NativeArray`1<T> ToJobArray()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedChunkNativeArray`1
	Unity.Collections.NativeArray`1<T> ToJobArray(System.Int32 bufferIndex)

		if (il2cppMethodInfo == 0)
		      = bufferIndex.
		    this. = 
		    return this
		endif
        
		  = bufferIndex.
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedChunkNativeArray`1
	System.Void SwapBuffer()
		Unity.Collections.NativeArray`1<T> local1 = this.nativeArray1
		Unity.Collections.NativeArray`1<T> local2 = this.nativeArray0
		this.nativeArray1 = local2

		[instruction error - managed method being called is null]

		if (constant1 != 0)



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedChunkNativeArray`1
	System.String ToString()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.String empty = System.String.Empty

		System.Int32 length = this.get_Length()

		System.String string = .ToString()

		System.String string2 = System.String.Concat(empty, "nativeList length=", string, "
        ") //(String str0, String str1, String str2, String str3)

		System.Int32 chunkCount = this.get_ChunkCount()

		System.String string3 = .ToString()

		System.String string4 = System.String.Concat(string2, "use chunk count=", string3, "
        ") //(String str0, String str1, String str2, String str3)
		  = this.
		  = string2.

		System.String string5 = .ToString()

		System.String string6 = System.String.Concat(string4, "empty chunk count=", string5, "
        ") //(String str0, String str1, String str2, String str3)

		System.String string7 = System.String.Concat(string6, "<< use chunks >>
        ") //(String str0, String str1)
		  = this.

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		T current = enumerator.current

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.String string8 = .ToString()

		    System.String string9 = System.String.Concat(string7, string8) //(String str0, String str1)
		endif
        
		local1 += 1
		ulong local26 = 0

		if (local26 >= GetEnumerator)
            goto INSN_184F50C37
        endif
		local26 += local26
		local26 += 1

		INSN_184F50C37:
		  = local26.

		if (constant45 != 0)
            goto INSN_184F50DFE
        endif
		 += IDisposable
		local26 += 312
		local26 += Enumerator

		if (local1 == 0)
            goto INSN_184F50C9B
        endif
		System.Int32 -1 = 4294967295

		INSN_184F50C9B:

		System.String string10 = System.String.Concat(string7, "<< empty chunks >>
        ") //(String str0, String str1)

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()
		T current2 = enumerator2.current

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_184F50D36
        endif

		System.String string11 = .ToString()

		System.String string12 = System.String.Concat(string10, string11) //(String str0, String str1)

		INSN_184F50D36:
		ulong local41 = 0

		if (local41 >= string11)
            goto INSN_184F50DA6
        endif
		local41 += local41

		if (constant66 == IDisposable)
            goto INSN_184F50DC6
        endif
		local41 += 1

		INSN_184F50DA6:
		  = local41.

		if (local27 != 0)
            goto INSN_184F50E09
        endif

		INSN_184F50DC6:
		local29 += local29
		local41 += 312
		local41 += Enumerator
		return string12
		throw new System.NullReferenceException()

		INSN_184F50DFE:

		INSN_184F50E09:


