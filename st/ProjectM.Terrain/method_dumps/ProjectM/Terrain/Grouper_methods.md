Type: Grouper


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.Grouper
	System.Collections.Generic.List`1<System.Collections.Generic.List`1<ProjectM.Terrain.Grouper/Point>> get_Groups()
		System.Collections.Generic.List`1<System.Collections.Generic.List`1<ProjectM.Terrain.Grouper/Point>> Groups = this.<Groups>k__BackingField
		return Groups



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.Grouper
	System.Void .ctor()

		base..ctor()
		System.Collections.Generic.List`1<System.Collections.Generic.List`1<ProjectM.Terrain.Grouper/Point>> list = new System.Collections.Generic.List`1<System.Collections.Generic.List`1<ProjectM.Terrain.Grouper/Point>>()

		list..ctor()
		this.<Groups>k__BackingField = list



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.Grouper
	System.Void AddPoint(Unity.Mathematics.float2 position, System.Int32 index)
		System.Collections.Generic.List`1<System.Collections.Generic.List`1<ProjectM.Terrain.Grouper/Point>> Groups = this.<Groups>k__BackingField

		if ( == 0)
		    System.Collections.Generic.List`1<ProjectM.Terrain.Grouper/Point> list = new System.Collections.Generic.List`1<ProjectM.Terrain.Grouper/Point>()

		    list..ctor()

		    Groups.Add(list) //(T item)
		endif
        

		if ( > 0)
            goto INSN_181816372
        endif
		ulong local6 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_181816372:
		T[] _items = Groups._items
		T local9 = _items[0]
		ulong local10 = 0

		[instruction error - managed method being called is null]

		local9.Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.Grouper
	System.Void PerformGrouping(System.Int32 maxCountInGroup)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<System.Collections.Generic.List`1<ProjectM.Terrain.Grouper/Point>> Groups = this.<Groups>k__BackingField
		System.Int32 _size = Groups._size

		if (local2 < _size)
		    ulong local6 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = Groups._items
		    T t = _items[local2]

		    if ( > constant19)

		        System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		        T current = enumerator.current

		        System.Boolean boolean = .MoveNext()

		        if (boolean != False)

		            Unity.Mathematics.float2 float2 = Unity.Mathematics.math.min()

		            Unity.Mathematics.float2 float22 = Unity.Mathematics.math.max()
		        endif
                
		        local2 += 1

		        .Dispose()

		        if (constant30 != 0)
                    goto INSN_181816881
                endif

		        if (local2 == 0)
                    goto INSN_181816704
                endif
		        System.Int32 -1 = 4294967295

		        INSN_181816704:
		        System.Collections.Generic.List`1<ProjectM.Terrain.Grouper/Point> list = new System.Collections.Generic.List`1<ProjectM.Terrain.Grouper/Point>()

		        list..ctor()

		        list.Add()
		          = .
		        ulong local25 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		          = .

		        if (constant31 == 0)

		            if (local11 <= constant29)
                        goto INSN_181816836
                    endif
		        else

		            if (local12 <= local2)
                        goto INSN_181816836
                    endif
		        endif
                

		        list.Add()

		        Unity.Collections.ListExtensions.RemoveAtSwapBack<ProjectM.Terrain.Grouper/Point>()

		        INSN_181816836:
		    endwhile
            
		    goto INSN_1818167E4
            
		endif
        
		local2 += 1
		endif
    
		return

		INSN_181816881:


