Type: ReferenceDataBuilder`1


	Generated Pseudocode:

	Declaring Type: MagicaCloth.ReferenceDataBuilder`1
	System.Void Init(System.Int32 indexCount)
		ulong local2 = 0
		this.indexCount = indexCount

		if (indexCount > 0)
		      = this.
		    System.Collections.Generic.List`1<System.Int32> list = new System.Collections.Generic.List`1<System.Int32>()

		    list..ctor()

		    list.Add()
		    local2 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ReferenceDataBuilder`1
	System.Void AddData(T data, System.Int32[] indexes)
		  = this.

		System.Int32 count = .get_Count()
		  = this.

		.Add(data) //(T )
		  = this.
		System.Collections.Generic.List`1<System.Int32> list = new System.Collections.Generic.List`1<System.Int32>()

		list..ctor()

		data.Add(list) //(T item)
		ulong local5 = 0
		System.Int32 length = indexes.Length

		if (local5 < length)
		      = this.
		    System.Int32 int32 = indexes[local5]
		    ulong local8 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = list._items
		    T t = _items[int32]

		    t.Add(count) //(T item)
		      = this.
		    ulong local11 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items2 = list._items
		    T t2 = _items2[count]
		    count = int32

		    t2.Add(count) //(T item)
		    local5 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ReferenceDataBuilder`1
	System.ValueTuple`2<System.Collections.Generic.List`1<MagicaCloth.ReferenceDataIndex>,System.Collections.Generic.List`1<T>> GetDirectReferenceData()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Collections.Generic.List`1<MagicaCloth.ReferenceDataIndex> list = new System.Collections.Generic.List`1<MagicaCloth.ReferenceDataIndex>()

		list..ctor()
		  = list.
		T[] _items = list._items

		if ("{il2cpp array field local4->}" == 1)
		endif
        
		  = new ()
		  = list.
		System.Int32 length = _items.Length
		ulong local6 = 0
		ulong local7 = 0
		System.Int32 length2 = _items.Length

		if (local7 >= length2)
            goto INSN_18575D7DA
        endif
		ulong local9 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		System.Int32 length3 = _items.Length

		list.Add(local6) //(T item)

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_18575D6C0
        endif
		  = boolean.

		list.Add(boolean) //(T )

		INSN_18575D6C0:
		local2 += 1
		ulong local16 = 0

		if (local16 >= constant33)
            goto INSN_18575D767
        endif
		local16 += local16
		local16 += 1

		INSN_18575D767:
		  = local16.

		if (local1 != 0)
            goto INSN_18575D83C
        endif
		 += IDisposable
		local1 += 312
		local1 += Enumerator

		if (local2 == 0)
            goto INSN_18575D7C9
        endif
		System.Int32 -1 = 4294967295

		INSN_18575D7C9:
		local7 += 1

		INSN_18575D7DA:
		ulong local20 = 0
		  = local20.

		[instruction error - managed method being called is null]
		return constant47
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18575D83C:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ReferenceDataBuilder`1
	System.ValueTuple`3<System.Collections.Generic.List`1<MagicaCloth.ReferenceDataIndex>,System.Collections.Generic.List`1<System.Int32>,System.Collections.Generic.List`1<System.Collections.Generic.List`1<System.Int32>>> GetIndirectReferenceData()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<MagicaCloth.ReferenceDataIndex> list = new System.Collections.Generic.List`1<MagicaCloth.ReferenceDataIndex>()

		list..ctor()
		ulong local5 = 0
		ulong local6 = 0
		ulong local7 = 0
		System.Int32 32 = 32

		while (local7 < )
		    ulong local8 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = list._items
		     local10 = _items[]
		      = .

		    list.Add(local5) //(T item)
		    local6 += 1
		     += 8
		    local7 = local6
		endwhile
        
		System.Collections.Generic.List`1<System.Int32> list2 = new System.Collections.Generic.List`1<System.Int32>()

		list2..ctor()

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_1857602B2
        endif

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_1857601C4
        endif

		list2.Add(local2) //(T item)

		INSN_1857601C4:
		local3 += 1
		ulong local20 = 0

		if (local20 >= Add)
            goto INSN_185760247
        endif
		local20 += local20

		if ( == IDisposable)
            goto INSN_185760274
        endif
		local20 += 1

		INSN_185760247:
		ulong local22 = 0
		  = local20.

		if (local2 != 0)
            goto INSN_1857606AC
        endif

		INSN_185760274:
		 += IDisposable
		local20 += 312
		local20 += Enumerator

		if (local3 == 0)
            goto INSN_185760140
        endif
		System.Int32 -1 = 4294967295

		if ( != 176)
            goto INSN_185760140
        endif

		INSN_1857602B2:
		local23 += 1
		ulong local25 = 0

		if (local25 >= local22)
            goto INSN_185760337
        endif
		local25 += local25

		if ( == IDisposable)
            goto INSN_185760367
        endif
		local25 += 1

		INSN_185760337:
		  = local25.

		if (local2 != 0)
            goto INSN_1857606BC
        endif

		INSN_185760367:
		 += IDisposable
		local25 += 312
		local25 += Enumerator

		if (local23 == 0)
            goto INSN_185760397
        endif
		System.Int32 local28 = local23 - 1

		INSN_185760397:
		System.Collections.Generic.List`1<System.Collections.Generic.List`1<System.Int32>> list3 = new System.Collections.Generic.List`1<System.Collections.Generic.List`1<System.Int32>>()

		list3..ctor()

		if (local25 >= constant72)
            goto INSN_185760624
        endif
		ulong local30 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		System.Collections.Generic.List`1<System.Int32> list4 = new System.Collections.Generic.List`1<System.Int32>()

		list4..ctor()

		System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
            goto INSN_185760504
        endif

		System.Int32 int32 = .IndexOf(local25) //(T item)

		list4.Add(local25) //(T item)

		INSN_185760504:
		int32 = local28
		local28 += 1
		ulong local38 = 0

		if (local38 >= Add)
            goto INSN_1857605A7
        endif
		local38 += local38

		if ( == IDisposable)
            goto INSN_1857605D1
        endif
		local38 += 1

		INSN_1857605A7:
		  = local38.

		if (local2 != 0)
            goto INSN_1857606DC
        endif

		INSN_1857605D1:
		 += IDisposable
		local38 += 312
		local38 += Enumerator

		if (local28 == 0)
            goto INSN_185760601
        endif
		System.Int32 local41 = local28 - 1
		if ( == 322) local28 = local41

		INSN_185760601:

		list3.Add(list4) //(T item)
		local25 += 1

		INSN_185760624:
		ulong local42 = 0

		..ctor(list, list2, list3) //(T1 item1, T2 item2, T3 item3)
		return constant104
		throw new System.NullReferenceException()

		INSN_1857606AC:
		throw new System.NullReferenceException()

		INSN_1857606BC:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1857606DC:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ReferenceDataBuilder`1
	System.Void .ctor()
		System.Collections.Generic.List`1<T> list = new System.Collections.Generic.List`1<T>()

		list..ctor()
		list. = list
		System.Collections.Generic.List`1<System.Collections.Generic.List`1<System.Int32>> list2 = new System.Collections.Generic.List`1<System.Collections.Generic.List`1<System.Int32>>()

		list2..ctor()
		list2. = list2
		System.Collections.Generic.List`1<System.Collections.Generic.List`1<System.Int32>> list3 = new System.Collections.Generic.List`1<System.Collections.Generic.List`1<System.Int32>>()

		list3..ctor()
		list3. = list3

		base..ctor()
		return


