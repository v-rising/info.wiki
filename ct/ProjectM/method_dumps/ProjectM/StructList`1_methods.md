Type: StructList`1


	Generated Pseudocode:

	Declaring Type: ProjectM.StructList`1
	System.Int32 get_Count()
		System.Int32 _Count = this._Count
		return _Count



	Generated Pseudocode:

	Declaring Type: ProjectM.StructList`1
	System.Void .ctor(System.Int32 capacity)

		base..ctor()
		T[] local3 = new T[capacity]
		this.Values = local3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StructList`1
	System.Void Add(T value)
		T[] values = this.Values
		System.Int32 _Count = this._Count

		this.GrowArray()
		T[] values2 = this.Values
		System.Int32 _Count2 = this._Count
		System.Int32 local6 = _Count2 + 1
		this._Count = local6
		local6 = _Count2
		local6 += 4
		this. = value
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StructList`1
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

	Declaring Type: ProjectM.StructList`1
	System.Void RemoveAtSwapBack(System.Int32 index)
		System.Int32 _Count = this._Count
		System.Int32 local3 = _Count - 1
		this._Count = local3

		if (index < local3)
		    T[] values = this.Values
		    System.Int32 length = values.Length
		    local3 = index
		    index = _Count
		    values. = _Count
		endif
        
		T[] values2 = this.Values
		System.Int32 _Count2 = this._Count
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StructList`1
	System.Void RemoveAtShift(System.Int32 index)
		System.Int32 _Count = this._Count

		if (index < _Count)
		    T[] values = this.Values
		    _Count -= index
		    index += 1

		    System.Array.Copy(values, index, values, index, _Count) //(Array sourceArray, Int32 sourceIndex, Array destinationArray, Int32 destinationIndex, Int32 length)
		endif
        
		T[] values2 = this.Values
		System.Int32 _Count2 = this._Count
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StructList`1
	System.Void Clear()
		System.Int32 _Count = this._Count
		T[] values = this.Values
		ulong local4 = 0

		System.Array.Clear(values, local4, _Count) //(Array array, Int32 index, Int32 length)
		this._Count = 0
		return


