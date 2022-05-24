Type: ReadWriteHashSet`1


	Generated Pseudocode:

	Declaring Type: VivoxUnity.Common.ReadWriteHashSet`1
	System.Void Clear()
		System.Collections.Generic.HashSet`1<T> _items = this._items

		System.Collections.IEnumerator enumerator = _items.GetEnumerator()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Common.ReadWriteHashSet`1
	System.Void .ctor()
		System.Collections.Generic.HashSet`1<T> hashSet = new System.Collections.Generic.HashSet`1<T>()

		hashSet..ctor()
		this._items = hashSet

		base..ctor()
		return


