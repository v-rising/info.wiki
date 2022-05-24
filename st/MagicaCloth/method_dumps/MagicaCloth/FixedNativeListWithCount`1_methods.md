Type: FixedNativeListWithCount`1


	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedNativeListWithCount`1
	System.Void .ctor()
		System.Collections.Generic.Queue`1<System.Int32> queue = new System.Collections.Generic.Queue`1<System.Int32>()

		queue..ctor()
		this.useIndexSet = queue
		System.Collections.Generic.HashSet`1<System.Int32> hashSet = new System.Collections.Generic.HashSet`1<System.Int32>()

		hashSet..ctor()
		this.indexDict = hashSet
		System.Collections.Generic.Dictionary`2<T,System.Int32> dictionary = new System.Collections.Generic.Dictionary`2<T,System.Int32>()

		dictionary..ctor()
		this.countDict = dictionary
		System.Collections.Generic.Dictionary`2<T,System.Int32> dictionary2 = new System.Collections.Generic.Dictionary`2<T,System.Int32>()

		dictionary2..ctor()
		this.emptyElement = dictionary2

		base..ctor()
		ulong local6 = 0

		..ctor(4) //(Allocator allocator)
		this.nativeList = local6

		System.Int32 length = .Length
		this.emptyStack = length

		T t = System.Activator.CreateInstance()
		this. = t
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedNativeListWithCount`1
	System.Void .ctor(System.Int32 capacity)
		System.Collections.Generic.Queue`1<System.Int32> queue = new System.Collections.Generic.Queue`1<System.Int32>()

		queue..ctor()
		this.useIndexSet = queue
		System.Collections.Generic.HashSet`1<System.Int32> hashSet = new System.Collections.Generic.HashSet`1<System.Int32>()

		hashSet..ctor()
		this.indexDict = hashSet
		System.Collections.Generic.Dictionary`2<T,System.Int32> dictionary = new System.Collections.Generic.Dictionary`2<T,System.Int32>()

		dictionary..ctor()
		this.countDict = dictionary
		System.Collections.Generic.Dictionary`2<T,System.Int32> dictionary2 = new System.Collections.Generic.Dictionary`2<T,System.Int32>()

		dictionary2..ctor()
		this.emptyElement = dictionary2

		base..ctor()
		ulong local7 = 0

		..ctor(capacity, 4) //(Int32 initialCapacity, Allocator allocator)
		this.nativeList = local7

		System.Int32 length = .Length
		this.emptyStack = length
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedNativeListWithCount`1
	System.Void Dispose()

		[instruction error - managed method being called is null]

		if (constant5 != 0)

		    .Dispose()
		endif
        
		System.Collections.Generic.HashSet`1<System.Int32> useIndexSet = this.useIndexSet
		this.emptyStack = 0

		useIndexSet.Clear()
		System.Collections.Generic.Dictionary`2<T,System.Int32> indexDict = this.indexDict

		indexDict.Clear()
		System.Collections.Generic.Dictionary`2<T,System.Int32> countDict = this.countDict

		countDict.Clear()
		T emptyElement = this.emptyElement

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedNativeListWithCount`1
	System.Void SetEmptyElement(T empty)
		this. = empty
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedNativeListWithCount`1
	System.Int32 Add(T element)
		System.Collections.Generic.Dictionary`2<T,System.Int32> countDict = this.countDict

		System.Boolean boolean = countDict.ContainsKey()

		if (boolean == False)
		    System.Collections.Generic.HashSet`1<System.Int32> useIndexSet = this.useIndexSet

		    System.Int32 length = .Length

		    [instruction error - managed method being called is null]

		    System.Int32 length2 = .Length
		    this.emptyStack = length2

		    System.Int32 int32 = .Dequeue()
		    length = int32

		    [instruction error - managed method being called is null]
		    System.Collections.Generic.Dictionary`2<T,System.Int32> indexDict = this.indexDict

		    System.Boolean boolean2 = indexDict.Add()
		    System.Collections.Generic.Dictionary`2<T,System.Int32> countDict2 = this.countDict

		    countDict2.set_Item()
		    T emptyElement = this.emptyElement

		    emptyElement.set_Item()
		else
		    System.Collections.Generic.Dictionary`2<T,System.Int32> countDict3 = this.countDict

		    System.Int32 item = countDict3.get_Item()
		    T emptyElement2 = this.emptyElement

		    System.Int32 item2 = emptyElement2.get_Item()
		    System.Int32 local16 = item2 + 1

		    emptyElement2.set_Item()
		endif
        
		item2 = item
		return item2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedNativeListWithCount`1
	System.Void Remove(T element)
		System.Collections.Generic.Dictionary`2<T,System.Int32> countDict = this.countDict

		System.Boolean boolean = countDict.ContainsKey(element) //(TKey )

		if (boolean != False)
		    T emptyElement = this.emptyElement

		    System.Int32 item = emptyElement.get_Item(element) //(TKey )

		    if (item <= 1)
                goto INSN_1823B5990
            endif
		    T emptyElement2 = this.emptyElement
		    System.Int32 local7 = item - 1

		    emptyElement2.set_Item(element, local7) //(TKey , TValue )
		endif
        
		return

		INSN_1823B5990:

		System.Int32 item2 = countDict.get_Item()

		[instruction error - managed method being called is null]

		.Enqueue(item2) //(T item)

		System.Boolean boolean2 = .Remove(item2) //(T item)

		System.Boolean boolean3 = .Remove()

		System.Boolean boolean4 = .Remove()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedNativeListWithCount`1
	System.Boolean Exist(T element)
		System.Collections.Generic.Dictionary`2<T,System.Int32> countDict = this.countDict

		System.Collections.Generic.ICollection`1<T> keys = countDict.Keys
		return keys
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedNativeListWithCount`1
	System.Int32 GetUseCount(T element)
		T emptyElement = this.emptyElement

		System.Boolean boolean = emptyElement.ContainsKey(element) //(TKey )

		if (boolean == False)
		    ulong local4 = 0
		    return local4
		endif
        
		T emptyElement2 = this.emptyElement

		[instruction error - managed method being called is null]
		return constant11
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedNativeListWithCount`1
	System.Int32 get_Length()
		System.Collections.Generic.Queue`1<System.Int32> emptyStack = this.emptyStack
		return emptyStack



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedNativeListWithCount`1
	System.Int32 get_Count()
		System.Collections.Generic.Dictionary`2<T,System.Int32> indexDict = this.indexDict
		System.Int32 count = indexDict.count
		return count
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedNativeListWithCount`1
	T get_Item(System.Int32 index)

		[instruction error - managed method being called is null]
		return constant1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedNativeListWithCount`1
	System.Void set_Item(System.Int32 index, T value)

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedNativeListWithCount`1
	System.Void Clear()

		.Clear()
		System.Collections.Generic.HashSet`1<System.Int32> useIndexSet = this.useIndexSet
		this.emptyStack = 0

		useIndexSet.Clear()
		System.Collections.Generic.Dictionary`2<T,System.Int32> indexDict = this.indexDict

		indexDict.Clear()
		System.Collections.Generic.Dictionary`2<T,System.Int32> countDict = this.countDict

		countDict.Clear()
		T emptyElement = this.emptyElement

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedNativeListWithCount`1
	T[] ToArray()

		[instruction error - managed method being called is null]
		return constant1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.FixedNativeListWithCount`1
	Unity.Collections.NativeArray`1<T> ToJobArray()

		Unity.Collections.NativeArray`1<T> nativeArray = .AsArray()
		this. = constant2
		return this


