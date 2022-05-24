Type: FixedTransformAccessArray


	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedTransformAccessArray
	System.Void .ctor(System.Int32 desiredJobCount)
		System.Collections.Generic.Queue`1<System.Int32> queue = new System.Collections.Generic.Queue`1<System.Int32>()

		queue..ctor()
		this.emptyStack = queue
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> dictionary = new System.Collections.Generic.Dictionary`2<System.Int32,System.Int32>()

		dictionary..ctor()
		this.useIndexDict = dictionary
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> dictionary2 = new System.Collections.Generic.Dictionary`2<System.Int32,System.Int32>()

		dictionary2..ctor()
		this.indexDict = dictionary2
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> dictionary3 = new System.Collections.Generic.Dictionary`2<System.Int32,System.Int32>()

		dictionary3..ctor()
		this.referenceDict = dictionary3

		base..ctor()
		ulong local9 = 0

		..ctor(local9, desiredJobCount) //(Int32 capacity, Int32 desiredJobCount)
		this.transformArray = local8

		System.Int32 length = .length
		this.nativeLength = length
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedTransformAccessArray
	System.Void .ctor(System.Int32 capacity, System.Int32 desiredJobCount)
		System.Collections.Generic.Queue`1<System.Int32> queue = new System.Collections.Generic.Queue`1<System.Int32>()

		queue..ctor()
		this.emptyStack = queue
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> dictionary = new System.Collections.Generic.Dictionary`2<System.Int32,System.Int32>()

		dictionary..ctor()
		this.useIndexDict = dictionary
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> dictionary2 = new System.Collections.Generic.Dictionary`2<System.Int32,System.Int32>()

		dictionary2..ctor()
		this.indexDict = dictionary2
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> dictionary3 = new System.Collections.Generic.Dictionary`2<System.Int32,System.Int32>()

		dictionary3..ctor()
		this.referenceDict = dictionary3

		base..ctor()

		..ctor(capacity, desiredJobCount) //(Int32 capacity, Int32 desiredJobCount)
		this.transformArray = local9

		System.Int32 length = .length
		this.nativeLength = length
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedTransformAccessArray
	System.Int32 Add(UnityEngine.Transform element)

		System.Int32 instanceID = element.GetInstanceID()
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> referenceDict = this.referenceDict
		throw new System.NullReferenceException()

		if (local5 == 0)
		    System.Collections.Generic.Queue`1<System.Int32> emptyStack = this.emptyStack

		    System.Int32 length = .length

		    .Add(element) //(Transform transform)

		    System.Int32 int32 = .Dequeue()
		    length = int32

		    .set_Item(int32, element) //(Int32 index, Transform value)
		    System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> useIndexDict = this.useIndexDict
		    int32 = length
		    throw new System.NullReferenceException()
		    System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> indexDict = this.indexDict
		    instanceID = length
		    int32 = instanceID
		    throw new System.NullReferenceException()
		    System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> referenceDict2 = this.referenceDict
		    int32 = instanceID
		    throw new System.NullReferenceException()

		    System.Int32 length2 = .length
		    this.nativeLength = length2
		    length2 = length
		    return length2
		endif
        
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> referenceDict3 = this.referenceDict

		System.Int32 item = referenceDict3.Item
		System.Int32 local22 = item + 1
		throw new System.NullReferenceException()
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> indexDict2 = this.indexDict

		System.Int32 item2 = indexDict2.Item
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedTransformAccessArray
	System.Void Remove(System.Int32 index)
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> useIndexDict = this.useIndexDict
		throw new System.NullReferenceException()

		if (local3 != 0)
		    System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> useIndexDict2 = this.useIndexDict

		    System.Int32 item = useIndexDict2.Item
		    System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> referenceDict = this.referenceDict
		    index = item

		    System.Int32 item2 = referenceDict.Item
		    ulong local9 = 0

		    .set_Item(index, local9) //(Int32 index, Transform value)
		    System.Collections.Generic.Queue`1<System.Int32> emptyStack = this.emptyStack

		    emptyStack.Enqueue(index) //(T item)
		    System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> useIndexDict3 = this.useIndexDict

		    System.Boolean boolean = useIndexDict3.Remove(index) //(TKey key)
		    System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> indexDict = this.indexDict
		    index = item

		    System.Boolean boolean2 = indexDict.Remove(index) //(TKey key)
		    System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> referenceDict2 = this.referenceDict
		    index = item

		    System.Boolean boolean3 = referenceDict2.Remove(index) //(TKey key)

		    System.Int32 length = .length
		    this.nativeLength = length
		endif
        
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedTransformAccessArray
	System.Boolean Exist(System.Int32 index)
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> useIndexDict = this.useIndexDict

		System.Boolean boolean = useIndexDict.ContainsKey(index) //(TKey key)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedTransformAccessArray
	System.Boolean Exist(UnityEngine.Transform element)
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(element, local3) //(Object x, Object y)

		if (boolean == False)
		    System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> indexDict = this.indexDict

		    System.Int32 instanceID = element.GetInstanceID()

		    System.Boolean boolean2 = indexDict.ContainsKey(instanceID) //(TKey key)
		    return boolean2
		endif
        
		ulong local9 = 0
		return local9
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedTransformAccessArray
	System.Int32 get_Count()
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> useIndexDict = this.useIndexDict

		System.Int32 count = useIndexDict.Count
		return count
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedTransformAccessArray
	System.Int32 get_Length()
		System.Int32 nativeLength = this.nativeLength
		return nativeLength



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedTransformAccessArray
	UnityEngine.Transform get_Item(System.Int32 index)

		UnityEngine.Transform item = .Item
		return item



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedTransformAccessArray
	System.Int32 GetIndex(UnityEngine.Transform element)
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(element, local3) //(Object x, Object y)

		if (boolean == False)

		    System.Int32 instanceID = element.GetInstanceID()
		    System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> indexDict = this.indexDict
		    throw new System.NullReferenceException()

		    if (local8 != 0)
		        System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> indexDict2 = this.indexDict

		        System.Int32 item = indexDict2.Item
		        return item
		    endif
            
		    return -1
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedTransformAccessArray
	System.Void Clear()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> useIndexDict = this.useIndexDict

		System.Collections.Generic.Dictionary`2/KeyCollection<System.Int32,System.Int32> keys = useIndexDict.Keys

		System.Collections.Generic.Dictionary`2/KeyCollection/Enumerator<TKey,TValue> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    System.Collections.Generic.Queue`1<System.Int32> emptyStack = this.emptyStack

		    emptyStack.Enqueue(local1) //(T item)
		endif
        
		ulong local10 = 0

		.Dispose()

		if (local9 != 0)
            goto INSN_183B1349B
        endif

		.Clear()

		if ( <= 0)
            goto INSN_183B1344B
        endif
		ulong local12 = 0

		.set_Item(local10, local12) //(Int32 index, Transform value)
		local10 += 1

		INSN_183B1344B:

		.Clear()

		.Clear()
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_183B1349B:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedTransformAccessArray
	System.Void Dispose()

		System.Boolean isCreated = .isCreated

		if (isCreated != False)

		    .Dispose()
		endif
        
		System.Collections.Generic.Queue`1<System.Int32> emptyStack = this.emptyStack

		emptyStack.Clear()
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> useIndexDict = this.useIndexDict

		useIndexDict.Clear()
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> indexDict = this.indexDict

		indexDict.Clear()
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> referenceDict = this.referenceDict

		referenceDict.Clear()
		this.nativeLength = 0
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedTransformAccessArray
	UnityEngine.Jobs.TransformAccessArray GetTransformAccessArray()
		UnityEngine.Jobs.TransformAccessArray transformArray = this.transformArray
		return transformArray


