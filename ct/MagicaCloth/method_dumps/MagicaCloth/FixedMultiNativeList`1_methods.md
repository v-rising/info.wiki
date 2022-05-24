Type: FixedMultiNativeList`1


	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedMultiNativeList`1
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
		this.nativeArray = local5



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedMultiNativeList`1
	System.Void Dispose()

		[instruction error - managed method being called is null]

		if (constant4 != 0)
		    throw new System.MissingMethodException()
		endif
        
		  = this.
		ulong local2 = 0
		this.nativeLength = local2
		this.useLength = local2

		.Clear()
		  = this.

		.Clear()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedMultiNativeList`1
	System.Void SetEmptyElement(T empty)
		this. = empty
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedMultiNativeList`1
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
            
		    goto INSN_183E5FAF9
            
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

		    INSN_183E5FAF9:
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
                goto INSN_183E5FAC7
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

	Declaring Type: MagicaCloth.FixedMultiNativeList`1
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
            
		    goto INSN_183E601B9
            
		    ulong local5 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		      = this.
		    local2 += 2
		    local2 += local2

		    local5.RemoveAt(local2) //(Int32 index)
		    Unity.Collections.NativeArray`1<T> nativeArray = this.nativeArray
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
                
		        goto INSN_183E6019A
                

		        INSN_183E6019A:

		        .Add()

		        INSN_183E601B9:
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedMultiNativeList`1
	System.Void RemoveChunk(MagicaCloth.ChunkData chunk)

		base.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedMultiNativeList`1
	MagicaCloth.ChunkData AddData(MagicaCloth.ChunkData chunk, T data)

		if ( == null)

		    System.Int32 int32 = UnityEngine.Mathf.Min()
		      = int32.
		      = this.
		      = int32.
		      = chunk.
		      = int32.
		    data. = local6
		endif
        
		 += 
		  = chunk.
		this. = constant16
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedMultiNativeList`1
	MagicaCloth.ChunkData RemoveData(MagicaCloth.ChunkData chunk, T data)
		ulong local3 = 0

		if ( > 0)
		      = chunk.
		      = .
		      = .

		    if ( == 1)
		    endif
            

		    System.Boolean boolean = .Equals()

		    if (boolean == False)
                goto INSN_183E60357
            endif

		    if (local3 >= boolean)
                goto INSN_183E60354
            endif
		      = chunk.
		    boolean += constant10
		     += boolean
		      = chunk.
		      = chunk.

		    INSN_183E60354:

		    INSN_183E60357:
		    local3 += 1
		     += 4
		endif
        
		this. = constant17
		return this



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedMultiNativeList`1
	MagicaCloth.ChunkData ClearData(MagicaCloth.ChunkData chunk)
		  = chunk.
		  = chunk.
		il2cppMethodInfo. = 0
		this. = constant4
		return this



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedMultiNativeList`1
	System.Void Process(MagicaCloth.ChunkData chunk, System.Action`1<T> act)
		ulong local3 = 0

		if ( > 0)

		    act.Invoke(chunk) //(T )
		    local3 += 1
		     += 4
		endwhile
        
		goto INSN_183E5FF39
        
		endif
    
		return

		INSN_183E5FF39:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedMultiNativeList`1
	System.Int32 get_Length()
		System.Int32 nativeLength = this.nativeLength
		return nativeLength



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedMultiNativeList`1
	System.Int32 get_ChunkCount()
		  = this.
		return 
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedMultiNativeList`1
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
            goto INSN_183E60B56
        endif
		local9 += local9
		local9 += 1

		INSN_183E60B56:
		  = local9.

		if (local8 != 0)
            goto INSN_183E60BAC
        endif
		 += constant19
		local9 += 312
		local9 += Enumerator
		return local3
		throw new System.NullReferenceException()

		INSN_183E60BAC:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedMultiNativeList`1
	T get_Item(System.Int32 index)
		Unity.Collections.NativeArray`1<T> nativeArray = this.nativeArray
		return nativeArray



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedMultiNativeList`1
	Unity.Collections.NativeArray`1<T> ToJobArray()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedMultiNativeList`1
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
            goto INSN_183E606C7
        endif
		local26 += local26
		local26 += 1

		INSN_183E606C7:
		  = local26.

		if (constant45 != 0)
            goto INSN_183E6088E
        endif
		 += IDisposable
		local26 += 312
		local26 += Enumerator

		if (local1 == 0)
            goto INSN_183E6072B
        endif
		System.Int32 -1 = 4294967295

		INSN_183E6072B:

		System.String string10 = System.String.Concat(string7, "<< empty chunks >>
        ") //(String str0, String str1)

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()
		T current2 = enumerator2.current

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_183E607C6
        endif

		System.String string11 = .ToString()

		System.String string12 = System.String.Concat(string10, string11) //(String str0, String str1)

		INSN_183E607C6:
		ulong local41 = 0

		if (local41 >= string11)
            goto INSN_183E60836
        endif
		local41 += local41

		if (constant66 == IDisposable)
            goto INSN_183E60856
        endif
		local41 += 1

		INSN_183E60836:
		  = local41.

		if (local27 != 0)
            goto INSN_183E60899
        endif

		INSN_183E60856:
		local29 += local29
		local41 += 312
		local41 += Enumerator
		return string12
		throw new System.NullReferenceException()

		INSN_183E6088E:

		INSN_183E60899:


