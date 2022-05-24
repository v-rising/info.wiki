Type: ClothData


	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Int32 GetDataHash()
		System.Collections.Generic.List`1<System.Int32> useVertexList = this.useVertexList
		System.Int32 _size = useVertexList._size

		System.Int32 dataHash = MagicaCloth.DataHashExtensions.GetDataHash(_size) //(Object data)
		System.Collections.Generic.List`1<System.Int32> selectionData = this.selectionData

		System.Int32 dataHash2 = MagicaCloth.DataHashExtensions.GetDataHash(local7) //(Object data)

		System.Int32 dataHash3 = MagicaCloth.DataHashExtensions.GetDataHash(local11) //(Object data)
		System.Collections.Generic.List`1<System.UInt32> vertexFlagLevelList = this.vertexFlagLevelList

		System.Int32 dataHash4 = MagicaCloth.DataHashExtensions.GetDataHash(local16) //(Object data)
		System.Collections.Generic.List`1<System.Single> vertexDepthList = this.vertexDepthList

		System.Int32 dataHash5 = MagicaCloth.DataHashExtensions.GetDataHash(local21) //(Object data)
		System.Collections.Generic.List`1<System.Int32> rootList = this.rootList

		System.Int32 dataHash6 = MagicaCloth.DataHashExtensions.GetDataHash(local26) //(Object data)
		System.Collections.Generic.List`1<System.Int32> parentList = this.parentList

		System.Int32 dataHash7 = MagicaCloth.DataHashExtensions.GetDataHash(local31) //(Object data)
		MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData[] structDistanceDataList = this.structDistanceDataList

		if (structDistanceDataList != 0)
		    System.Int32 length = structDistanceDataList.Length
		else
		endif
        

		System.Int32 dataHash8 = MagicaCloth.DataHashExtensions.GetDataHash(local37) //(Object data)
		MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData[] bendDistanceDataList = this.bendDistanceDataList

		if (bendDistanceDataList == 0)
            goto INSN_183C6B649
        endif
		System.Int32 length2 = bendDistanceDataList.Length

		INSN_183C6B649:

		System.Int32 dataHash9 = MagicaCloth.DataHashExtensions.GetDataHash(local42) //(Object data)
		MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData[] nearDistanceDataList = this.nearDistanceDataList

		if (nearDistanceDataList == 0)
            goto INSN_183C6B679
        endif
		System.Int32 length3 = nearDistanceDataList.Length

		INSN_183C6B679:

		System.Int32 dataHash10 = MagicaCloth.DataHashExtensions.GetDataHash(local47) //(Object data)
		MagicaCloth.ClampDistanceConstraint/ClampDistanceData[] rootDistanceDataList = this.rootDistanceDataList

		if (rootDistanceDataList == 0)
            goto INSN_183C6B6AC
        endif
		System.Int32 length4 = rootDistanceDataList.Length

		INSN_183C6B6AC:

		System.Int32 dataHash11 = MagicaCloth.DataHashExtensions.GetDataHash(local52) //(Object data)
		MagicaCloth.ClampDistance2Constraint/ClampDistance2Data[] clampDistance2DataList = this.clampDistance2DataList

		if (clampDistance2DataList == 0)
            goto INSN_183C6B6DF
        endif
		System.Int32 length5 = clampDistance2DataList.Length

		INSN_183C6B6DF:

		System.Int32 dataHash12 = MagicaCloth.DataHashExtensions.GetDataHash(local57) //(Object data)
		MagicaCloth.RestoreRotationConstraint/RotationData[] restoreRotationDataList = this.restoreRotationDataList

		if (restoreRotationDataList == 0)
            goto INSN_183C6B712
        endif
		System.Int32 length6 = restoreRotationDataList.Length

		INSN_183C6B712:

		System.Int32 dataHash13 = MagicaCloth.DataHashExtensions.GetDataHash(local62) //(Object data)
		MagicaCloth.ClampRotationConstraint/ClampRotationData[] clampRotationDataList = this.clampRotationDataList

		if (clampRotationDataList == 0)
            goto INSN_183C6B745
        endif
		System.Int32 length7 = clampRotationDataList.Length

		INSN_183C6B745:

		System.Int32 dataHash14 = MagicaCloth.DataHashExtensions.GetDataHash(local67) //(Object data)
		MagicaCloth.AdjustRotationWorker/AdjustRotationData[] adjustRotationDataList = this.adjustRotationDataList

		if (adjustRotationDataList == 0)
            goto INSN_183C6B778
        endif
		System.Int32 length8 = adjustRotationDataList.Length

		INSN_183C6B778:

		System.Int32 dataHash15 = MagicaCloth.DataHashExtensions.GetDataHash(local72) //(Object data)
		MagicaCloth.TriangleBendConstraint/TriangleBendData[] triangleBendDataList = this.triangleBendDataList

		if (triangleBendDataList == 0)
            goto INSN_183C6B7AB
        endif
		System.Int32 length9 = triangleBendDataList.Length

		INSN_183C6B7AB:

		System.Int32 dataHash16 = MagicaCloth.DataHashExtensions.GetDataHash(local77) //(Object data)
		MagicaCloth.VolumeConstraint/VolumeData[] volumeDataList = this.volumeDataList

		if (volumeDataList == 0)
            goto INSN_183C6B7DE
        endif
		System.Int32 length10 = volumeDataList.Length

		INSN_183C6B7DE:

		System.Int32 dataHash17 = MagicaCloth.DataHashExtensions.GetDataHash(local82) //(Object data)
		MagicaCloth.LineWorker/LineRotationData[] lineRotationDataList = this.lineRotationDataList

		if (lineRotationDataList == 0)
            goto INSN_183C6B80E
        endif
		System.Int32 length11 = lineRotationDataList.Length

		INSN_183C6B80E:

		System.Int32 dataHash18 = MagicaCloth.DataHashExtensions.GetDataHash(local87) //(Object data)
		length11 = dataHash18

		System.Int32 dataHash19 = MagicaCloth.DataHashExtensions.GetDataHash(dataHash18) //(Object data)
		dataHash19 += length11
		dataHash19 += dataHash17
		dataHash19 += dataHash16
		dataHash19 += dataHash15
		dataHash19 += dataHash14
		dataHash19 += dataHash13
		return dataHash19
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Int32 get_VertexUseCount()
		System.Collections.Generic.List`1<System.Int32> useVertexList = this.useVertexList
		System.Int32 _size = useVertexList._size
		return _size
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Int32 get_StructDistanceConstraintCount()
		MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData[] structDistanceDataList = this.structDistanceDataList

		if (structDistanceDataList != 0)
		    System.Int32 length = structDistanceDataList.Length
		    return length
		endif
        
		return structDistanceDataList



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Int32 get_BendDistanceConstraintCount()
		MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData[] bendDistanceDataList = this.bendDistanceDataList

		if (bendDistanceDataList != 0)
		    System.Int32 length = bendDistanceDataList.Length
		    return length
		endif
        
		return bendDistanceDataList



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Int32 get_NearDistanceConstraintCount()
		MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData[] nearDistanceDataList = this.nearDistanceDataList

		if (nearDistanceDataList != 0)
		    System.Int32 length = nearDistanceDataList.Length
		    return length
		endif
        
		return nearDistanceDataList



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Int32 get_ClampDistanceConstraintCount()
		MagicaCloth.ClampDistanceConstraint/ClampDistanceData[] rootDistanceDataList = this.rootDistanceDataList

		if (rootDistanceDataList != 0)
		    System.Int32 length = rootDistanceDataList.Length
		    return length
		endif
        
		return rootDistanceDataList



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Int32 get_ClampDistance2ConstraintCount()
		MagicaCloth.ClampDistance2Constraint/ClampDistance2Data[] clampDistance2DataList = this.clampDistance2DataList

		if (clampDistance2DataList != 0)
		    System.Int32 length = clampDistance2DataList.Length
		    return length
		endif
        
		return clampDistance2DataList



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Int32 get_RestoreRotationConstraintCount()
		MagicaCloth.RestoreRotationConstraint/RotationData[] restoreRotationDataList = this.restoreRotationDataList

		if (restoreRotationDataList != 0)
		    System.Int32 length = restoreRotationDataList.Length
		    return length
		endif
        
		return restoreRotationDataList



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Int32 get_ClampRotationConstraintDataCount()
		MagicaCloth.ClampRotationConstraint/ClampRotationData[] clampRotationDataList = this.clampRotationDataList

		if (clampRotationDataList != 0)
		    System.Int32 length = clampRotationDataList.Length
		    return length
		endif
        
		return clampRotationDataList



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Int32 get_ClampRotationConstraintRootCount()
		MagicaCloth.ClampRotationConstraint/ClampRotationRootInfo[] clampRotationRootInfoList = this.clampRotationRootInfoList

		if (clampRotationRootInfoList != 0)
		    System.Int32 length = clampRotationRootInfoList.Length
		    return length
		endif
        
		return clampRotationRootInfoList



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Int32 get_AdjustRotationConstraintCount()
		MagicaCloth.AdjustRotationWorker/AdjustRotationData[] adjustRotationDataList = this.adjustRotationDataList

		if (adjustRotationDataList != 0)
		    System.Int32 length = adjustRotationDataList.Length
		    return length
		endif
        
		return adjustRotationDataList



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Int32 get_TriangleBendConstraintCount()
		MagicaCloth.TriangleBendConstraint/TriangleBendData[] triangleBendDataList = this.triangleBendDataList

		if (triangleBendDataList != 0)
		    System.Int32 length = triangleBendDataList.Length
		    return length
		endif
        
		return triangleBendDataList



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Int32 get_EdgeCollisionConstraintCount()
		MagicaCloth.EdgeCollisionConstraint/EdgeCollisionData[] edgeCollisionDataList = this.edgeCollisionDataList

		if (edgeCollisionDataList != 0)
		    System.Int32 length = edgeCollisionDataList.Length
		    return length
		endif
        
		return edgeCollisionDataList



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Int32 get_VolumeConstraintCount()
		MagicaCloth.VolumeConstraint/VolumeData[] volumeDataList = this.volumeDataList

		if (volumeDataList != 0)
		    System.Int32 length = volumeDataList.Length
		    return length
		endif
        
		return volumeDataList



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Int32 get_LineRotationWorkerCount()
		MagicaCloth.LineWorker/LineRotationData[] lineRotationDataList = this.lineRotationDataList

		if (lineRotationDataList != 0)
		    System.Int32 length = lineRotationDataList.Length
		    return length
		endif
        
		return lineRotationDataList



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Int32 get_TriangleRotationWorkerCount()
		MagicaCloth.TriangleWorker/TriangleRotationData[] triangleRotationDataList = this.triangleRotationDataList

		if (triangleRotationDataList != 0)
		    System.Int32 length = triangleRotationDataList.Length
		    return length
		endif
        
		return triangleRotationDataList



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Int32 get_PenetrationCount()
		MagicaCloth.PenetrationConstraint/PenetrationData[] penetrationDataList = this.penetrationDataList

		if (penetrationDataList != 0)
		    System.Int32 length = penetrationDataList.Length
		    return length
		endif
        
		return penetrationDataList



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Boolean IsInvalidVertex(System.Int32 vindex)
		System.Collections.Generic.List`1<System.Int32> selectionData = this.selectionData
		ulong local3 = 0

		if (selectionData != 0)
		    System.Boolean local4 = vindex < 
		endif
        

		UnityEngine.Debug.Assert(local3) //(Boolean condition)
		System.Collections.Generic.List`1<System.Int32> selectionData2 = this.selectionData
		ulong local7 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		System.Boolean local9 = "{il2cpp array field local8->}" == 0
		return local9
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Boolean IsFixedVertex(System.Int32 vindex)
		System.Collections.Generic.List`1<System.Int32> selectionData = this.selectionData
		ulong local3 = 0

		if (selectionData != 0)
		    System.Boolean local4 = vindex < 
		endif
        

		UnityEngine.Debug.Assert(local3) //(Boolean condition)
		System.Collections.Generic.List`1<System.Int32> selectionData2 = this.selectionData
		ulong local7 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		System.Boolean local9 = "{il2cpp array field local8->}" == 2
		return local9
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Boolean IsMoveVertex(System.Int32 vindex)
		System.Collections.Generic.List`1<System.Int32> selectionData = this.selectionData
		ulong local3 = 0

		if (selectionData != 0)
		    System.Boolean local4 = vindex < 
		endif
        

		UnityEngine.Debug.Assert(local3) //(Boolean condition)
		System.Collections.Generic.List`1<System.Int32> selectionData2 = this.selectionData
		ulong local7 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		System.Boolean local9 = "{il2cpp array field local8->}" == 1
		return local9
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Boolean IsExtendVertex(System.Int32 vindex)
		System.Collections.Generic.List`1<System.Int32> selectionData = this.selectionData
		ulong local3 = 0

		if (selectionData != 0)
		    System.Boolean local4 = vindex < 
		endif
        

		UnityEngine.Debug.Assert(local3) //(Boolean condition)
		System.Collections.Generic.List`1<System.Int32> selectionData2 = this.selectionData
		ulong local7 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		System.Boolean local9 = "{il2cpp array field local8->}" == 3
		return local9
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Boolean IsLastLevel(System.Int32 vindex)
		System.Collections.Generic.List`1<System.UInt32> vertexFlagLevelList = this.vertexFlagLevelList
		ulong local3 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = vertexFlagLevelList._items
		return _items
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Boolean IsFlag(System.Int32 vindex, System.UInt32 flag)
		System.Collections.Generic.List`1<System.UInt32> vertexFlagLevelList = this.vertexFlagLevelList
		ulong local4 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = vertexFlagLevelList._items
		return _items
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Void SetFlag(System.Int32 vindex, System.UInt32 flag)
		System.Collections.Generic.List`1<System.UInt32> vertexFlagLevelList = this.vertexFlagLevelList
		ulong local4 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = vertexFlagLevelList._items
		T t = _items[vindex]

		vertexFlagLevelList.set_Item()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Int32 GetLevel(System.Int32 vindex)
		System.Collections.Generic.List`1<System.UInt32> vertexFlagLevelList = this.vertexFlagLevelList
		ulong local3 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = vertexFlagLevelList._items
		T t = _items[vindex]
		return t
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Int32 GetVersion()
		return 5



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	MagicaCloth.Define/Error VerifyData()

		if ( != 0)
		    System.Collections.Generic.List`1<System.Int32> useVertexList = this.useVertexList
		    System.Int32 _size = useVertexList._size

		    if (_size != 0)
		        System.Collections.Generic.List`1<System.Int32> selectionData = this.selectionData
		        System.Int32 _size2 = selectionData._size

		        if (_size2 != 0)

		            if (_size2 == _size)
		                System.Collections.Generic.List`1<System.UInt32> vertexFlagLevelList = this.vertexFlagLevelList
		                System.Int32 _size3 = vertexFlagLevelList._size

		                if (_size3 != 0)

		                    if (_size3 == _size)
		                        System.Collections.Generic.List`1<System.Single> vertexDepthList = this.vertexDepthList
		                        System.Int32 _size4 = vertexDepthList._size

		                        if (_size4 != 0)

		                            if (_size4 == _size)
		                                System.Collections.Generic.List`1<System.Int32> rootList = this.rootList
		                                System.Int32 _size5 = rootList._size

		                                if (_size5 != 0)

		                                    if (_size5 == _size)
		                                        ulong local11 = 0
		                                        return local11
		                                    endif
                                            
		                                    return 900
		                                endif
                                        
		                                return 802
		                            endif
                                    
		                            return 1000
		                        endif
                                
		                        return 801
		                    endif
                            
		                    return 101
		                    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Void CreateData(MagicaCloth.PhysicsTeam team, MagicaCloth.ClothParams clothParams, MagicaCloth.PhysicsTeamData teamData, MagicaCloth.MeshData meshData, MagicaCloth.IEditorMesh editMesh, System.Collections.Generic.List`1<System.Int32> selData, System.Action`7<System.Collections.Generic.List`1<System.Int32>,System.Collections.Generic.List`1<System.Int32>,System.Collections.Generic.List`1<UnityEngine.Vector3>,System.Collections.Generic.List`1<UnityEngine.Vector3>,System.Collections.Generic.List`1<UnityEngine.Vector3>,System.Collections.Generic.List`1<System.Int32>,System.Collections.Generic.List`1<System.Int32>> extensionAction)
		ulong local8 = 0
		System.Boolean local9 = teamData != 0

		UnityEngine.Debug.Assert(local9) //(Boolean condition)
		System.Boolean local11 = constant16 != 0

		UnityEngine.Debug.Assert(local11) //(Boolean condition)

		if (local8 < clothParams)
		    local8 += local8

		    if (constant20 == IEditorMesh)
                goto INSN_183C6AC31
            endif
		    local8 += 1
		endif
        
		System.Collections.Generic.List`1<System.Int32> useVertexList = this.useVertexList

		useVertexList.Clear()
		System.Boolean local20 = IEditorMesh == "{il2cpp field on {'constant28' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0x18}"

		UnityEngine.Debug.Assert(local20) //(Boolean condition)
		ulong local22 = 0

		if (IEditorMesh <= 0)
            goto INSN_183C6AB3B
        endif
		ulong local23 = 0
		System.Int32 32 = 32
		ulong local24 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		System.Collections.Generic.List`1<System.Int32> useVertexList2 = this.useVertexList

		useVertexList2.Add(local22) //(T item)
		System.Collections.Generic.List`1<System.Int32> selectionData = this.selectionData

		selectionData.Add()
		local22 += 1
		local23 += 1
		 += 4
		endwhile
    
		goto INSN_183C6AB10
    

		INSN_183C6AB3B:

		if (constant43 == 0)
        goto INSN_183C6AB96
    endif

		.Invoke()
		  = local8.

		INSN_183C6AB96:
		ulong local30 = 0

		this.CreateVertexData()

		this.CreateConstraintData()

		this.CreateVerifyData()
		return

		INSN_183C6AC31:
		 += MagicaCloth.ShareDataObject.CreateVerifyData
		 += 312
		 += 
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Void CreateVertexData(System.Int32 vertexCount, System.Collections.Generic.List`1<System.Int32> lineList, System.Collections.Generic.List`1<System.Int32> triangleList)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0
		System.Collections.Generic.List`1<System.Single> vertexDepthList = this.vertexDepthList

		vertexDepthList.Clear()
		System.Collections.Generic.List`1<System.UInt32> vertexFlagLevelList = this.vertexFlagLevelList

		vertexFlagLevelList.Clear()
		this.maxLevel = local5

		if (vertexCount != 0)
		    System.Single[] local8 = new System.Single[vertexCount]
		    System.UInt32[] local9 = new System.UInt32[vertexCount]

		    System.Collections.Generic.List`1<System.Collections.Generic.HashSet`1<System.Int32>> triangleToVertexLinkList = MagicaCloth.MeshUtility.GetTriangleToVertexLinkList(vertexCount, lineList, triangleList) //(Int32 vcnt, List`1 lineList, List`1 triangleList)
		    System.Collections.Generic.HashSet`1<System.Int32> hashSet = new System.Collections.Generic.HashSet`1<System.Int32>()

		    hashSet..ctor()
		    ulong local14 = 0

		    if (constant33 > 0)
		        System.Collections.Generic.List`1<System.Int32> useVertexList = this.useVertexList

		        System.Int32 int32 = useVertexList.IndexOf(local14) //(T item)

		        System.Boolean isInvalidVertex = .IsInvalidVertex(int32) //(Int32 vindex)

		        if (isInvalidVertex == False)

		            System.Boolean isExtendVertex = .IsExtendVertex(int32) //(Int32 vindex)

		            if (isExtendVertex == False)

		                System.Boolean isFixedVertex = .IsFixedVertex(int32) //(Int32 vindex)

		                if (isFixedVertex == False)
                            goto INSN_183C6AF71
                        endif

		                System.Boolean boolean = hashSet.Add(local14) //(T item)
		                local9[0] = 1
		            else

		                System.Boolean boolean2 = hashSet.Add(local14) //(T item)
		            endif
                    
		            local14 += 1
		        endif
                

		        if (local14 >= constant33)
                    goto INSN_183C6B128
                endif

		        System.Boolean boolean3 = hashSet.Contains(local14) //(T item)

		        if (boolean3 != False)
                    goto INSN_183C6B11A
                endif

		        System.Collections.Generic.HashSet`1/Enumerator<T> enumerator = .GetEnumerator()

		        System.Boolean boolean4 = .MoveNext()

		        if (boolean4 == False)
                    goto INSN_183C6B0A2
                endif
		        System.Int32 length = local9.Length

		        if ("{il2cpp array field local9->}" != 1)
                    goto INSN_183C6B021
                endif
		        local9[0] = local4

		        System.Boolean boolean5 = hashSet.Add(local14) //(T item)
		        local14 += 1
		        local5 += 1

		        INSN_183C6B0A2:
		        local5 += 1
		        ulong local35 = 0

		        .Dispose()

		        if (constant68 != 0)
                    goto INSN_183C6B373
                endif

		        if (local5 == 0)
                    goto INSN_183C6B11A
                endif
		        System.Int32 -1 = 4294967295

		        INSN_183C6B11A:
		        local14 += 1

		        INSN_183C6B128:
		        System.UInt32 local37 = local26 + 1

		        if (local26 <= 1)
                    goto INSN_183C6B1E6
                endif

		        if (constant75 <= 0)
                    goto INSN_183C6B1E6
                endif
		        System.UInt32 uInt32 = local9[]

		        if (uInt32 != 0)
		            System.UInt32 local39 = uInt32 - 1
		            ulong local40 = 0
		            System.UInt32 local41 = local26 - 1

		            System.Single single = UnityEngine.Mathf.Clamp01(local40) //(Single value)
		            local8[0] = single
		        else
		        endif
                
		        local35 += 1
		    endwhile
            
		    goto INSN_183C6B3C6
            

		    System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		    System.Boolean boolean6 = .MoveNext()

		    if (boolean6 == False)
                goto INSN_183C6B2B9
            endif
		    System.Single single2 = local8[local4]

		    .Add()
		    System.UInt32 uInt322 = local9[local4]

		    .Add(uInt322) //(T item)

		    INSN_183C6B2B9:

		    .Dispose()

		    if (constant98 != 0)
                goto INSN_183C6B3F0
            endif
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Void CreateConstraintData(MagicaCloth.PhysicsTeam team, MagicaCloth.ClothParams clothParams, MagicaCloth.PhysicsTeamData teamData, System.Int32 vertexCount, System.Collections.Generic.List`1<UnityEngine.Vector3> wposList, System.Collections.Generic.List`1<UnityEngine.Vector3> wnorList, System.Collections.Generic.List`1<UnityEngine.Vector3> wtanList, System.Collections.Generic.List`1<System.Int32> lineList, System.Collections.Generic.List`1<System.Int32> triangleList)
		. = 18446744073709551614
		ulong local10 = 0
		ulong local11 = 0
		System.Collections.Generic.List`1<System.Int32> parentList = this.parentList

		parentList.Clear()
		System.Collections.Generic.List`1<System.Int32> rootList = this.rootList

		rootList.Clear()
		this.structDistanceDataList = local11
		this.structDistanceReferenceList = local11
		this.bendDistanceDataList = local11
		this.bendDistanceReferenceList = local11
		this.nearDistanceDataList = local11
		this.nearDistanceReferenceList = local11
		this.rootDistanceDataList = local11
		this.rootDistanceReferenceList = local11
		this.restoreRotationDataList = local11
		this.restoreRotationReferenceList = local11
		this.adjustRotationDataList = local11
		this.triangleBendDataList = local11
		this.triangleBendReferenceList = local11
		this.triangleBendWriteBufferCount = local11
		this.volumeDataList = local11
		this.volumeReferenceList = local11
		this.volumeWriteBufferCount = local11
		this.clampRotationDataList = local11
		this.clampRotationRootInfoList = local11
		this.lineRotationDataList = local11
		this.lineRotationRootInfoList = local11
		this.triangleRotationDataList = local11
		this.triangleRotationIndexList = local11
		this.edgeCollisionDataList = local11
		this.edgeCollisionReferenceList = local11
		this.edgeCollisionWriteBufferCount = local11

		if (constant210 != 0)
		    UnityEngine.Transform influenceTarget = clothParams.influenceTarget

		    System.Boolean boolean = UnityEngine.Object.op_Implicit(influenceTarget) //(Object exists)

		    if (boolean != False)
		    else

		        UnityEngine.Transform transform = .transform
		    endif
            

		    UnityEngine.Vector3 lossyScale = .lossyScale
		    System.Single single = lossyScale.z
		    this.initScale.z = single

		    System.Collections.Generic.List`1<System.Collections.Generic.HashSet`1<System.Int32>> triangleToVertexLinkList = MagicaCloth.MeshUtility.GetTriangleToVertexLinkList()
		    System.Collections.Generic.List`1<System.Collections.Generic.HashSet`1<System.Int32>> list = new System.Collections.Generic.List`1<System.Collections.Generic.HashSet`1<System.Int32>>()

		    list..ctor()
		    System.Collections.Generic.List`1<System.Int32> useVertexList = this.useVertexList
		    System.Int32 _size = useVertexList._size

		    if (local11 >= _size)
                goto INSN_183C64950
            endif
		    ulong local52 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = useVertexList._items
		    T t = _items[local11]
		    System.Collections.Generic.HashSet`1<System.Int32> hashSet = new System.Collections.Generic.HashSet`1<System.Int32>()

		    hashSet..ctor()
		    ulong local56 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items2 = triangleToVertexLinkList._items
		    T t2 = _items2[t]

		    System.Collections.Generic.HashSet`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 == False)
                goto INSN_183C64888
            endif
		    System.Collections.Generic.List`1<System.Int32> useVertexList2 = this.useVertexList

		    System.Int32 int32 = useVertexList2.IndexOf(local10) //(T item)

		    System.Boolean boolean3 = hashSet.Add(int32) //(T item)

		    INSN_183C64888:
		    local11 += 1

		    .Dispose()

		    if (local11 != 0)
                goto INSN_183C6A236
            endif

		    if (local11 == 0)
                goto INSN_183C6492E
            endif
		    System.Int32 -1 = 4294967295

		    INSN_183C6492E:

		    list.Add(hashSet) //(T item)
		    local11 += 1

		    INSN_183C64950:

		    if (constant252 == 0)
                goto INSN_183C649CE
            endif
		    ulong local69 = 0
		    ulong local70 = 0

		    if (constant258 == 0)
                goto INSN_183C649D0
            endif

		    System.Collections.Generic.List`1<System.Collections.Generic.HashSet`1<System.Int32>> triangleToVertexLinkList2 = MagicaCloth.MeshUtility.GetTriangleToVertexLinkList()

		    INSN_183C649CE:
		    ulong local75 = 0

		    INSN_183C649D0:

		    System.Collections.Generic.List`1<System.Int32> useParentVertexList = .GetUseParentVertexList()
		    local11.m_value = useParentVertexList

		    if (local75 >= )
                goto INSN_183C64A7C
            endif

		    System.Boolean boolean4 = .Contains(local75) //(T item)

		    if (boolean4 != False)
                goto INSN_183C64A76
            endif

		    if (boolean4 == True)
                goto INSN_183C64A76
            endif
		    System.Int64 local79 = 0x10000

		    .SetFlag(local75, local79) //(Int32 vindex, UInt32 flag)

		    INSN_183C64A76:
		    local75 += 1

		    INSN_183C64A7C:
		    System.Collections.Generic.List`1<System.Int32> list2 = new System.Collections.Generic.List`1<System.Int32>()

		    list2..ctor()
		    System.Int64 local81 = 32

		    while (local75 < )
		        ulong local83 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        //UNKNOWN CLASS OFFSET READ HERE

		        list2.Add(local75) //(T item)
		        local75 += 1
		    endwhile
            
		    list2. = list2
		    System.Collections.Generic.List`1<System.Single> list3 = new System.Collections.Generic.List`1<System.Single>()

		    list3..ctor()

		    if ( <= 0)
                goto INSN_183C64CA5
            endif

		    System.Int32 int322 = list3.IndexOf(local75) //(T item)

		    INSN_183C64CA5:

		    System.Collections.Generic.List`1<System.Collections.Generic.List`1<System.Int32>> useRootLineList = .GetUseRootLineList()
		    System.Collections.Generic.List`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData> list4 = new System.Collections.Generic.List`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData>()

		    list4..ctor()
		    System.Collections.Generic.HashSet`1<System.UInt32> hashSet2 = new System.Collections.Generic.HashSet`1<System.UInt32>()

		    hashSet2..ctor()

		    if (local75 >= )
                goto INSN_183C650A6
            endif

		    System.Boolean isInvalidVertex = .IsInvalidVertex(local75) //(Int32 vindex)

		    if (isInvalidVertex != False)
                goto INSN_183C6509F
            endif

		    System.Boolean isExtendVertex = .IsExtendVertex(local75) //(Int32 vindex)

		    if (isExtendVertex != False)
                goto INSN_183C6509F
            endif

		    System.Collections.Generic.HashSet`1/Enumerator<T> enumerator2 = .GetEnumerator()

		    System.Boolean boolean5 = .MoveNext()

		    if (boolean5 == False)
                goto INSN_183C64FD8
            endif

		    System.Int32 int323 = .IndexOf(local10) //(T item)

		    System.Boolean isInvalidVertex2 = .IsInvalidVertex(int323) //(Int32 vindex)

		    if (isInvalidVertex2 != False)
                goto INSN_183C64DE0
            endif

		    System.Boolean isExtendVertex2 = .IsExtendVertex(int323) //(Int32 vindex)

		    if (isExtendVertex2 != False)
                goto INSN_183C64DE0
            endif

		    System.Boolean isFixedVertex = .IsFixedVertex(local75) //(Int32 vindex)

		    if (isFixedVertex != False)
                goto INSN_183C64E6F
            endif

		    System.Boolean isExtendVertex3 = .IsExtendVertex(local75) //(Int32 vindex)

		    if (isExtendVertex3 == False)
                goto INSN_183C64E99
            endif

		    INSN_183C64E6F:

		    System.Boolean isFixedVertex2 = .IsFixedVertex(int323) //(Int32 vindex)

		    if (isFixedVertex2 != False)
                goto INSN_183C64DE0
            endif

		    System.Boolean isExtendVertex4 = .IsExtendVertex(int323) //(Int32 vindex)

		    if (isExtendVertex4 != False)
                goto INSN_183C64DE0
            endif

		    INSN_183C64E99:

		    System.UInt32 uInt32 = MagicaReductionMesh.Utility.PackPair(local75, int323) //(Int32 v0, Int32 v1)

		    System.Boolean boolean6 = hashSet2.Contains(uInt32) //(T item)

		    if (boolean6 != False)
                goto INSN_183C64DE0
            endif
		      = boolean6.
		      = boolean6.

		    System.Single single2 = UnityEngine.Vector3.Distance()

		    list4.Add(local75) //(T item)

		    list4.Add()

		    System.Boolean boolean7 = hashSet2.Add(uInt32) //(T item)

		    INSN_183C64FD8:
		    local67 += 1

		    .Dispose()

		    if (local11 != 0)
                goto INSN_183C6A29E
            endif

		    if (local67 == 0)
                goto INSN_183C6509F
            endif
		    System.Int32 local118 = local67 - 1

		    INSN_183C6509F:
		    local75 += 1

		    INSN_183C650A6:

		    if ( <= 0)
                goto INSN_183C6530A
            endif
		    MagicaCloth.ReferenceDataBuilder`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData> referenceDataBuilder = new MagicaCloth.ReferenceDataBuilder`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData>()

		    referenceDataBuilder..ctor()
		      = referenceDataBuilder.

		    referenceDataBuilder.Init()

		    System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()

		    System.Boolean boolean8 = .MoveNext()

		    if (boolean8 == False)
                goto INSN_183C651A2
            endif
		    System.Int64 local123 = 1
		    System.Int32[] local124 = new System.Int32[1]
		    local124[0] = local10

		    referenceDataBuilder.AddData(local10, local124) //(T data, Int32[] indexes)

		    INSN_183C651A2:
		    local118 += 1

		    .Dispose()

		    if (local11 != 0)
                goto INSN_183C6A2D0
            endif

		    if (local118 == 0)
                goto INSN_183C65283
            endif
		    System.Int32 local129 = local118 - 1
		    if ( == 0x440) local118 = local129

		    INSN_183C65283:

		    System.ValueTuple`2<System.Collections.Generic.List`1<MagicaCloth.ReferenceDataIndex>,System.Collections.Generic.List`1<T>> directReferenceData = .GetDirectReferenceData()

		    MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData[] restoreDistanceDataArray = .ToArray()

		    MagicaCloth.ReferenceDataIndex[] referenceDataIndexArray = local131.ToArray()
		    local131. = referenceDataIndexArray

		    INSN_183C6530A:
		    ulong local134 = 0

		    list4.Clear()

		    if (local134 >= referenceDataIndexArray.Length)
                goto INSN_183C65A8F
            endif

		    System.Boolean isInvalidVertex3 = .IsInvalidVertex(local134) //(Int32 vindex)

		    if (isInvalidVertex3 != False)
                goto INSN_183C65A84
            endif

		    System.Boolean isExtendVertex5 = .IsExtendVertex(local134) //(Int32 vindex)

		    if (isExtendVertex5 != False)
                goto INSN_183C65A84
            endif
		      = isExtendVertex5.
		    System.Collections.Generic.List`1<MagicaCloth.ClothData/RestoreDistanceWork> list5 = new System.Collections.Generic.List`1<MagicaCloth.ClothData/RestoreDistanceWork>()

		    list5..ctor()
		    System.Collections.Generic.List`1<System.Int32> list6 = new System.Collections.Generic.List`1<System.Int32>()

		    list6..ctor(triangleToVertexLinkList) //(IEnumerable`1 collection)
		    System.Int32 _size2 = list6._size

		    if (local134 >= _size2)
                goto INSN_183C657D1
            endif

		    System.Int32 int324 = list6.IndexOf()

		    System.Boolean isInvalidVertex4 = .IsInvalidVertex(int324) //(Int32 vindex)

		    if (isInvalidVertex4 != False)
                goto INSN_183C657CA
            endif

		    System.Boolean isExtendVertex6 = .IsExtendVertex(int324) //(Int32 vindex)

		    if (isExtendVertex6 != False)
                goto INSN_183C657CA
            endif
		    System.Int32 1 = 1

		    if (1 >= )
                goto INSN_183C657C6
            endif

		    System.Int32 int325 = list6.IndexOf(1) //(T item)

		    System.Boolean isInvalidVertex5 = .IsInvalidVertex(int325) //(Int32 vindex)

		    if (isInvalidVertex5 != False)
                goto INSN_183C657B8
            endif

		    System.Boolean isExtendVertex7 = .IsExtendVertex(int325) //(Int32 vindex)

		    if (isExtendVertex7 != False)
                goto INSN_183C657B8
            endif
		    int325 = int324

		    System.Boolean isFixedVertex3 = .IsFixedVertex(int325) //(Int32 vindex)

		    if (isFixedVertex3 != False)
                goto INSN_183C65577
            endif
		    int325 = int324

		    System.Boolean isExtendVertex8 = .IsExtendVertex(int325) //(Int32 vindex)

		    if (isExtendVertex8 == False)
                goto INSN_183C655A1
            endif

		    INSN_183C65577:

		    System.Boolean isFixedVertex4 = .IsFixedVertex(int325) //(Int32 vindex)

		    if (isFixedVertex4 != False)
                goto INSN_183C657B8
            endif

		    System.Boolean isExtendVertex9 = .IsExtendVertex(int325) //(Int32 vindex)

		    if (isExtendVertex9 != False)
                goto INSN_183C657B8
            endif

		    INSN_183C655A1:

		    [instruction error - managed method being called is null]
		    MagicaCloth.ClothData/RestoreDistanceWork restoreDistanceWork = new MagicaCloth.ClothData/RestoreDistanceWork()

		    restoreDistanceWork..ctor()
		    restoreDistanceWork.vertexPair = isExtendVertex9
		      = restoreDistanceWork.
		      = restoreDistanceWork.

		    [instruction error - managed method being called is null]
		      = isExtendVertex5.

		    [instruction error - managed method being called is null]
		      = isExtendVertex5.

		    [instruction error - managed method being called is null]
		      = isExtendVertex5.
		    ulong local168 = 0

		    Unity.Mathematics.float3 float3 = MagicaCloth.MathUtility.ClosestPtPointSegment()
		    System.Single single3 = float3.z

		    [instruction error - managed method being called is null]
		      = isExtendVertex5.

		    System.Single single4 = Unity.Mathematics.math.distance()
		    restoreDistanceWork.dist = single4

		    list5.Add(restoreDistanceWork) //(T item)

		    INSN_183C657B8:
		    local147 += 1

		    INSN_183C657C6:

		    INSN_183C657CA:
		    local134 += 1

		    INSN_183C657D1:
		    System.Comparison`1<MagicaCloth.ClothData/RestoreDistanceWork> <>9__88_0 = MagicaCloth.ClothData/<>c.<>9__88_0

		    if (<>9__88_0 != 0)
                goto INSN_183C65872
            endif
		    MagicaCloth.ClothData/<>c <>c = MagicaCloth.ClothData/<>c.<>9
		    System.Comparison`1<MagicaCloth.ClothData/RestoreDistanceWork> comparison = new System.Comparison`1<MagicaCloth.ClothData/RestoreDistanceWork>()

		    comparison..ctor(<>c, {'<CreateConstraintData>b__88_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    MagicaCloth.ClothData/<>c.<>9 = comparison

		    INSN_183C65872:

		    list5.Sort(comparison) //(Comparison`1 comparison)

		    if (local168 >= )
                goto INSN_183C65A7D
            endif
		      = local168.

		    System.Boolean boolean9 = hashSet2.Contains(local168) //(T item)

		    if (boolean9 != False)
                goto INSN_183C65A72
            endif
		      = local168.

		    [instruction error - managed method being called is null]
		      = boolean9.
		      = boolean9.

		    System.Single single5 = UnityEngine.Vector3.Distance()

		    list4.Add(local11) //(T item)

		    list4.Add(local11) //(T item)
		      = local168.

		    System.Boolean boolean10 = hashSet2.Add(local11) //(T item)

		    INSN_183C65A72:
		    local168 += 1

		    INSN_183C65A7D:

		    INSN_183C65A84:
		    local134 += 1

		    INSN_183C65A8F:

		    if ( <= 0)
                goto INSN_183C65CF8
            endif
		    MagicaCloth.ReferenceDataBuilder`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData> referenceDataBuilder2 = new MagicaCloth.ReferenceDataBuilder`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData>()

		    referenceDataBuilder2..ctor()
		      = referenceDataBuilder2.

		    referenceDataBuilder2.Init()

		    System.Collections.Generic.List`1/Enumerator<T> enumerator4 = .GetEnumerator()

		    System.Boolean boolean11 = .MoveNext()

		    if (boolean11 == False)
                goto INSN_183C65B92
            endif
		    System.Int64 local187 = 1
		    System.Int32[] local188 = new System.Int32[1]
		    local188[0] = local10

		    referenceDataBuilder2.AddData(local10, local188) //(T data, Int32[] indexes)

		    INSN_183C65B92:
		    local118 += 1
		    ulong local191 = 0

		    .Dispose()

		    if (local11 != 0)
                goto INSN_183C6A35C
            endif

		    if (local118 == 0)
                goto INSN_183C65C6B
            endif
		    System.Int32 local193 = local118 - 1
		    if ( == 0x7BC) local118 = local193

		    INSN_183C65C6B:

		    System.ValueTuple`2<System.Collections.Generic.List`1<MagicaCloth.ReferenceDataIndex>,System.Collections.Generic.List`1<T>> directReferenceData2 = .GetDirectReferenceData()

		    MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData[] restoreDistanceDataArray2 = .ToArray()

		    MagicaCloth.ReferenceDataIndex[] referenceDataIndexArray2 = local195.ToArray()
		    local195. = referenceDataIndexArray2

		    INSN_183C65CF8:

		    list4.Clear()

		    if (local191 >= referenceDataIndexArray2.Length)
                goto INSN_183C66236
            endif

		    System.Boolean isMoveVertex = .IsMoveVertex(local191) //(Int32 vindex)

		    if (isMoveVertex == False)
                goto INSN_183C6622B
            endif
		      = isMoveVertex.
		    System.Collections.Generic.List`1<MagicaCloth.ClothData/RestoreDistanceWork> list7 = new System.Collections.Generic.List`1<MagicaCloth.ClothData/RestoreDistanceWork>()

		    list7..ctor()

		    if (local191 >= )
                goto INSN_183C66022
            endif

		    if (local191 == null)
                goto INSN_183C6601B
            endif

		    System.Boolean boolean12 = list.Contains(local191) //(T item)

		    if (boolean12 != False)
                goto INSN_183C66013
            endif

		    [instruction error - managed method being called is null]

		    System.Boolean boolean13 = hashSet2.Contains()

		    if (boolean13 != False)
                goto INSN_183C66013
            endif
		      = boolean13.

		    System.Single single6 = UnityEngine.Vector3.Distance()

		    System.Single single7 = local207.Evaluate(single6) //(Single x)
		    MagicaCloth.ClothData/RestoreDistanceWork restoreDistanceWork2 = new MagicaCloth.ClothData/RestoreDistanceWork()

		    restoreDistanceWork2..ctor()
		    restoreDistanceWork2.vertexPair = local203
		    restoreDistanceWork2.dist = single6

		    list7.Add(restoreDistanceWork2) //(T item)

		    INSN_183C66013:

		    INSN_183C6601B:
		    local191 += 1

		    INSN_183C66022:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Collections.Generic.List`1<System.Int32> SortTetra(System.Int32 v0, System.Int32 v1, System.Int32 v2, System.Int32 v3, System.Collections.Generic.List`1<System.Single> meshVertexDepthList)
		MagicaCloth.ClothData/<>c__DisplayClass89_0 enumeratorInstance = new MagicaCloth.ClothData/<>c__DisplayClass89_0()

		enumeratorInstance..ctor()
		enumeratorInstance.meshVertexDepthList = 0
		System.Collections.Generic.List`1<System.Int32> list = new System.Collections.Generic.List`1<System.Int32>()

		list..ctor()

		list.Add(v0) //(T item)
		v0 = v1

		list.Add(v0) //(T item)
		v0 = v2

		list.Add(v0) //(T item)

		list.Add()
		System.Comparison`1<System.Int32> comparison = new System.Comparison`1<System.Int32>()

		comparison..ctor(enumeratorInstance, {'<SortTetra>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		list.Sort(comparison) //(Comparison`1 comparison)
		return list
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Collections.Generic.List`1<System.Int32> CheckTetraDirection(System.Int32 v0, System.Int32 v1, System.Int32 v2, System.Int32 v3, System.Collections.Generic.HashSet`1<System.UInt64> trianglePackSet, System.Collections.Generic.List`1<System.Single> meshVertexDepthList)
		MagicaCloth.ClothData/<>c__DisplayClass90_0 enumeratorInstance = new MagicaCloth.ClothData/<>c__DisplayClass90_0()
		ulong local8 = 0

		enumeratorInstance..ctor()
		enumeratorInstance.meshVertexDepthList = local8

		System.UInt64 uInt64 = MagicaCloth.DataUtility.PackTriple()

		System.UInt64 uInt642 = MagicaCloth.DataUtility.PackTriple()

		System.UInt64 uInt643 = MagicaCloth.DataUtility.PackTriple()

		System.UInt64 uInt644 = MagicaCloth.DataUtility.PackTriple()
		System.Collections.Generic.List`1<System.UInt64> list = new System.Collections.Generic.List`1<System.UInt64>()

		list..ctor()

		list.Add(uInt64) //(T item)
		uInt64 = uInt642

		list.Add(uInt64) //(T item)
		uInt64 = uInt643

		list.Add(uInt64) //(T item)
		uInt64 = uInt644

		list.Add(uInt64) //(T item)
		ulong local18 = 0
		ulong local19 = 0
		System.Int32 32 = 32
		System.Int32 _size = list._size

		if (local19 < _size)
		    ulong local21 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = list._items
		     local23 = _items[]

		    System.Boolean boolean = uInt643.Contains()

		    if (boolean != False)
		        local18 += 1
		         += 8
		    endif
            

		    list.RemoveAt(local18) //(Int32 index)
		endif
        

		if (_size == 0)
            goto INSN_183C638DC
        endif
		System.Comparison`1<System.UInt64> comparison = new System.Comparison`1<System.UInt64>()

		comparison..ctor(enumeratorInstance, {'<CheckTetraDirection>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		list.Sort(comparison) //(Comparison`1 comparison)
		System.Collections.Generic.List`1<System.Int32> list2 = new System.Collections.Generic.List`1<System.Int32>()

		list2..ctor()

		list2.Add()

		list2.Add()

		list2.Add()

		list2.Add()

		if ( > 0)
            goto INSN_183C637AB
        endif
		ulong local27 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_183C637AB:
		T[] _items2 = list._items
		T local30 = _items2[0]

		[instruction error - managed method being called is null]

		System.Boolean boolean2 = list2.Remove()

		System.Boolean boolean3 = list2.Remove()

		System.Boolean boolean4 = list2.Remove()

		if ( > 0)
            goto INSN_183C63810
        endif
		ulong local34 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_183C63810:
		T[] _items3 = list2._items
		System.Collections.Generic.List`1<System.Single> meshVertexDepthList = enumeratorInstance.meshVertexDepthList
		T local37 = _items3[0]
		ulong local38 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items4 = meshVertexDepthList._items
		T t = _items4[local37]

		if (local37 == )
            goto INSN_183C638DC
        endif
		System.Collections.Generic.List`1<System.Int32> list3 = new System.Collections.Generic.List`1<System.Int32>()

		list3..ctor()

		list3.Add()

		list3.Add()

		list3.Add()

		list3.Add()
		return list3

		INSN_183C638DC:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Boolean CalcTriangleBendRestAngle(UnityEngine.Vector3 p0, UnityEngine.Vector3 p1, UnityEngine.Vector3 p2, UnityEngine.Vector3 p3, System.Single& restAngle)

		System.Single magnitude = this.magnitude

		UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Cross()

		UnityEngine.Vector3 vector32 = UnityEngine.Vector3.Cross()

		System.Single sqrMagnitude = this.sqrMagnitude

		System.Single sqrMagnitude2 = this.sqrMagnitude

		this.Normalize()

		this.Normalize()
		  =  * .
		  =  * .
		  =  * .
		ulong local28 = 0
		return local28



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Int32 RestTriangleVertex(System.Int32 tindex, System.Int32 v0, System.Int32 v1, System.Collections.Generic.List`1<System.Int32> triangleList)
		ulong local5 = 0
		ulong local6 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		if (tindex != v0)

		    if (tindex == v1)
		    endif
            
		    tindex += 1
		    local5 += 1
		     += 4
		endwhile
        
		goto INSN_183C6D66D
        
		endif
    
		return tindex

		INSN_183C6D66D:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Collections.Generic.List`1<System.Single> GetMeshVertexDepthList(System.Int32 vertexCount, System.Collections.Generic.List`1<System.Single> depthList)
		System.Collections.Generic.List`1<System.Single> list = new System.Collections.Generic.List`1<System.Single>()

		list..ctor()
		ulong local4 = 0

		if (vertexCount > 0)
		    System.Collections.Generic.List`1<System.Int32> useVertexList = this.useVertexList

		    System.Int32 int32 = useVertexList.IndexOf(local4) //(T item)

		    list.Add(int32) //(T item)
		    local4 += 1
		endif
        
		return list
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Collections.Generic.List`1<System.Int32> GetUseParentVertexList(System.Int32 vertexCount, System.Collections.Generic.List`1<System.Collections.Generic.HashSet`1<System.Int32>> vlink, System.Collections.Generic.List`1<UnityEngine.Vector3> wposList, System.Collections.Generic.List`1<System.Single> depthList)
		. = 18446744073709551614
		ulong local5 = 0
		ulong local6 = 0
		MagicaCloth.ClothData/<>c__DisplayClass94_0 enumeratorInstance = new MagicaCloth.ClothData/<>c__DisplayClass94_0()

		enumeratorInstance..ctor()
		enumeratorInstance.depthList = 0
		System.Collections.Generic.List`1<System.Int32> list = new System.Collections.Generic.List`1<System.Int32>()

		list..ctor()
		System.Collections.Generic.List`1<System.Int32> list2 = new System.Collections.Generic.List`1<System.Int32>()

		list2..ctor()
		System.Collections.Generic.List`1<System.Int32> list3 = new System.Collections.Generic.List`1<System.Int32>()

		list3..ctor()

		if (vertexCount > 0)

		    list.Add(-1) //(T item)

		    System.Int32 int32 = list.IndexOf(local6) //(T item)

		    list2.Add(int32) //(T item)

		    System.Boolean isFixedVertex = .IsFixedVertex(int32) //(Int32 vindex)

		    if (isFixedVertex != False)

		        list3.Add(int32) //(T item)
		    endif
            
		    local6 += 1
		endwhile
        
		goto INSN_183C6C8A7
        
		System.Collections.Generic.List`1<UnityEngine.Vector3> list4 = new System.Collections.Generic.List`1<UnityEngine.Vector3>()

		list4..ctor()
		System.Collections.Generic.List`1<System.Single> list5 = new System.Collections.Generic.List`1<System.Single>()

		list5..ctor()
		enumeratorInstance.nearFixedDistList = list5
		ulong local17 = 0
		System.Collections.Generic.List`1<System.Single> depthList = enumeratorInstance.depthList

		if (local17 >= )
            goto INSN_183C6C18E
        endif

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single = zero.z
		ulong local22 = 0
		ulong local23 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = list5._items
		T t = _items[local17]
		ulong local26 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_183C6C066
        endif
		ulong local32 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		System.Single single2 = UnityEngine.Vector3.Distance()
		ulong local36 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_183C6C066:
		local6 += 1

		.Dispose()

		if (local17 != 0)
            goto INSN_183C6C8B3
        endif

		if (local6 == 0)
            goto INSN_183C6C127
        endif
		System.Int32 -1 = 4294967295

		INSN_183C6C127:

		list4.Add()
		System.Collections.Generic.List`1<System.Single> nearFixedDistList = enumeratorInstance.nearFixedDistList

		nearFixedDistList.Add()
		local17 += 1

		INSN_183C6C18E:

		if ( <= 0)
            goto INSN_183C6C73B
        endif
		System.Comparison`1<System.Int32> comparison = new System.Comparison`1<System.Int32>()

		comparison..ctor(enumeratorInstance, {'<GetUseParentVertexList>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		list2.Sort(comparison) //(Comparison`1 comparison)
		System.Collections.Generic.HashSet`1<System.Int32> hashSet = new System.Collections.Generic.HashSet`1<System.Int32>()

		hashSet..ctor()

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_183C6C6DB
        endif

		System.Boolean isMoveVertex = .IsMoveVertex(local5) //(Int32 vindex)

		if (isMoveVertex == False)
            goto INSN_183C6C240
        endif
		ulong local48 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		ulong local49 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		System.Int32 0 = 0

		UnityEngine.Vector3 normalized = .normalized
		System.Single single3 = normalized.z

		UnityEngine.Vector3 zero3 = UnityEngine.Vector3.zero

		System.Collections.Generic.HashSet`1/Enumerator<T> enumerator3 = .GetEnumerator()

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
            goto INSN_183C6C60C
        endif

		System.Int32 int322 = .IndexOf(local5) //(T item)
		System.Collections.Generic.List`1<System.Single> depthList2 = enumeratorInstance.depthList
		System.Collections.Generic.List`1<System.Single> depthList3 = enumeratorInstance.depthList

		if (constant137 > constant137)
            goto INSN_183C6C43F
        endif

		if (int322 == isMoveVertex)
		endwhile
        
		goto INSN_183C6C8E7
        

		if (enumeratorInstance != isMoveVertex)
		    ulong local64 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    System.Int32 0 = 0

		    UnityEngine.Vector3 normalized2 = .normalized
		    System.Single single4 = normalized2.z
		      = single3 * .

		    INSN_183C6C60C:
		    local39 += 1

		    .Dispose()

		    if (local5 != 0)
                goto INSN_183C6C901
            endif

		    if (local39 == 0)
                goto INSN_183C6C6A0
            endif
		    System.Int32 local69 = local39 - 1

		    INSN_183C6C6A0:

		    list.set_Item(isMoveVertex, local5) //(Int32 index, T value)

		    INSN_183C6C6DB:
		    int322 = local69
		    local69 += 1

		    .Dispose()

		    if (local5 != 0)
                goto INSN_183C6C92A
            endif

		    if (local69 == 0)
                goto INSN_183C6C740
            endif
		    System.Int32 local71 = local69 - 1
		    int322 = local71
		    if ( == 713) local69 = local71

		    INSN_183C6C73B:

		    INSN_183C6C740:
		    System.Collections.Generic.List`1<System.Int32> list6 = new System.Collections.Generic.List`1<System.Int32>()

		    list6..ctor()

		    System.Collections.Generic.List`1/Enumerator<T> enumerator4 = .GetEnumerator()

		    System.Boolean boolean4 = .MoveNext()

		    if (boolean4 == False)
                goto INSN_183C6C819
            endif
		    ulong local76 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items2 = list._items
		    T t2 = _items2[local5]

		    System.Int32 int323 = .IndexOf(t2) //(T item)

		    list6.Add(int323) //(T item)

		    INSN_183C6C819:
		    int323 = local69

		    .Dispose()

		    if (local5 != 0)
                goto INSN_183C6C94B
            endif
		    return list6
		    throw new System.NullReferenceException()

		    INSN_183C6C8B3:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Collections.Generic.List`1<System.Int32> GetUseRootVertexList(System.Collections.Generic.List`1<System.Int32> parentVertexList)
		System.Collections.Generic.List`1<System.Int32> list = new System.Collections.Generic.List`1<System.Int32>()

		list..ctor()
		System.Collections.Generic.List`1<System.Int32> useVertexList = this.useVertexList
		ulong local4 = 0
		System.Int32 32 = 32

		while (local4 < )
		    ulong local6 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = parentVertexList._items
		     local8 = _items[]

		    list.Add()
		    System.Collections.Generic.List`1<System.Int32> useVertexList2 = this.useVertexList
		    local4 += 1
		     += 4
		endwhile
        
		return list
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Collections.Generic.List`1<MagicaCloth.ClothData/VertexInfo> GetUseVertexInfoList(System.Collections.Generic.List`1<System.Int32> parentVertexList)
		System.Collections.Generic.List`1<MagicaCloth.ClothData/VertexInfo> list = new System.Collections.Generic.List`1<MagicaCloth.ClothData/VertexInfo>()

		list..ctor()
		System.Collections.Generic.List`1<System.Int32> useVertexList = this.useVertexList
		ulong local4 = 0

		while (local4 < )
		    MagicaCloth.ClothData/VertexInfo vertexInfo = new MagicaCloth.ClothData/VertexInfo()

		    vertexInfo..ctor()
		    vertexInfo.vertexIndex = local4

		    list.Add(vertexInfo) //(T item)
		    System.Collections.Generic.List`1<System.Int32> useVertexList2 = this.useVertexList
		    local4 += 1
		endwhile
        
		System.Int64 local8 = 32

		if (local4 < )
		    ulong local9 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = parentVertexList._items
		     local11 = _items[local8]
		    _items[0] = _items
		    _items. = local11
		    System.Int32 length = _items.Length

		    length.Add(local4) //(T item)
		    T local13 = _items[1]

		    local13.Add()
		    System.Collections.Generic.List`1<System.Int32> useVertexList3 = this.useVertexList
		    local4 += 1
		    local8 += 4

		    if (useVertexList3 == 0)
		    endwhile
            
		    goto INSN_183C6D1C3
            
		else
		    return list
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Collections.Generic.List`1<System.Collections.Generic.List`1<System.Int32>> GetUseRootLineList(System.Collections.Generic.List`1<System.Int32> parentVertexList)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local4 = 0

		System.Collections.Generic.List`1<MagicaCloth.ClothData/VertexInfo> useVertexInfoList = this.GetUseVertexInfoList(parentVertexList) //(List`1 parentVertexList)
		System.Collections.Generic.List`1<System.Collections.Generic.List`1<System.Int32>> list = new System.Collections.Generic.List`1<System.Collections.Generic.List`1<System.Int32>>()

		list..ctor()

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if ( < 0)
		        ulong local11 = 0
		          = local2.

		        if (local11 < )
		            System.Collections.Generic.List`1<System.Int32> list2 = new System.Collections.Generic.List`1<System.Int32>()

		            list2..ctor()
		            System.Collections.Generic.Queue`1<MagicaCloth.ClothData/VertexInfo> queue = new System.Collections.Generic.Queue`1<MagicaCloth.ClothData/VertexInfo>()

		            queue..ctor()
		              = local2.

		            list2.Add()
		              = local2.

		            queue.Enqueue()

		            if ( <= 0)
                        goto INSN_183C6CDB2
                    endif

		            MagicaCloth.ClothData/VertexInfo vertexInfo = queue.Dequeue()
		            System.Int32 vertexIndex = vertexInfo.vertexIndex

		            list2.Add(vertexIndex) //(T item)
		            System.Collections.Generic.List`1<System.Int32> childVertexList = vertexInfo.childVertexList

		            System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		            System.Boolean boolean2 = .MoveNext()

		            if (boolean2 != False)

		                queue.Enqueue()
		            endif
                    
		            local4 += 1

		            .Dispose()

		            if (constant66 != 0)
                        goto INSN_183C6CE3B
                    endif

		            if (local4 != 0)
		            endwhile
                    
		            goto INSN_183C6CE59
                    
		            System.Int32 -1 = 4294967295

		            if ( == 197)

		                INSN_183C6CDB2:

		                list.Add(list2) //(T item)
		                local11 += 1
		            endif
                    

		            .Dispose()

		            if (constant75 != 0)
                        goto INSN_183C6CE82
                    endif
		            return list
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_183C6CE3B:
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_183C6CE59:
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_183C6CE82:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothData
	System.Void .ctor()
		System.Collections.Generic.List`1<System.Int32> list = new System.Collections.Generic.List`1<System.Int32>()

		list..ctor()
		this.useVertexList = list
		System.Collections.Generic.List`1<System.Int32> list2 = new System.Collections.Generic.List`1<System.Int32>()

		list2..ctor()
		this.selectionData = list2
		System.Collections.Generic.List`1<System.UInt32> list3 = new System.Collections.Generic.List`1<System.UInt32>()

		list3..ctor()
		this.vertexFlagLevelList = list3
		System.Collections.Generic.List`1<System.Single> list4 = new System.Collections.Generic.List`1<System.Single>()

		list4..ctor()
		this.vertexDepthList = list4
		System.Collections.Generic.List`1<System.Int32> list5 = new System.Collections.Generic.List`1<System.Int32>()

		list5..ctor()
		this.rootList = list5
		System.Collections.Generic.List`1<System.Int32> list6 = new System.Collections.Generic.List`1<System.Int32>()

		list6..ctor()
		this.parentList = list6

		base..ctor()
		return


