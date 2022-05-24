Type: DeformerSelection


	Generated Pseudocode:

	Declaring Type: MagicaCloth.SelectionData/DeformerSelection
	System.Int32 GetDataHash()
		System.Collections.Generic.List`1<System.Int32> selectData = this.selectData

		System.Int32 dataHash = MagicaCloth.DataHashExtensions.GetDataHash<System.Int32>(selectData) //(List`1 data)
		return dataHash



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SelectionData/DeformerSelection
	System.Boolean Compare(MagicaCloth.SelectionData/DeformerSelection data)
		System.Collections.Generic.List`1<System.Int32> selectData = this.selectData
		System.Collections.Generic.List`1<System.Int32> selectData2 = data.selectData
		System.Int32 _size = selectData2._size

		if ( == _size)
		    ulong local5 = 0
		    System.Int32 32 = 32

		    while (local5 < )
		        ulong local6 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = selectData._items
		        System.Collections.Generic.List`1<System.Int32> selectData3 = data.selectData
		         local9 = _items[]
		        ulong local10 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        System.Collections.Generic.List`1<System.Int32> selectData4 = this.selectData
		        local5 += 1
		         += 4
		    endwhile
            
		    System.Collections.Generic.List`1<System.UInt64> vertexHashList = this.vertexHashList
		    System.Collections.Generic.List`1<System.UInt64> vertexHashList2 = data.vertexHashList
		    System.Int32 _size2 = vertexHashList2._size

		    if ( != _size2)
                goto INSN_1844D01FD
            endif

		    if (local5 < )
		        System.Collections.Generic.List`1<System.UInt64> vertexHashList3 = data.vertexHashList

		        if (local5 != null)
                    goto INSN_1844D01FD
                endif
		        System.Collections.Generic.List`1<System.UInt64> vertexHashList4 = this.vertexHashList
		        local5 += 1

		        if (vertexHashList4 == 0)
		        endwhile
                
		        goto INSN_1844D01D9
                
		    else
		        System.Int64 local18 = 1
		        return local18
		    endif
            
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SelectionData/DeformerSelection
	System.Void .ctor()
		System.Collections.Generic.List`1<System.Int32> list = new System.Collections.Generic.List`1<System.Int32>()

		list..ctor()
		this.selectData = list
		System.Collections.Generic.List`1<System.UInt64> list2 = new System.Collections.Generic.List`1<System.UInt64>()

		list2..ctor()
		this.vertexHashList = list2

		base..ctor()
		return


