Type: FixedNativeList`1


	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedNativeList`1
	System.Void .ctor()
		System.Collections.Generic.Queue`1<System.Int32> local1 = new System.Collections.Generic.Queue`1<System.Int32>()

		local1..ctor()
		local1. = local1
		System.Collections.Generic.HashSet`1<System.Int32> local2 = new System.Collections.Generic.HashSet`1<System.Int32>()

		local2..ctor()
		local2. = local2
		ulong local3 = 0

		base..ctor()
		ulong local4 = 0

		..ctor()
		this.nativeArray0 = local4



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedNativeList`1
	System.Void Dispose()

		[instruction error - managed method being called is null]

		if (constant5 != 0)
		    throw new System.MissingMethodException()
		endif
        

		[instruction error - managed method being called is null]

		if (constant14 == 0)
            goto INSN_1823B6F25
        endif
		throw new System.MissingMethodException()

		INSN_1823B6F25:
		  = this.
		ulong local3 = 0
		this.nativeLength = local3

		.Clear()
		  = this.

		.Clear()
		this. = local3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedNativeList`1
	System.Int32 Add(T element)
		  = this.
		ulong local2 = 0



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedNativeList`1
	System.Void Remove(System.Int32 index)
		  = this.

		System.Boolean boolean = .Contains(index) //(T item)

		if (boolean != False)
		      = this.

		    .Enqueue(index) //(T item)
		      = this.

		    System.Boolean boolean2 = .Remove(index) //(T item)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedNativeList`1
	System.Boolean Exists(System.Int32 index)
		  = this.

		System.Boolean boolean = .Contains(index) //(T item)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedNativeList`1
	System.Int32 get_Length()
		System.Int32 nativeLength = this.nativeLength
		return nativeLength



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedNativeList`1
	System.Int32 get_Count()
		  = this.
		return 
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedNativeList`1
	T get_Item(System.Int32 index)
		Unity.Collections.NativeArray`1<T> nativeArray0 = this.nativeArray0
		return nativeArray0



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedNativeList`1
	System.Void set_Item(System.Int32 index, T value)
		Unity.Collections.NativeArray`1<T> nativeArray0 = this.nativeArray0
		index.m_value = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedNativeList`1
	System.Void Clear()
		  = this.
		this.nativeLength = 0

		.Clear()
		  = this.

		.Clear()
		this. = 0
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedNativeList`1
	Unity.Collections.NativeArray`1<T> ToJobArray()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedNativeList`1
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

	Declaring Type: MagicaCloth.FixedNativeList`1
	System.Void SyncBuffer()

		[instruction error - managed method being called is null]

		if (constant1 != 0)


