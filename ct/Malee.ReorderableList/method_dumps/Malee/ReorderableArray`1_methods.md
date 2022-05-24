Type: ReorderableArray`1


	Generated Pseudocode:

	Declaring Type: Malee.ReorderableArray`1
	System.Void .ctor()

		System.Object object = base.Clone()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Malee.ReorderableArray`1
	System.Void .ctor(System.Int32 length)
		System.Collections.Generic.List`1<T> list = new System.Collections.Generic.List`1<T>()

		list..ctor()
		this.array = list

		base..ctor()
		System.Collections.Generic.List`1<T> list2 = new System.Collections.Generic.List`1<T>()

		list2..ctor(length) //(Int32 )
		this.array = list2



	Generated Pseudocode:

	Declaring Type: Malee.ReorderableArray`1
	T get_Item(System.Int32 index)
		System.Collections.Generic.List`1<T> array = this.array

		System.Collections.Generic.IEnumerator`1<T> enumerator = array.GetEnumerator()
		return enumerator
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Malee.ReorderableArray`1
	System.Void set_Item(System.Int32 index, T value)
		System.Collections.Generic.List`1<T> array = this.array

		System.Collections.Generic.IEnumerator`1<T> enumerator = array.GetEnumerator()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Malee.ReorderableArray`1
	System.Int32 get_Length()
		System.Collections.Generic.List`1<T> array = this.array

		System.Collections.Generic.IEnumerator`1<T> enumerator = array.GetEnumerator()
		return enumerator
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Malee.ReorderableArray`1
	System.Boolean get_IsReadOnly()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Malee.ReorderableArray`1
	System.Int32 get_Count()
		System.Collections.Generic.List`1<T> array = this.array

		System.Collections.Generic.IEnumerator`1<T> enumerator = array.GetEnumerator()
		return enumerator
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Malee.ReorderableArray`1
	System.Object Clone()
		System.Collections.Generic.List`1<T> array = this.array
		System.Collections.Generic.List`1<T> list = new System.Collections.Generic.List`1<T>()

		list..ctor(array) //(IEnumerable`1 )
		return list



	Generated Pseudocode:

	Declaring Type: Malee.ReorderableArray`1
	System.Void CopyFrom(System.Collections.Generic.IEnumerable`1<T> value)
		System.Collections.Generic.List`1<T> array = this.array

		array.Clear()
		System.Collections.Generic.List`1<T> array2 = this.array

		System.Collections.Generic.IEnumerator`1<T> enumerator = array2.GetEnumerator()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Malee.ReorderableArray`1
	System.Boolean Contains(T value)
		System.Collections.Generic.List`1<T> array = this.array

		System.Collections.Generic.IEnumerator`1<T> enumerator = array.GetEnumerator()
		return enumerator
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Malee.ReorderableArray`1
	System.Int32 IndexOf(T value)
		System.Collections.Generic.List`1<T> array = this.array

		System.Collections.Generic.IEnumerator`1<T> enumerator = array.GetEnumerator()
		return enumerator
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Malee.ReorderableArray`1
	System.Void Insert(System.Int32 index, T item)
		System.Collections.Generic.List`1<T> array = this.array

		System.Collections.Generic.IEnumerator`1<T> enumerator = array.GetEnumerator()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Malee.ReorderableArray`1
	System.Void RemoveAt(System.Int32 index)
		System.Collections.Generic.List`1<T> array = this.array

		System.Collections.Generic.IEnumerator`1<T> enumerator = array.GetEnumerator()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Malee.ReorderableArray`1
	System.Void Add(T item)
		System.Collections.Generic.List`1<T> array = this.array

		System.Collections.Generic.IEnumerator`1<T> enumerator = array.GetEnumerator()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Malee.ReorderableArray`1
	System.Void AddRange(System.Collections.Generic.IEnumerable`1<T> items)
		System.Collections.Generic.List`1<T> array = this.array

		System.Collections.Generic.IEnumerator`1<T> enumerator = array.GetEnumerator()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Malee.ReorderableArray`1
	System.Void Clear()
		System.Collections.Generic.List`1<T> array = this.array

		System.Collections.Generic.IEnumerator`1<T> enumerator = array.GetEnumerator()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Malee.ReorderableArray`1
	System.Void CopyTo(T[] array, System.Int32 arrayIndex)
		System.Collections.Generic.List`1<T> array = this.array

		System.Collections.Generic.IEnumerator`1<T> enumerator = array.GetEnumerator()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Malee.ReorderableArray`1
	System.Boolean Remove(T item)
		System.Collections.Generic.List`1<T> array = this.array

		System.Collections.Generic.IEnumerator`1<T> enumerator = array.GetEnumerator()
		return enumerator
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Malee.ReorderableArray`1
	T[] ToArray()
		System.Collections.Generic.List`1<T> array = this.array

		System.Collections.Generic.IEnumerator`1<T> enumerator = array.GetEnumerator()
		return enumerator
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Malee.ReorderableArray`1
	System.Collections.Generic.IEnumerator`1<T> GetEnumerator()
		System.Collections.Generic.List`1<T> array = this.array

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		return constant7
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Malee.ReorderableArray`1
	System.Collections.IEnumerator System.Collections.IEnumerable.GetEnumerator()
		System.Collections.Generic.List`1<T> array = this.array

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		return constant7
		throw new System.NullReferenceException()


