Type: MeshData


	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshData
	System.Int32 get_VertexCount()
		System.Int32 vertexCount = this.vertexCount
		return vertexCount



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshData
	System.Int32 get_VertexHashCount()
		System.UInt64[] vertexHashList = this.vertexHashList

		if (vertexHashList == 0)
		    return vertexHashList
		endif
        
		System.Int32 length = vertexHashList.Length
		return length



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshData
	System.Int32 get_WeightCount()
		MagicaCloth.MeshData/VertexWeight[] vertexWeightList = this.vertexWeightList

		if (vertexWeightList == 0)
		    return vertexWeightList
		endif
        
		System.Int32 length = vertexWeightList.Length
		return length



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshData
	System.Int32 get_LineCount()
		System.Int32 lineCount = this.lineCount
		return lineCount



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshData
	System.Int32 get_TriangleCount()
		System.Int32 triangleCount = this.triangleCount
		return triangleCount



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshData
	System.Int32 get_BoneCount()
		System.Int32 boneCount = this.boneCount
		return boneCount



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshData
	System.Int32 get_ChildCount()
		System.Collections.Generic.List`1<MagicaCloth.MeshData/ChildData> childDataList = this.childDataList
		System.Int32 _size = childDataList._size
		return _size
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshData
	System.Int32 GetDataHash()

		if (constant1 == 0)
		endif
        
		System.Boolean isSkinning = this.isSkinning

		System.Int32 dataHash = MagicaCloth.DataHashExtensions.GetDataHash(isSkinning) //(Object data)
		System.Int32 vertexCount = this.vertexCount

		System.Int32 dataHash2 = MagicaCloth.DataHashExtensions.GetDataHash(dataHash) //(Object data)
		System.Int32 lineCount = this.lineCount
		dataHash += dataHash2

		System.Int32 dataHash3 = MagicaCloth.DataHashExtensions.GetDataHash(dataHash2) //(Object data)
		System.Int32 triangleCount = this.triangleCount
		dataHash += dataHash3

		System.Int32 dataHash4 = MagicaCloth.DataHashExtensions.GetDataHash(dataHash3) //(Object data)
		System.Int32 boneCount = this.boneCount
		dataHash += dataHash4

		System.Int32 dataHash5 = MagicaCloth.DataHashExtensions.GetDataHash(dataHash4) //(Object data)
		dataHash += dataHash5
		System.Collections.Generic.List`1<MagicaCloth.MeshData/ChildData> childDataList = this.childDataList
		System.Int32 _size = childDataList._size

		System.Int32 dataHash6 = MagicaCloth.DataHashExtensions.GetDataHash(_size) //(Object data)
		System.UInt32[] vertexInfoList = this.vertexInfoList

		System.Int32 dataCountHash = MagicaCloth.DataHashExtensions.GetDataCountHash<System.UInt32>()
		 += dataCountHash
		MagicaCloth.MeshData/VertexWeight[] vertexWeightList = this.vertexWeightList

		System.Int32 dataCountHash2 = MagicaCloth.DataHashExtensions.GetDataCountHash<MagicaCloth.MeshData/VertexWeight>()
		 += dataCountHash2
		UnityEngine.Vector2[] uvList = this.uvList

		System.Int32 dataCountHash3 = MagicaCloth.DataHashExtensions.GetDataCountHash<UnityEngine.Vector2>()
		 += dataCountHash3
		System.Int32[] lineList = this.lineList

		System.Int32 dataCountHash4 = MagicaCloth.DataHashExtensions.GetDataCountHash<System.Int32>()
		 += dataCountHash4
		System.Int32[] triangleList = this.triangleList

		System.Int32 dataCountHash5 = MagicaCloth.DataHashExtensions.GetDataCountHash<System.Int32>()
		 += dataCountHash5
		System.Collections.Generic.List`1<MagicaCloth.MeshData/ChildData> childDataList2 = this.childDataList

		System.Int32 dataHash7 = MagicaCloth.DataHashExtensions.GetDataHash<MagicaCloth.MeshData/ChildData>(childDataList2) //(List`1 data)
		System.UInt64[] vertexHashList = this.vertexHashList
		 += dataHash7

		if (vertexHashList == 0)
            goto INSN_182203E42
        endif

		if (vertexHashList.Length == 0)
            goto INSN_182203E42
        endif

		System.Int32 dataCountHash6 = MagicaCloth.DataHashExtensions.GetDataCountHash<System.UInt64>()
		 += dataCountHash6

		INSN_182203E42:
		return dataCountHash6
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshData
	System.Int32 GetVersion()
		return 2



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshData
	MagicaCloth.Define/Error VerifyData()

		if ( != 0)
		    ulong local1 = 0
		    return local1
		endif
        
		return 101



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshData
	System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<System.UInt32>> GetVirtualToChildVertexDict()
		System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<System.UInt32>> dictionary = new System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<System.UInt32>>()

		dictionary..ctor()
		ulong local2 = 0

		if (this.vertexCount > local2)
		    System.Collections.Generic.List`1<System.UInt32> list = new System.Collections.Generic.List`1<System.UInt32>()

		    list..ctor()
		    throw new System.NullReferenceException()
		    local2 += 1
		endif
        
		System.Collections.Generic.List`1<MagicaCloth.MeshData/ChildData> childDataList = this.childDataList
		ulong local6 = 0
		ulong local7 = 0
		System.Int32 32 = 32

		while (local7 < )
		    ulong local8 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = childDataList._items
		    ulong local10 = 0
		     local11 = _items[]

		    if (local10 < "{il2cpp array field local11->}")
		          = .
		          = local8.

		        if (local10 < _items)

		            System.Collections.Generic.List`1<System.UInt32> item = dictionary.Item

		            System.UInt32 uInt32 = MagicaReductionMesh.Utility.Pack16(local6, local10) //(Int32 hi, Int32 low)

		            item.Add(uInt32) //(T item)
		        endif
                
		        local10 += 1
		    endwhile
            
		    goto INSN_182206856
            
		    System.Collections.Generic.List`1<MagicaCloth.MeshData/ChildData> childDataList2 = this.childDataList
		    local6 += 1
		     += 8
		    local7 = local6
		endwhile
        
		return dictionary

		INSN_182206856:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshData
	System.Collections.Generic.List`1<System.Int32> ExtendSelection(System.Collections.Generic.List`1<System.Int32> originalSelection, System.Boolean extendNext, System.Boolean extendWeight)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0
		System.Collections.Generic.List`1<System.Int32> list = new System.Collections.Generic.List`1<System.Int32>()

		list..ctor(originalSelection) //(IEnumerable`1 collection)

		if (extendNext != False)
		    System.Int32 vertexCount = this.vertexCount
		    System.Int32[] lineList = this.lineList
		    System.Collections.Generic.List`1<System.Int32> list2 = new System.Collections.Generic.List`1<System.Int32>()

		    list2..ctor(lineList) //(IEnumerable`1 collection)
		    System.Int32[] triangleList = this.triangleList
		    System.Collections.Generic.List`1<System.Int32> list3 = new System.Collections.Generic.List`1<System.Int32>()

		    list3..ctor(triangleList) //(IEnumerable`1 collection)

		    System.Collections.Generic.List`1<System.Collections.Generic.HashSet`1<System.Int32>> triangleToVertexLinkList = MagicaCloth.MeshUtility.GetTriangleToVertexLinkList(vertexCount, list2, list3) //(Int32 vcnt, List`1 lineList, List`1 triangleList)
		    System.Collections.Generic.List`1<System.Int32> list4 = new System.Collections.Generic.List`1<System.Int32>()

		    list4..ctor()
		    ulong local16 = 0

		    if (local16 < this.vertexCount)
		        ulong local17 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        if ("{il2cpp array field local18->}" == 0)

		            System.Collections.Generic.HashSet`1/Enumerator<T> enumerator = .GetEnumerator()

		            System.Boolean boolean = .MoveNext()

		            if (boolean != False)

		                if (boolean != True)

		                    if (boolean == True)
		                    endif
                            

		                    list.set_Item(local16, 3) //(Int32 index, T value)
		                endif
                        
		                local6 += 1

		                .Dispose()

		                if (local5 != 0)
                            goto INSN_182203B98
                        endif

		                if (local6 == 0)
                            goto INSN_1822037F4
                        endif
		                System.Int32 -1 = 4294967295
		            endif
                    
		            local16 += 1
		        endif
                

		        if ( == 0)
                    goto INSN_182203B7A
                endif
		        System.Collections.Generic.HashSet`1<System.Int32> hashSet = new System.Collections.Generic.HashSet`1<System.Int32>()

		        hashSet..ctor()
		        System.Collections.Generic.List`1<MagicaCloth.MeshData/ChildData> childDataList = this.childDataList

		        System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()
		        ulong local29 = 0

		        System.Boolean boolean2 = .MoveNext()

		        if (boolean2 == False)
                    goto INSN_182203A78
                endif
		        ulong local31 = 0

		        if (local31 >= )
                    goto INSN_182203864
                endif
		          = local4.

		        System.Int32 int32 = MagicaCloth.DataUtility.Unpack4_28Hi(extendNext) //(UInt32 pack)

		        System.Int32 int322 = MagicaCloth.DataUtility.Unpack4_28Low(extendNext) //(UInt32 pack)
		        ulong local36 = 0
		        ulong local37 = 0

		        while (local37 < int32)
		            System.Int32 0 = 0
		              = local4.
		            System.Int64 local38 = 0 * 44

		            if (local40 > local29)

		                if (0 != 1)

		                    if (0 != 2)
                                goto INSN_1822039A9
                            endif
		                endif
                        
		            endif
                    
		            local37 += 1
		        endwhile
                

		        if (local36 == 0)
                    goto INSN_182203A6A
                endif
		        ulong local41 = 0

		        while (local41 < int32)
		            System.Int32 0 = 0
		              = local4.
		            System.Int64 local42 = 0 * 44

		            if (local43 > local29)

		                if (0 == 0)

		                    System.Boolean boolean3 = hashSet.Add()
		                endif
                        
		                local41 += 1
		            endwhile
                    
		            local31 += 1

		            INSN_182203A78:
		            local6 += 1

		            .Dispose()

		            if (local5 != 0)
                        goto INSN_182203C07
                    endif

		            if (local6 == 0)
                        goto INSN_182203ADB
                    endif
		            System.Int32 -1 = 4294967295

		            INSN_182203ADB:

		            System.Collections.Generic.HashSet`1/Enumerator<T> enumerator3 = .GetEnumerator()

		            System.Boolean boolean4 = .MoveNext()

		            if (boolean4 == False)
                        goto INSN_182203B49
                    endif

		            list.set_Item(local4, 3) //(Int32 index, T value)

		            INSN_182203B49:

		            .Dispose()

		            if (local5 != 0)
                        goto INSN_182203C18
                    endif

		            INSN_182203B7A:
		            return list

		            INSN_182203B98:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshData
	System.Void .ctor()
		System.Collections.Generic.List`1<MagicaCloth.MeshData/ChildData> list = new System.Collections.Generic.List`1<MagicaCloth.MeshData/ChildData>()

		list..ctor()
		this.childDataList = list

		base..ctor()
		return


