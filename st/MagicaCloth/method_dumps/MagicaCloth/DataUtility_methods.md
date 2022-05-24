Type: DataUtility


	Generated Pseudocode:

	Declaring Type: MagicaCloth.DataUtility
	static System.UInt32 PackPair(System.Int32 v0, System.Int32 v1)
		return v1
		v1 = v0
		return v1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.DataUtility
	static System.Void UnpackPair(System.UInt32 pack, System.Int32& v0, System.Int32& v1)
		v0.m_value = pack
		v1.m_value = pack
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.DataUtility
	static System.UInt32 Pack16(System.Int32 hi, System.Int32 low)
		return low



	Generated Pseudocode:

	Declaring Type: MagicaCloth.DataUtility
	static System.Int32 Unpack16Hi(System.UInt32 pack)
		return pack



	Generated Pseudocode:

	Declaring Type: MagicaCloth.DataUtility
	static System.Int32 Unpack16Low(System.UInt32 pack)
		return pack



	Generated Pseudocode:

	Declaring Type: MagicaCloth.DataUtility
	static System.UInt32 Pack4_28(System.Int32 hi, System.Int32 low)
		return low



	Generated Pseudocode:

	Declaring Type: MagicaCloth.DataUtility
	static System.Int32 Unpack4_28Hi(System.UInt32 pack)
		return pack



	Generated Pseudocode:

	Declaring Type: MagicaCloth.DataUtility
	static System.Int32 Unpack4_28Low(System.UInt32 pack)
		return pack



	Generated Pseudocode:

	Declaring Type: MagicaCloth.DataUtility
	static System.UInt32 Pack8_24(System.Int32 hi, System.Int32 low)
		return low



	Generated Pseudocode:

	Declaring Type: MagicaCloth.DataUtility
	static System.Int32 Unpack8_24Hi(System.UInt32 pack)
		return pack



	Generated Pseudocode:

	Declaring Type: MagicaCloth.DataUtility
	static System.Int32 Unpack8_24Low(System.UInt32 pack)
		return pack



	Generated Pseudocode:

	Declaring Type: MagicaCloth.DataUtility
	static System.UInt64 Pack32(System.Int32 hi, System.Int32 low)
		hi = low
		return hi



	Generated Pseudocode:

	Declaring Type: MagicaCloth.DataUtility
	static System.Int32 Unpack32Hi(System.UInt64 pack)
		return pack



	Generated Pseudocode:

	Declaring Type: MagicaCloth.DataUtility
	static System.Int32 Unpack32Low(System.UInt64 pack)
		return pack



	Generated Pseudocode:

	Declaring Type: MagicaCloth.DataUtility
	static System.UInt64 PackTriple(System.Int32 v0, System.Int32 v1, System.Int32 v2)
		System.Collections.Generic.List`1<System.UInt64> list = new System.Collections.Generic.List`1<System.UInt64>()

		list..ctor()

		list.Add(v0) //(T item)
		v0 = v1

		list.Add(v0) //(T item)
		v0 = v2

		list.Add(v0) //(T item)

		list.Sort()
		System.Int32 _size = list._size

		if (_size == 0)
		    ulong local5 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		endif
        
		T[] _items = list._items
		T local8 = _items[0]

		if (_size > 1)
            goto INSN_181FA2331
        endif
		ulong local9 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items2 = list._items
		System.Int32 _size2 = list._size

		INSN_181FA2331:
		T local12 = _items2[1]

		if (_size2 > 2)
            goto INSN_181FA2345
        endif
		ulong local13 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_181FA2345:
		return local8
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.DataUtility
	static System.Void UnpackTriple(System.UInt64 pack, System.Int32& v0, System.Int32& v1, System.Int32& v2)
		v0.m_value = pack
		v1.m_value = pack
		v2.m_value = pack
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.DataUtility
	static System.UInt64 PackQuater(System.Int32 v0, System.Int32 v1, System.Int32 v2, System.Int32 v3)
		System.Collections.Generic.List`1<System.UInt64> list = new System.Collections.Generic.List`1<System.UInt64>()

		list..ctor()

		list.Add(v0) //(T item)
		v0 = v1

		list.Add(v0) //(T item)
		v0 = v2

		list.Add(v0) //(T item)
		v0 = v3

		list.Add(v0) //(T item)

		list.Sort()
		System.Int32 _size = list._size

		if (_size == 0)
		    ulong local6 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		endif
        
		T[] _items = list._items
		T local9 = _items[0]

		if (_size > 1)
            goto INSN_181FA21BC
        endif
		ulong local10 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items2 = list._items
		System.Int32 _size2 = list._size

		INSN_181FA21BC:
		T local13 = _items2[1]

		if (_size2 > 2)
            goto INSN_181FA21D3
        endif
		ulong local14 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items3 = list._items
		System.Int32 _size3 = list._size

		INSN_181FA21D3:
		T local17 = _items3[2]

		if (_size3 > 3)
            goto INSN_181FA21E7
        endif
		ulong local18 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_181FA21E7:
		return local9
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.DataUtility
	static System.Void UnpackQuater(System.UInt64 pack, System.Int32& v0, System.Int32& v1, System.Int32& v2, System.Int32& v3)
		v0.m_value = pack
		v1.m_value = pack
		v2.m_value = pack
		return


