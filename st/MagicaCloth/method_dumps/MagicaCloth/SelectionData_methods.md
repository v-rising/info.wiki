Type: SelectionData


	Generated Pseudocode:

	Declaring Type: MagicaCloth.SelectionData
	System.Int32 get_DeformerCount()
		System.Collections.Generic.List`1<MagicaCloth.SelectionData/DeformerSelection> selectionList = this.selectionList
		System.Int32 _size = selectionList._size
		return _size
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SelectionData
	System.Int32 GetDataHash()
		System.Collections.Generic.List`1<MagicaCloth.SelectionData/DeformerSelection> selectionList = this.selectionList

		System.Int32 dataHash = MagicaCloth.DataHashExtensions.GetDataHash<MagicaCloth.SelectionData/DeformerSelection>(selectionList) //(List`1 data)
		return dataHash



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SelectionData
	System.Int32 GetVersion()
		return 2



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SelectionData
	MagicaCloth.Define/Error VerifyData()

		if ( != 0)
		    System.Collections.Generic.List`1<MagicaCloth.SelectionData/DeformerSelection> selectionList = this.selectionList
		    ulong local2 = 0
		    return local2
		endif
        
		return 101
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SelectionData
	System.Boolean Compare(MagicaCloth.SelectionData sel)
		System.Collections.Generic.List`1<MagicaCloth.SelectionData/DeformerSelection> selectionList = this.selectionList
		System.Collections.Generic.List`1<MagicaCloth.SelectionData/DeformerSelection> selectionList2 = sel.selectionList
		System.Int32 _size = selectionList2._size

		if ( == _size)
		    ulong local5 = 0
		    System.Int32 32 = 32

		    while (local5 < )
		        ulong local6 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = selectionList._items
		        System.Collections.Generic.List`1<MagicaCloth.SelectionData/DeformerSelection> selectionList3 = sel.selectionList
		         local9 = _items[]
		        ulong local10 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items2 = selectionList3._items
		         local13 = _items2[]

		        System.Boolean boolean = local9.Compare()

		        if (boolean == False)
                    goto INSN_181A87E65
                endif
		        System.Collections.Generic.List`1<MagicaCloth.SelectionData/DeformerSelection> selectionList4 = this.selectionList
		        local5 += 1
		         += 8
		    endwhile
            
		    System.Int64 local16 = 1
		    return local16
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SelectionData
	System.Collections.Generic.List`1<System.Int32> GetSelectionData(MagicaCloth.MeshData meshData, System.Collections.Generic.List`1<MagicaCloth.MeshData> childMeshDataList)
		System.Collections.Generic.List`1<System.Int32> list = new System.Collections.Generic.List`1<System.Int32>()

		list..ctor()
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(meshData, local5) //(Object x, Object y)

		if (boolean == False)
		    System.Collections.Generic.List`1<MagicaCloth.SelectionData/DeformerSelection> selectionList = this.selectionList
		    System.Int32 _size = selectionList._size

		    if (_size <= 0)
                goto INSN_181A88061
            endif

		    if (_size == 0)
		        ulong local9 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    endif
            
		    T[] _items = selectionList._items
		    T local11 = _items[0]
		      = .
		    System.Collections.Generic.List`1<System.Int32> list2 = new System.Collections.Generic.List`1<System.Int32>()

		    list2..ctor()
		else

		    System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<System.UInt32>> virtualToChildVertexDict = meshData.GetVirtualToChildVertexDict()

		    System.Collections.Generic.List`1<System.Collections.Generic.Dictionary`2<System.UInt64,System.Int32>> selectionVertexHashList = this.GetSelectionVertexHashList()
		    System.Int32 vertexCount = meshData.vertexCount
		    ulong local18 = 0

		    if (vertexCount > 0)

		        System.Int32 selection = this.GetSelection(meshData, local18, virtualToChildVertexDict, childMeshDataList, selectionVertexHashList) //(MeshData meshData, Int32 vindex, Dictionary`2 dict, List`1 childMeshDataList, List`1 hashList)

		        list.Add(selection) //(T item)
		        local18 += 1
		    endif
            
		    return list
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SelectionData
	System.Int32 GetSelection(MagicaCloth.MeshData meshData, System.Int32 vindex, System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<System.UInt32>> dict, System.Collections.Generic.List`1<MagicaCloth.MeshData> childMeshDataList, System.Collections.Generic.List`1<System.Collections.Generic.Dictionary`2<System.UInt64,System.Int32>> hashList)
		ulong local7 = 0
		ulong local9 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(meshData, local9) //(Object x, Object y)

		if (boolean != False)

		    System.Int32 childCount = meshData.ChildCount

		    if (childCount > 0)
		        throw new System.NullReferenceException()

		        if (local13 == 0)
                    goto INSN_181A887C0
                endif

		        System.Collections.Generic.List`1<System.UInt32> item = dict.Item

		        System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		        System.Boolean boolean2 = .MoveNext()

		        if (boolean2 != False)

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]
		            System.Collections.Generic.List`1<MagicaCloth.SelectionData/DeformerSelection> selectionList = this.selectionList

		            if (boolean2 < )
		                  = boolean2.

		                if (boolean2 < )

		                    if (constant36 != 0)

		                        System.Boolean boolean3 = UnityEngine.Object.op_Inequality()

		                        if (boolean3 != False)

		                            System.Int32 vertexHashCount = boolean2.VertexHashCount

		                            if (boolean2 < vertexHashCount)
		                                  = boolean2.

		                                if (boolean2 != False)
		                                    throw new System.NullReferenceException()

		                                    if (local26 != 0)

		                                        System.Int32 item2 = local26.Item
		                                    endif
                                            
		                                    System.Collections.Generic.List`1<MagicaCloth.SelectionData/DeformerSelection> selectionList2 = this.selectionList
		                                      = boolean2.

		                                    System.Int32 int32 = UnityEngine.Mathf.Max(boolean2, local7) //(Int32 a, Int32 b)
		                                endif
                                        
		                                local7 += 1

		                                .Dispose()

		                                if (constant72 != 0)
                                            goto INSN_181A88826
                                        endif

		                                if (local7 == 0)
                                            goto INSN_181A8871A
                                        endif
		                                System.Int32 -1 = 4294967295

		                                if ( == 354)
                                            goto INSN_181A887C0
                                        endif

		                                INSN_181A8871A:
		                            endif
                                    
		                            System.Collections.Generic.List`1<MagicaCloth.SelectionData/DeformerSelection> selectionList3 = this.selectionList
		                            System.Int32 _size = selectionList3._size

		                            if (_size <= 0)
                                        goto INSN_181A887C0
                                    endif

		                            if (_size != 0)
                                        goto INSN_181A8874D
                                    endif
		                            ulong local35 = 0

		                            System.ThrowHelper.ThrowArgumentOutOfRangeException()

		                            INSN_181A8874D:
		                            T[] _items = selectionList3._items
		                            T local37 = _items[0]
		                              = .

		                            if (vindex >= )
                                        goto INSN_181A887C0
                                    endif
		                            System.Collections.Generic.List`1<MagicaCloth.SelectionData/DeformerSelection> selectionList4 = this.selectionList

		                            if ( > 0)
                                        goto INSN_181A8878A
                                    endif
		                            ulong local39 = 0

		                            System.ThrowHelper.ThrowArgumentOutOfRangeException()

		                            INSN_181A8878A:
		                            T[] _items2 = selectionList4._items
		                            T local41 = _items2[0]
		                              = .
		                            ulong local42 = 0

		                            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                              = .
		                            T t = _items2[vindex]

		                            INSN_181A887C0:
		                            return t
		                            throw new System.NullReferenceException()
		                            throw new System.IndexOutOfRangeException()
		                            throw new System.NullReferenceException()
		                            throw new System.NullReferenceException()
		                            throw new System.NullReferenceException()
		                            throw new System.NullReferenceException()
		                            throw new System.NullReferenceException()
		                            throw new System.NullReferenceException()
		                            throw new System.NullReferenceException()
		                            throw new System.NullReferenceException()
		                            throw new System.NullReferenceException()
		                            throw new System.NullReferenceException()
		                            throw new System.NullReferenceException()
		                            throw new System.NullReferenceException()

		                            INSN_181A88826:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SelectionData
	System.Void SetSelectionData(MagicaCloth.MeshData meshData, System.Collections.Generic.List`1<System.Int32> selects, System.Collections.Generic.List`1<MagicaCloth.MeshData> childMeshDataList)
		ulong local5 = 0
		ulong local6 = 0
		System.Collections.Generic.List`1<MagicaCloth.SelectionData/DeformerSelection> selectionList = this.selectionList

		selectionList.Clear()
		ulong local9 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(meshData, local9) //(Object x, Object y)

		if (boolean != False)

		    System.Int32 childCount = meshData.ChildCount

		    if (childCount > 0)
		        System.Int64 local13 = 32

		        System.Int32 childCount2 = meshData.ChildCount

		        if (local6 >= childCount2)
                    goto INSN_181A88BB1
                endif
		        MagicaCloth.SelectionData/DeformerSelection deformerSelection = new MagicaCloth.SelectionData/DeformerSelection()

		        deformerSelection..ctor()
		        System.Collections.Generic.List`1<MagicaCloth.MeshData/ChildData> childDataList = meshData.childDataList
		        ulong local19 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = childDataList._items
		         local21 = _items[local13]
		          = .
		        ulong local22 = 0

		        if (local6 > 0)
		            System.Collections.Generic.List`1<System.Int32> selectData = deformerSelection.selectData
		            ulong local24 = 0

		            selectData.Add(local24) //(T item)
		            System.Collections.Generic.List`1<System.UInt64> vertexHashList = deformerSelection.vertexHashList
		            ulong local26 = 0

		            vertexHashList.Add(local26) //(T item)
		            local22 += 1
		        endwhile
                
		        goto INSN_181A88F2F
                
		        System.Collections.Generic.List`1<MagicaCloth.SelectionData/DeformerSelection> selectionList2 = this.selectionList

		        selectionList2.Add(deformerSelection) //(T item)
		        local6 += 1
		        local13 += 8
		    endif
            
		    MagicaCloth.SelectionData/DeformerSelection deformerSelection2 = new MagicaCloth.SelectionData/DeformerSelection()

		    deformerSelection2..ctor()
		    System.Int32 _size = selects._size
		    ulong local31 = 0

		    if (_size <= 0)
                goto INSN_181A88B8B
            endif
		    System.Collections.Generic.List`1<System.Int32> selectData2 = deformerSelection2.selectData
		    ulong local33 = 0

		    selectData2.Add(local33) //(T item)
		    System.Collections.Generic.List`1<System.UInt64> vertexHashList2 = deformerSelection2.vertexHashList
		    ulong local35 = 0

		    vertexHashList2.Add(local35) //(T item)
		    local31 += 1
		endwhile
        
		goto INSN_181A88F59
        
		System.Collections.Generic.List`1<MagicaCloth.SelectionData/DeformerSelection> selectionList3 = this.selectionList

		selectionList3.Add(deformerSelection2) //(T item)

		INSN_181A88BB1:
		ulong local37 = 0
		ulong local38 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality()

		if (boolean2 == False)
            goto INSN_181A88E94
        endif

		System.Int32 childCount3 = .ChildCount

		if (childCount3 <= 0)
            goto INSN_181A88E94
        endif

		System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<System.UInt32>> virtualToChildVertexDict = .GetVirtualToChildVertexDict()
		throw new System.NullReferenceException()

		if (local47 == 0)
            goto INSN_181A88EDE
        endif

		System.Collections.Generic.List`1<System.UInt32> item = virtualToChildVertexDict.Item

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
            goto INSN_181A88DFE
        endif

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		System.Collections.Generic.List`1<MagicaCloth.SelectionData/DeformerSelection> selectionList4 = this.selectionList
		  = boolean3.

		selectionList4.set_Item()

		if (boolean3 >= )
            goto INSN_181A88CB0
        endif

		System.Boolean boolean4 = UnityEngine.Object.op_Inequality()

		if (boolean4 == False)
            goto INSN_181A88CB0
        endif

		System.Int32 vertexHashCount = boolean3.VertexHashCount

		if (boolean3 >= vertexHashCount)
            goto INSN_181A88CB0
        endif
		System.Collections.Generic.List`1<MagicaCloth.SelectionData/DeformerSelection> selectionList5 = this.selectionList
		  = vertexHashCount.
		  = boolean3.

		selectionList5.set_Item()

		INSN_181A88DFE:
		local6 += 1

		.Dispose()

		if (local6 != 0)
            goto INSN_181A88F9D
        endif

		if (local6 == 0)
            goto INSN_181A88E8F
        endif
		System.Int32 -1 = 4294967295

		if ( != 454)
            goto INSN_181A88E8F
        endif
		local37 += 1

		INSN_181A88E8F:

		INSN_181A88E94:

		if ( > 0)
            goto INSN_181A88EAE
        endif
		ulong local63 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_181A88EAE:
		  = boolean3.
		  = local63.

		local63.set_Item()

		INSN_181A88EDE:
		local37 += 1
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SelectionData
	System.Collections.Generic.List`1<System.Collections.Generic.Dictionary`2<System.UInt64,System.Int32>> GetSelectionVertexHashList()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Collections.Generic.List`1<System.Collections.Generic.Dictionary`2<System.UInt64,System.Int32>> list = new System.Collections.Generic.List`1<System.Collections.Generic.Dictionary`2<System.UInt64,System.Int32>>()

		list..ctor()
		System.Collections.Generic.List`1<MagicaCloth.SelectionData/DeformerSelection> selectionList = this.selectionList

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    System.Collections.Generic.Dictionary`2<System.UInt64,System.Int32> dictionary = new System.Collections.Generic.Dictionary`2<System.UInt64,System.Int32>()

		    dictionary..ctor()
		      = local1.

		    if (local2 < )
		        throw new System.NullReferenceException()
		        local2 += 1
		    endwhile
            
		    goto INSN_181A882DA
            

		    list.Add(dictionary) //(T item)
		endif
        

		.Dispose()

		if (local10 != 0)
            goto INSN_181A882E0
        endif
		return list
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181A882DA:
		throw new System.NullReferenceException()

		INSN_181A882E0:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SelectionData
	System.Void .ctor()
		System.Collections.Generic.List`1<MagicaCloth.SelectionData/DeformerSelection> list = new System.Collections.Generic.List`1<MagicaCloth.SelectionData/DeformerSelection>()

		list..ctor()
		this.selectionList = list

		base..ctor()
		return


