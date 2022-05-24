Type: FastIterationDictionary`2


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.FastIterationDictionary`2
	System.Int32 get_Count()
		System.Collections.Generic.Dictionary`2<TKey,System.Int32> _KeyToIndex = this._KeyToIndex

		System.Collections.Generic.ICollection`1<TKey> keys = _KeyToIndex.Keys
		return keys
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.FastIterationDictionary`2
	System.Void .ctor(System.Int32 capacity)

		base..ctor()
		TValue[] local3 = new TValue[capacity]
		this.Values = local3
		TKey[] local4 = new TKey[capacity]
		this._IndexToKey = local4
		System.Collections.Generic.Dictionary`2<TKey,System.Int32> dictionary = new System.Collections.Generic.Dictionary`2<TKey,System.Int32>()

		dictionary..ctor(capacity) //(Int32 )
		this._KeyToIndex = dictionary
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.FastIterationDictionary`2
	System.Boolean TryGetIndex(TKey key, System.Int32& index)
		System.Collections.Generic.Dictionary`2<TKey,System.Int32> _KeyToIndex = this._KeyToIndex

		System.Collections.Generic.ICollection`1<TKey> keys = _KeyToIndex.Keys
		return keys
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.FastIterationDictionary`2
	TValue Get(TKey key)
		System.Collections.Generic.Dictionary`2<TKey,System.Int32> _KeyToIndex = this._KeyToIndex

		System.Boolean boolean = _KeyToIndex.TryGetValue()

		if (boolean != False)
		    TValue[] values = this.Values
		    TValue tValue = values[local2]
		    return tValue
		    throw new System.NullReferenceException()
		endif
        
		System.Collections.Generic.KeyNotFoundException keyNotFoundException = new System.Collections.Generic.KeyNotFoundException()

		keyNotFoundException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.FastIterationDictionary`2
	System.Int32 Add(TKey key, TValue value)
		System.Collections.Generic.Dictionary`2<TKey,System.Int32> _KeyToIndex = this._KeyToIndex

		System.Boolean boolean = _KeyToIndex.ContainsKey(key) //(TKey )

		if (boolean == False)
		    System.Collections.Generic.Dictionary`2<TKey,System.Int32> _KeyToIndex2 = this._KeyToIndex

		    System.Int32 count = _KeyToIndex2.get_Count()

		    this.GrowArraysIfNeeded(count) //(Int32 )
		    TValue[] values = this.Values
		    values[0] = value
		    TKey[] _IndexToKey = this._IndexToKey
		    _IndexToKey[0] = key
		    System.Collections.Generic.Dictionary`2<TKey,System.Int32> _KeyToIndex3 = this._KeyToIndex

		    _KeyToIndex3.Add(key, count) //(TKey , TValue )
		    return count
		    throw new System.NullReferenceException()
		endif
        
		throw new System.NullReferenceException()

		System.String string = System.String.Concat()
		System.Exception exception = new System.Exception()

		exception..ctor(string) //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.FastIterationDictionary`2
	System.Void Remove(TKey key)
		System.Collections.Generic.Dictionary`2<TKey,System.Int32> _KeyToIndex = this._KeyToIndex

		System.Boolean boolean = _KeyToIndex.TryGetValue()

		if (boolean != False)
		    System.Collections.Generic.Dictionary`2<TKey,System.Int32> _KeyToIndex2 = this._KeyToIndex

		    System.Int32 count = _KeyToIndex2.get_Count()
		    System.Int32 local7 = count - 1

		    if (local2 != local7)
		        TKey[] _IndexToKey = this._IndexToKey
		        TValue[] values = this.Values
		         local10 = _IndexToKey[]
		        System.Int32 length = values.Length
		         local12 = values[]
		        values. = local12
		        TKey[] _IndexToKey2 = this._IndexToKey
		        _IndexToKey2. = local10
		        System.Collections.Generic.Dictionary`2<TKey,System.Int32> _KeyToIndex3 = this._KeyToIndex

		        _KeyToIndex3.set_Item()
		    endif
            
		    TValue[] values2 = this.Values
		    TKey[] _IndexToKey3 = this._IndexToKey
		    System.Collections.Generic.Dictionary`2<TKey,System.Int32> _KeyToIndex4 = this._KeyToIndex

		    System.Boolean boolean2 = _KeyToIndex4.Remove(key) //(TKey )
		    return
		    throw new System.NullReferenceException()
		endif
        
		System.Collections.Generic.KeyNotFoundException keyNotFoundException = new System.Collections.Generic.KeyNotFoundException()

		keyNotFoundException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.FastIterationDictionary`2
	System.Void Clear()
		TValue[] values = this.Values
		System.Collections.Generic.Dictionary`2<TKey,System.Int32> _KeyToIndex = this._KeyToIndex

		System.Int32 count = _KeyToIndex.get_Count()
		ulong local5 = 0

		System.Array.Clear(values, local5, count) //(Array array, Int32 index, Int32 length)
		System.Collections.Generic.Dictionary`2<TKey,System.Int32> _KeyToIndex2 = this._KeyToIndex
		TKey[] _IndexToKey = this._IndexToKey

		System.Int32 count2 = _KeyToIndex2.get_Count()
		ulong local10 = 0
		count = count2

		System.Array.Clear(_IndexToKey, local10, count) //(Array array, Int32 index, Int32 length)
		System.Collections.Generic.Dictionary`2<TKey,System.Int32> _KeyToIndex3 = this._KeyToIndex

		System.Collections.Generic.ICollection`1<TKey> keys = _KeyToIndex3.Keys
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.FastIterationDictionary`2
	System.Void GrowArraysIfNeeded(System.Int32 index)
		TValue[] values = this.Values
		System.Int32 length = values.Length
		length += length
		index = length

		System.Array.Resize()
		index = length

		System.Array.Resize()
		return
		throw new System.NullReferenceException()


