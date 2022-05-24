Type: StructList`1


	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.StructList`1
	System.Int32 get_Count()
		System.Int32 _Count = this._Count
		return _Count



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.StructList`1
	System.Void .ctor(System.Int32 capacity)

		base..ctor()
		T[] local3 = new T[capacity]
		this.Values = local3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.StructList`1
	System.Void Add(T value)
		T[] values = this.Values
		System.Int32 _Count = this._Count

		this.GrowArray()
		T[] values2 = this.Values
		System.Int32 _Count2 = this._Count
		System.Int32 local6 = _Count2 + 1
		this._Count = local6
		  = .
		_Count2 += 1
		_Count2 += values2
		_Count2.m_value = constant6
		_Count2. = 
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.StructList`1
	System.Void GrowArray()
		T[] values = this.Values
		System.Int32 length = values.Length

		if (length != 0)
		else
		endif
        

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.StructList`1
	System.Void RemoveAtSwapBack(System.Int32 index)
		System.Int32 _Count = this._Count
		System.Int32 local3 = _Count - 1
		this._Count = local3

		if (index < local3)
		    T[] values = this.Values
		    System.Int32 local5 = _Count - 1
		    System.Int32 length = values.Length
		    System.Int32 local7 = local5 + 1
		    local7 += values
		    local5 = index
		    local5 += 1
		    values += local5
		    values. = constant3
		      = local7.
		    values. = 
		endif
        
		T[] values2 = this.Values
		ulong local10 = 0
		System.Int32 _Count2 = this._Count
		_Count2 += 1
		values2 += _Count2
		values2. = local10
		values2. = local10
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.StructList`1
	System.Void RemoveAtShift(System.Int32 index)
		System.Int32 _Count = this._Count
		this._Count = _Count

		if (index < _Count)
		    T[] values = this.Values
		    _Count -= index
		    index += 1

		    System.Array.Copy(values, index, values, index, _Count) //(Array sourceArray, Int32 sourceIndex, Array destinationArray, Int32 destinationIndex, Int32 length)
		endif
        
		T[] values2 = this.Values
		ulong local6 = 0
		System.Int32 _Count2 = this._Count
		_Count2 += 1
		values2 += _Count2
		values2. = local6
		values2. = local6
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.StructList`1
	System.Void Clear()
		System.Int32 _Count = this._Count
		T[] values = this.Values
		ulong local4 = 0

		System.Array.Clear(values, local4, _Count) //(Array array, Int32 index, Int32 length)
		this._Count = 0
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.StructList`1
	T[] ToArray()
		System.Int32 _Count = this._Count
		T[] local2 = new T[_Count]
		ulong local3 = 0

		if ( > local3)
		    T[] values = this.Values
		    System.Int32 0 = 0
		     += local3
		    local2[0] = 
		    local2[0] = 
		    local3 += 1
		endif
        
		return local2
		throw new System.NullReferenceException()


