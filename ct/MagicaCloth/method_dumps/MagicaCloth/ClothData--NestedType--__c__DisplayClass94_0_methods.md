Type: <>c__DisplayClass94_0


	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData/<>c__DisplayClass94_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData/<>c__DisplayClass94_0
	System.Int32 <GetUseParentVertexList>b__0(System.Int32 a, System.Int32 b)
		System.Collections.Generic.List`1<System.Single> depthList = this.depthList
		ulong local4 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		System.Collections.Generic.List`1<System.Single> depthList2 = this.depthList
		T[] _items = depthList._items
		T t = _items[a]
		ulong local8 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		if (t <= "{il2cpp array field local9->}")
		    System.Collections.Generic.List`1<System.Single> depthList3 = this.depthList
		    ulong local11 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    System.Collections.Generic.List`1<System.Single> depthList4 = this.depthList
		    T[] _items2 = depthList3._items
		    T t2 = _items2[a]
		    ulong local15 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items3 = depthList4._items
		    T t3 = _items3[b]

		    if (t3 <= t2)
		        System.Collections.Generic.List`1<System.Single> nearFixedDistList = this.nearFixedDistList
		        ulong local19 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        System.Collections.Generic.List`1<System.Single> nearFixedDistList2 = this.nearFixedDistList
		        T[] _items4 = nearFixedDistList._items
		        T t4 = _items4[a]
		        ulong local23 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        if (t4 > "{il2cpp array field local24->}")
                    goto INSN_183BFE261
                endif
		    endif
            
		    return 1
		endif
        
		throw new System.NullReferenceException()


