Type: ConstantNameCache


	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.ConstantNameCache
	System.Void .ctor(System.Int32 capacity)

		base..ctor()
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor(capacity) //(Int32 capacity)
		this._CachedStrings = list

		this.CreateStrings(capacity) //(Int32 count)
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.ConstantNameCache
	System.String GetConstantName(System.Int32 index)
		System.Collections.Generic.List`1<System.String> _CachedStrings = this._CachedStrings
		System.Int32 _size = _CachedStrings._size
		System.Int32 local4 = index + 1

		this.CreateStrings(local4) //(Int32 count)
		System.Collections.Generic.List`1<System.String> _CachedStrings2 = this._CachedStrings
		ulong local7 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = _CachedStrings2._items
		T t = _items[index]
		return t
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.ConstantNameCache
	System.Void CreateStrings(System.Int32 count)
		System.Collections.Generic.List`1<System.String> _CachedStrings = this._CachedStrings
		System.Int32 _size = _CachedStrings._size

		if (_size < count)
		    System.Collections.Generic.List`1<System.String> _CachedStrings2 = this._CachedStrings

		    System.String string = System.String.Format("Constant_{0}", _CachedStrings) //(String format, Object arg0)

		    _CachedStrings2.Add(string) //(T item)
		    _size += 1
		endif
        
		return
		throw new System.NullReferenceException()


