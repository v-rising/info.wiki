Type: VirtualMeshDeformer


	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshDeformer
	System.Int32 GetDataHash()

		System.Int32 dataHash = base.GetDataHash()
		System.Collections.Generic.List`1<MagicaCloth.MagicaRenderDeformer> renderDeformerList = this.renderDeformerList
		System.Int32 _size = renderDeformerList._size

		System.Int32 dataHash2 = MagicaCloth.DataHashExtensions.GetDataHash(dataHash) //(Object data)
		System.Collections.Generic.List`1<MagicaCloth.MagicaRenderDeformer> renderDeformerList2 = this.renderDeformerList

		System.Int32 dataHash3 = MagicaCloth.DataHashExtensions.GetDataHash<MagicaCloth.MagicaRenderDeformer>(renderDeformerList2) //(List`1 data)

		System.Int32 boneCount = base.BoneCount

		System.Int32 dataHash4 = MagicaCloth.DataHashExtensions.GetDataHash(boneCount) //(Object data)
		System.Collections.Generic.List`1<UnityEngine.Transform> boneList = this.boneList

		System.Int32 dataHash5 = MagicaCloth.DataHashExtensions.GetDataHash<UnityEngine.Transform>(boneList) //(List`1 data)
		dataHash5 += dataHash4
		dataHash5 += dataHash3
		dataHash5 += dataHash2
		dataHash5 += dataHash
		return dataHash5
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshDeformer
	System.Void OnInit()

		base.OnInit()
		MagicaCloth.RuntimeStatus status = this.status

		if (status.init != False)

		    if (status.initError == False)
		    endif
            

		    MagicaCloth.MeshData meshData = this.MeshData
		    ulong local5 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(meshData, local5) //(Object x, Object y)

		    if (boolean == False)

		        MagicaCloth.MeshData meshData2 = this.MeshData

		        MagicaCloth.Define/Error error = meshData2.VerifyData()

		        if (error == 0)
		            ulong local9 = 0

		            MagicaCloth.MeshData meshData3 = this.MeshData

		            System.Int32 childCount = meshData3.ChildCount

		            if (local9 < childCount)
		                System.Collections.Generic.List`1<MagicaCloth.MagicaRenderDeformer> renderDeformerList = this.renderDeformerList

		                System.Boolean boolean2 = UnityEngine.Object.op_Equality()

		                if (boolean2 != False)
                            goto INSN_181A92B14
                        endif
		                System.Collections.Generic.List`1<MagicaCloth.MagicaRenderDeformer> renderDeformerList2 = this.renderDeformerList

		                System.Boolean boolean3 = UnityEngine.Object.op_Equality()

		                if (boolean3 != False)
                            goto INSN_181A92B14
                        endif

		                boolean2.Init()

		                [instruction error - managed method being called is null]
		                  = boolean3.

		                if ( != 0)

		                    if ( == 0)
		                    endif
                            
		                    local9 += 1

		                    MagicaCloth.MeshData meshData4 = this.MeshData
		                endif
                        

		                MagicaCloth.MeshData meshData5 = this.MeshData
		                System.Int32 vertexCount = meshData5.vertexCount
		                this.<VertexCount>k__BackingField = vertexCount

		                MagicaCloth.MeshData meshData6 = this.MeshData
		                System.Int32 triangleCount = meshData6.triangleCount
		                this.<TriangleCount>k__BackingField = triangleCount

		                MagicaCloth.MeshData meshData7 = this.MeshData

		                if (meshData7.vertexToTriangleIndexList != 0)

		                    MagicaCloth.MeshData meshData8 = this.MeshData
		                    System.Int32[] vertexToTriangleIndexList = meshData8.vertexToTriangleIndexList
		                    System.Int32 length = vertexToTriangleIndexList.Length
		                else
		                    ulong local32 = 0
		                endif
                        

		                MagicaCloth.MeshData meshData9 = this.MeshData
		                System.Int32 dataHash = meshData9.dataHash

		                MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		                MagicaCloth.PhysicsManagerMeshData mesh = instance.Mesh

		                System.Boolean isEmptySharedVirtualMesh = mesh.IsEmptySharedVirtualMesh(dataHash) //(Int32 uid)

		                MagicaCloth.MagicaPhysicsManager instance2 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		                MagicaCloth.PhysicsManagerMeshData mesh2 = instance2.Mesh

		                MagicaCloth.MeshData meshData10 = this.MeshData
		                System.Int32 vertexCount2 = meshData10.vertexCount

		                MagicaCloth.MeshData meshData11 = this.MeshData

		                System.Int32 weightCount = meshData11.WeightCount

		                MagicaCloth.MeshData meshData12 = this.MeshData
		                System.Int32 boneCount = meshData12.boneCount

		                MagicaCloth.MeshData meshData13 = this.MeshData
		                UnityEngine.GameObject targetObject = this.targetObject
		                System.Int32 triangleCount2 = meshData13.triangleCount

		                UnityEngine.Transform transform = targetObject.transform

		                System.Int32 int32 = mesh2.AddVirtualMesh(dataHash, vertexCount2, weightCount, boneCount, triangleCount2, local32, transform) //(Int32 uid, Int32 vertexCount, Int32 weightCount, Int32 boneCount, Int32 triangleCount, Int32 vertexToTriangleIndexCount, Transform transform)
		                this.<MeshIndex>k__BackingField = int32

		                MagicaCloth.MeshData meshData14 = this.MeshData
		                System.Int32 vertexCount3 = meshData14.vertexCount
		                this.<SkinningVertexCount>k__BackingField = vertexCount3

		                if (isEmptySharedVirtualMesh == False)
                            goto INSN_181A92965
                        endif

		                MagicaCloth.MagicaPhysicsManager instance3 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		                MagicaCloth.PhysicsManagerMeshData mesh3 = instance3.Mesh
		                System.Int32 MeshIndex = this.<MeshIndex>k__BackingField

		                MagicaCloth.MeshData meshData15 = this.MeshData
		                System.UInt32[] vertexInfoList = meshData15.vertexInfoList

		                MagicaCloth.MeshData meshData16 = this.MeshData
		                MagicaCloth.MeshData/VertexWeight[] vertexWeightList = meshData16.vertexWeightList

		                MagicaCloth.MeshData meshData17 = this.MeshData
		                UnityEngine.Vector2[] uvList = meshData17.uvList

		                MagicaCloth.MeshData meshData18 = this.MeshData
		                System.Int32[] triangleList = meshData18.triangleList

		                MagicaCloth.MeshData meshData19 = this.MeshData
		                System.UInt32[] vertexToTriangleInfoList = meshData19.vertexToTriangleInfoList

		                MagicaCloth.MeshData meshData20 = this.MeshData
		                System.Int32[] vertexToTriangleIndexList2 = meshData20.vertexToTriangleIndexList

		                mesh3.SetSharedVirtualMeshData(MeshIndex, vertexInfoList, vertexWeightList, uvList, triangleList, vertexToTriangleInfoList, vertexToTriangleIndexList2) //(Int32 virtualMeshIndex, UInt32[] sharedVertexInfoList, VertexWeight[] sharedWeightList, Vector2[] sharedUv, Int32[] sharedTriangles, UInt32[] vertexToTriangleInfoList, Int32[] vertexToTriangleIndexList)

		                INSN_181A92965:
		                ulong local76 = 0

		                MagicaCloth.MeshData meshData21 = this.MeshData
		                System.Int32 32 = 32

		                System.Int32 childCount2 = meshData21.ChildCount

		                if (local76 >= childCount2)
                            goto INSN_181A92B21
                        endif

		                MagicaCloth.MeshData meshData22 = this.MeshData
		                System.Collections.Generic.List`1<MagicaCloth.MeshData/ChildData> childDataList = meshData22.childDataList
		                ulong local82 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                T[] _items = childDataList._items
		                System.Int32 16 = 16
		                 local84 = _items[]

		                MagicaCloth.MagicaPhysicsManager instance4 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		                MagicaCloth.PhysicsManagerMeshData mesh4 = instance4.Mesh

		                System.Boolean isEmptySharedChildMesh = mesh4.IsEmptySharedChildMesh(dataHash) //(Int64 cuid)

		                MagicaCloth.MagicaPhysicsManager instance5 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		                MagicaCloth.PhysicsManagerMeshData mesh5 = instance5.Mesh
		                  = .
		                MagicaCloth.UpdateTimeManager updateTime = instance5.updateTime
		                  = .

		                System.Int32 int322 = mesh5.AddSharedChildMesh()
		                dataHash = int322

		                if (isEmptySharedChildMesh == False)
                            goto INSN_181A92ACE
                        endif

		                MagicaCloth.MagicaPhysicsManager instance6 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		                MagicaCloth.PhysicsManagerMeshData mesh6 = instance6.Mesh
		                  = .
		                  = .

		                mesh6.SetSharedChildMeshData()

		                INSN_181A92ACE:
		                System.Collections.Generic.List`1<System.Int32> sharedChildMeshIndexList = this.sharedChildMeshIndexList

		                sharedChildMeshIndexList.Add(dataHash) //(T item)
		                local76 += 1
		                 += 8

		                MagicaCloth.MeshData meshData23 = this.MeshData

		                if (meshData23 != 0)
                            goto INSN_181A92990
                        endif
		            else
		                MagicaCloth.RuntimeStatus status2 = this.status
		                status2.initError = True
		            endif
                    
		            return
		        endif
                
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshDeformer
	System.Void Dispose()
		. = 18446744073709551614
		ulong local1 = 0

		System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		if (isInstance != False)

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerMeshData mesh = instance.Mesh
		    System.Int32 MeshIndex = this.<MeshIndex>k__BackingField

		    System.Boolean boolean = mesh.ExistsVirtualMesh(MeshIndex) //(Int32 virtualMeshIndex)

		    if (boolean != False)
		        System.Collections.Generic.List`1<System.Int32> sharedChildMeshIndexList = this.sharedChildMeshIndexList

		        System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		        System.Boolean boolean2 = .MoveNext()

		        if (boolean2 != False)

		            MagicaCloth.MagicaPhysicsManager instance2 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		            MagicaCloth.PhysicsManagerMeshData mesh2 = instance2.Mesh

		            mesh2.RemoveSharedChildMesh(local1) //(Int32 sharedChildMeshIndex)
		        endif
                

		        .Dispose()

		        if (local18 != 0)
                    goto INSN_181A90C20
                endif

		        MagicaCloth.MagicaPhysicsManager instance3 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance
		        ulong local20 = 0

		        MagicaCloth.PhysicsManagerMeshData mesh3 = instance3.Mesh

		        mesh3.RemoveVirtualMesh(local20) //(Int32 virtualMeshIndex)
		    endif
            

		    base.Dispose()
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_181A90C20:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshDeformer
	System.Void OnActive()
		ulong local1 = 0

		this.Finish(local1) //(Int32 bufferIndex)
		MagicaCloth.RuntimeStatus status = this.status

		if (status.init != False)

		    if (status.initError == False)

		        MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		        MagicaCloth.PhysicsManagerMeshData mesh = instance.Mesh
		        System.Collections.Generic.List`1<UnityEngine.Transform> boneList = this.boneList
		        System.Int32 MeshIndex = this.<MeshIndex>k__BackingField

		        mesh.AddVirtualMeshBone(MeshIndex, boneList) //(Int32 virtualMeshIndex, List`1 boneList)

		        MagicaCloth.MagicaPhysicsManager instance2 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		        MagicaCloth.PhysicsManagerMeshData mesh2 = instance2.Mesh
		        System.Int32 MeshIndex2 = this.<MeshIndex>k__BackingField

		        mesh2.SetVirtualMeshActive(MeshIndex2, True) //(Int32 virtualMeshIndex, Boolean sw)
		        return
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshDeformer
	System.Void OnInactive()
		ulong local1 = 0

		this.Finish(local1) //(Int32 bufferIndex)
		MagicaCloth.RuntimeStatus status = this.status

		if (status.init != False)

		    if (status.initError == False)

		        System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		        if (isInstance != False)

		            MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		            MagicaCloth.PhysicsManagerMeshData mesh = instance.Mesh
		            System.Int32 MeshIndex = this.<MeshIndex>k__BackingField
		            ulong local9 = 0

		            mesh.SetVirtualMeshActive(MeshIndex, local9) //(Int32 virtualMeshIndex, Boolean sw)

		            MagicaCloth.MagicaPhysicsManager instance2 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		            MagicaCloth.PhysicsManagerMeshData mesh2 = instance2.Mesh
		            System.Int32 MeshIndex2 = this.<MeshIndex>k__BackingField

		            mesh2.RemoveVirtualMeshBone(MeshIndex2) //(Int32 virtualMeshIndex)
		            return
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshDeformer
	System.Void Finish(System.Int32 bufferIndex)



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshDeformer
	System.Void ReplaceBone(System.Collections.Generic.Dictionary`2<UnityEngine.Transform,UnityEngine.Transform> boneReplaceDict)
		System.Collections.Generic.List`1<UnityEngine.Transform> boneList = this.boneList
		ulong local3 = 0
		System.Int32 32 = 32

		while (local3 < )
		    ulong local4 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = boneList._items
		     local7 = _items[]

		    UnityEngine.Transform replaceBone = MagicaCloth.MeshUtility.GetReplaceBone()

		    boneList.set_Item(local3, replaceBone) //(Int32 index, T value)
		    System.Collections.Generic.List`1<UnityEngine.Transform> boneList2 = this.boneList
		    local3 += 1
		     += 8
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshDeformer
	MagicaCloth.BaseMeshDeformer GetDeformer()
		return this



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshDeformer
	System.Single get_MergeVertexDistance()
		System.Single mergeVertexDistance = this.mergeVertexDistance
		return mergeVertexDistance



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshDeformer
	System.Single get_MergeTriangleDistance()
		System.Single mergeTriangleDistance = this.mergeTriangleDistance
		return mergeTriangleDistance



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshDeformer
	System.Single get_SameSurfaceAngle()
		System.Single sameSurfaceAngle = this.sameSurfaceAngle
		return sameSurfaceAngle



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshDeformer
	System.Int32 get_MaxWeightCount()

		if (this.useSkinning == False)
		    return 1
		endif
        
		System.Int32 maxWeightCount = this.maxWeightCount
		return maxWeightCount



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshDeformer
	System.Single get_WeightPow()
		System.Single weightPow = this.weightPow
		return weightPow



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshDeformer
	System.Int32 get_RenderDeformerCount()
		System.Collections.Generic.List`1<MagicaCloth.MagicaRenderDeformer> renderDeformerList = this.renderDeformerList
		System.Int32 _size = renderDeformerList._size
		return _size
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshDeformer
	MagicaCloth.MagicaRenderDeformer GetRenderDeformer(System.Int32 index)
		System.Collections.Generic.List`1<MagicaCloth.MagicaRenderDeformer> renderDeformerList = this.renderDeformerList
		ulong local3 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = renderDeformerList._items
		T t = _items[index]
		return t
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshDeformer
	System.Int32 GetRenderMeshDeformerIndex(MagicaCloth.RenderMeshDeformer deformer)
		MagicaCloth.VirtualMeshDeformer/<>c__DisplayClass33_0 enumeratorInstance = new MagicaCloth.VirtualMeshDeformer/<>c__DisplayClass33_0()

		enumeratorInstance..ctor()
		enumeratorInstance.deformer = deformer
		System.Collections.Generic.List`1<MagicaCloth.MagicaRenderDeformer> renderDeformerList = this.renderDeformerList
		System.Predicate`1<MagicaCloth.MagicaRenderDeformer> predicate = new System.Predicate`1<MagicaCloth.MagicaRenderDeformer>()

		predicate..ctor(enumeratorInstance, {'<GetRenderMeshDeformerIndex>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Int32 int32 = renderDeformerList.FindIndex(predicate) //(Predicate`1 match)
		return int32
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshDeformer
	System.Collections.Generic.List`1<MagicaCloth.MeshData> GetRenderDeformerMeshList()
		System.Collections.Generic.List`1<MagicaCloth.MeshData> list = new System.Collections.Generic.List`1<MagicaCloth.MeshData>()

		list..ctor()
		System.Collections.Generic.List`1<MagicaCloth.MagicaRenderDeformer> renderDeformerList = this.renderDeformerList
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 32 = 32

		while (local3 < )
		    ulong local5 = 0
		    ulong local6 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = renderDeformerList._items
		     local8 = _items[]

		    System.Boolean boolean = UnityEngine.Object.op_Inequality()

		    if (boolean != False)
		        System.Collections.Generic.List`1<MagicaCloth.MagicaRenderDeformer> renderDeformerList2 = this.renderDeformerList
		        local3 = local4

		        [instruction error - managed method being called is null]

		        System.Int32 int32 = boolean.System.IConvertible.ToInt32()
		    endif
            
		    local3 = local5

		    list.Add(local5) //(T item)
		    System.Collections.Generic.List`1<MagicaCloth.MagicaRenderDeformer> renderDeformerList3 = this.renderDeformerList
		    local4 += 1
		     += 8
		    local3 = local4
		endwhile
        
		return list
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshDeformer
	System.Boolean IsMeshUse()
		MagicaCloth.RuntimeStatus status = this.status

		if (status.init != False)

		    if (status.initError == False)

		        MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		        MagicaCloth.PhysicsManagerMeshData mesh = instance.Mesh
		        System.Int32 MeshIndex = this.<MeshIndex>k__BackingField

		        System.Boolean isUseVirtualMesh = mesh.IsUseVirtualMesh(MeshIndex) //(Int32 virtualMeshIndex)
		        return isUseVirtualMesh
		    endif
            
		    ulong local8 = 0
		    return local8
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshDeformer
	System.Boolean IsActiveMesh()
		MagicaCloth.RuntimeStatus status = this.status

		if (status.init != False)

		    if (status.initError == False)

		        MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		        MagicaCloth.PhysicsManagerMeshData mesh = instance.Mesh
		        System.Int32 MeshIndex = this.<MeshIndex>k__BackingField

		        System.Boolean isActiveVirtualMesh = mesh.IsActiveVirtualMesh(MeshIndex) //(Int32 virtualMeshIndex)
		        return isActiveVirtualMesh
		    endif
            
		    ulong local8 = 0
		    return local8
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshDeformer
	System.Void AddUseMesh(System.Object parent)
		MagicaCloth.RuntimeStatus status = this.status

		if (status.init != False)

		    if (status.initError == False)

		        MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		        MagicaCloth.PhysicsManagerMeshData mesh = instance.Mesh
		        System.Int32 MeshIndex = this.<MeshIndex>k__BackingField

		        mesh.AddUseVirtualMesh(MeshIndex) //(Int32 virtualMeshIndex)
		        System.Collections.Generic.List`1<MagicaCloth.MagicaRenderDeformer> renderDeformerList = this.renderDeformerList
		        ulong local9 = 0
		        System.Int32 32 = 32

		        while (local9 < )
		            ulong local10 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items = renderDeformerList._items
		             local12 = _items[]

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]
		            System.Collections.Generic.List`1<MagicaCloth.MagicaRenderDeformer> renderDeformerList2 = this.renderDeformerList
		            local9 += 1
		             += 8
		        endwhile
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshDeformer
	System.Void RemoveUseMesh(System.Object parent)
		MagicaCloth.RuntimeStatus status = this.status

		if (status.init != False)

		    if (status.initError == False)

		        MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		        MagicaCloth.PhysicsManagerMeshData mesh = instance.Mesh
		        System.Int32 MeshIndex = this.<MeshIndex>k__BackingField

		        mesh.RemoveUseVirtualMesh(MeshIndex) //(Int32 virtualMeshIndex)
		        System.Collections.Generic.List`1<MagicaCloth.MagicaRenderDeformer> renderDeformerList = this.renderDeformerList
		        ulong local9 = 0
		        System.Int32 32 = 32

		        while (local9 < )
		            ulong local10 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items = renderDeformerList._items
		             local12 = _items[]

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]
		            System.Collections.Generic.List`1<MagicaCloth.MagicaRenderDeformer> renderDeformerList2 = this.renderDeformerList
		            local9 += 1
		             += 8
		        endwhile
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshDeformer
	System.Boolean AddUseVertex(System.Int32 vindex, System.Boolean fix)
		MagicaCloth.RuntimeStatus status = this.status

		if (status.init != False)

		    if (status.initError == False)

		        MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		        MagicaCloth.PhysicsManagerMeshData mesh = instance.Mesh
		        System.Int32 MeshIndex = this.<MeshIndex>k__BackingField

		        System.Boolean boolean = mesh.AddUseVirtualVertex(MeshIndex, vindex, fix) //(Int32 virtualMeshIndex, Int32 vindex, Boolean fix)
		        return boolean
		    endif
            
		    ulong local10 = 0
		    return local10
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshDeformer
	System.Boolean RemoveUseVertex(System.Int32 vindex, System.Boolean fix)
		MagicaCloth.RuntimeStatus status = this.status

		if (status.init != False)

		    if (status.initError == False)

		        MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		        MagicaCloth.PhysicsManagerMeshData mesh = instance.Mesh
		        System.Int32 MeshIndex = this.<MeshIndex>k__BackingField

		        System.Boolean boolean = mesh.RemoveUseVirtualVertex(MeshIndex, vindex, fix) //(Int32 virtualMeshIndex, Int32 vindex, Boolean fix)
		        return boolean
		    endif
            
		    ulong local10 = 0
		    return local10
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshDeformer
	System.Void ResetFuturePrediction()
		ulong local1 = 0

		this.Finish(local1) //(Int32 bufferIndex)

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerMeshData mesh = instance.Mesh
		System.Int32 MeshIndex = this.<MeshIndex>k__BackingField

		mesh.ResetFuturePredictionVirtualMeshBone(MeshIndex) //(Int32 virtualMeshIndex)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshDeformer
	System.Void ChangeUseUnityPhysics(System.Boolean sw)
		MagicaCloth.RuntimeStatus status = this.status

		if (status.init != False)

		    if (status.initError == False)

		        MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		        MagicaCloth.PhysicsManagerMeshData mesh = instance.Mesh
		        System.Int32 MeshIndex = this.<MeshIndex>k__BackingField

		        mesh.ChangeVirtualMeshUseUnityPhysics(MeshIndex, sw) //(Int32 virtualMeshIndex, Boolean sw)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshDeformer
	System.Void ChangeCalculation(System.Boolean sw)
		MagicaCloth.RuntimeStatus status = this.status

		if (status.init != False)

		    if (status.initError == False)

		        MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		        MagicaCloth.PhysicsManagerMeshData mesh = instance.Mesh
		        System.Int32 MeshIndex = this.<MeshIndex>k__BackingField

		        mesh.SetVirtualMeshFlag(MeshIndex, 32, sw) //(Int32 virtualMeshIndex, UInt32 flag, Boolean sw)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshDeformer
	System.Int32 GetEditorPositionNormalTangent(System.Collections.Generic.List`1<UnityEngine.Vector3>& wposList, System.Collections.Generic.List`1<UnityEngine.Vector3>& wnorList, System.Collections.Generic.List`1<UnityEngine.Vector3>& wtanList)
		System.Collections.Generic.List`1<UnityEngine.Vector3> list = new System.Collections.Generic.List`1<UnityEngine.Vector3>()

		list..ctor()
		wposList._items = list
		System.Collections.Generic.List`1<UnityEngine.Vector3> list2 = new System.Collections.Generic.List`1<UnityEngine.Vector3>()

		list2..ctor()
		wnorList._items = list2
		System.Collections.Generic.List`1<UnityEngine.Vector3> list3 = new System.Collections.Generic.List`1<UnityEngine.Vector3>()

		list3..ctor()
		wtanList._items = list3
		ulong local7 = 0

		System.Boolean isPlaying = UnityEngine.Application.isPlaying

		if (isPlaying == False)

		    MagicaCloth.MeshData meshData = this.MeshData
		    ulong local11 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(meshData, local11) //(Object x, Object y)

		    if (boolean != False)
                goto INSN_181A911B2
            endif
		    UnityEngine.GameObject targetObject = this.targetObject
		    ulong local15 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(targetObject, local15) //(Object x, Object y)

		    if (boolean2 != False)
                goto INSN_181A911B2
            endif
		    System.Collections.Generic.List`1<UnityEngine.Transform> boneList = this.boneList

		    if ( == 0)
                goto INSN_181A911B2
            endif

		    MagicaCloth.MeshData meshData2 = this.MeshData
		    System.Collections.Generic.List`1<UnityEngine.Transform> boneList2 = this.boneList

		    System.Boolean boolean3 = MagicaCloth.MeshUtility.CalcMeshWorldPositionNormalTangent(meshData2, boneList2, wposList, wnorList, wtanList) //(MeshData meshData, List`1 boneList, List`1& wposList, List`1& wnorList, List`1& wtanList)

		    MagicaCloth.MeshData meshData3 = this.MeshData
		else

		    System.Boolean isMeshUse = this.IsMeshUse()

		    if (isMeshUse != False)
		        System.Int32 VertexCount = this.<VertexCount>k__BackingField
		        UnityEngine.Vector3[] local26 = new UnityEngine.Vector3[VertexCount]
		        System.Int32 VertexCount2 = this.<VertexCount>k__BackingField
		        UnityEngine.Vector3[] local28 = new UnityEngine.Vector3[VertexCount2]
		        System.Int32 VertexCount3 = this.<VertexCount>k__BackingField
		        UnityEngine.Vector3[] local30 = new UnityEngine.Vector3[VertexCount3]

		        MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		        MagicaCloth.PhysicsManagerMeshData mesh = instance.Mesh
		        System.Int32 MeshIndex = this.<MeshIndex>k__BackingField

		        mesh.CopyToVirtualMeshWorldData(MeshIndex, local26, local28, local30) //(Int32 virtualMeshIndex, Vector3[] vertices, Vector3[] normals, Vector3[] tangents)
		        System.Collections.Generic.List`1<UnityEngine.Vector3> list4 = new System.Collections.Generic.List`1<UnityEngine.Vector3>()

		        list4..ctor(local26) //(IEnumerable`1 collection)
		        wposList._items = list4
		        System.Collections.Generic.List`1<UnityEngine.Vector3> list5 = new System.Collections.Generic.List`1<UnityEngine.Vector3>()

		        list5..ctor(local28) //(IEnumerable`1 collection)
		        wnorList._items = list5
		        System.Collections.Generic.List`1<UnityEngine.Vector3> list6 = new System.Collections.Generic.List`1<UnityEngine.Vector3>()

		        list6..ctor(local30) //(IEnumerable`1 collection)
		        wtanList._items = list6
		    else
		        ulong local40 = 0
		    endif
            
		    return local40
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshDeformer
	System.Collections.Generic.List`1<System.Int32> GetEditorTriangleList()

		MagicaCloth.MeshData meshData = this.MeshData
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(meshData, local3) //(Object x, Object y)

		if (boolean != False)

		    MagicaCloth.MeshData meshData2 = this.MeshData

		    if (meshData2.triangleList != 0)

		        MagicaCloth.MeshData meshData3 = this.MeshData
		        System.Int32[] triangleList = meshData3.triangleList
		        System.Collections.Generic.List`1<System.Int32> list = new System.Collections.Generic.List`1<System.Int32>()

		        list..ctor(triangleList) //(IEnumerable`1 collection)
		        return list
		    endif
            
		    ulong local9 = 0
		    return local9
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshDeformer
	System.Collections.Generic.List`1<System.Int32> GetEditorLineList()

		MagicaCloth.MeshData meshData = this.MeshData
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(meshData, local3) //(Object x, Object y)

		if (boolean != False)

		    MagicaCloth.MeshData meshData2 = this.MeshData

		    if (meshData2.lineList != 0)

		        MagicaCloth.MeshData meshData3 = this.MeshData
		        System.Int32[] lineList = meshData3.lineList
		        System.Collections.Generic.List`1<System.Int32> list = new System.Collections.Generic.List`1<System.Int32>()

		        list..ctor(lineList) //(IEnumerable`1 collection)
		        return list
		    endif
            
		    ulong local9 = 0
		    return local9
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshDeformer
	System.Int32 GetVersion()
		return 1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshDeformer
	System.Void CreateVerifyData()

		if (constant1 == 0)
		endif
        
		ulong local2 = 0
		ulong local3 = 0

		base.CreateVerifyData()
		System.Collections.Generic.List`1<System.Int32> renderDeformerHashList = this.renderDeformerHashList

		renderDeformerHashList.Clear()
		this.renderDeformerVersion = local3
		System.Collections.Generic.List`1<MagicaCloth.MagicaRenderDeformer> renderDeformerList = this.renderDeformerList

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_181A909D0
        endif
		System.Collections.Generic.List`1<System.Int32> renderDeformerHashList2 = this.renderDeformerHashList
		  = local2.

		renderDeformerHashList2.Add()
		  = local2.
		this.renderDeformerVersion = boolean

		INSN_181A909D0:

		.Dispose()

		if (local11 != 0)
            goto INSN_181A90A17
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181A90A17:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshDeformer
	MagicaCloth.Define/Error VerifyData()
		ulong local2 = 0
		ulong local3 = 0

		MagicaCloth.Define/Error error = base.VerifyData()

		if (error == 0)
		    System.Collections.Generic.List`1<MagicaCloth.MagicaRenderDeformer> renderDeformerList = this.renderDeformerList

		    if ( == local3)
                goto INSN_181A9335B
            endif

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)
		        ulong local11 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Equality(local2, local11) //(Object x, Object y)

		        if (boolean2 == False)

		            [instruction error - managed method being called is null]

		            if (constant33 != 0)
		                local3 += 1
		            else
		                local3 += 1
		            else
		                local3 += 1
		                ulong local18 = 0
		            endif
                    

		            .Dispose()

		            if (constant36 != 0)
                        goto INSN_181A93371
                    endif

		            if (local3 == 0)
                        goto INSN_181A93119
                    endif
		            System.Int32 -1 = 4294967295

		            if (constant38 == 352)
                        goto INSN_181A932F7
                    endif

		            INSN_181A93119:

		            if ( != -1)
                        goto INSN_181A931D8
                    endif
		            local18 += 1
		        endwhile
                
		        goto INSN_181A931DF
                
		    endif
            
		    return error

		    INSN_181A931D8:

		    INSN_181A931DF:
		    System.Collections.Generic.List`1<UnityEngine.Transform> boneList = this.boneList

		    if ( == 0)
                goto INSN_181A93347
            endif

		    System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		    System.Boolean boolean3 = .MoveNext()

		    if (boolean3 == False)
                goto INSN_181A9329B
            endif
		    ulong local25 = 0

		    System.Boolean boolean4 = UnityEngine.Object.op_Equality(local2, local25) //(Object x, Object y)

		    if (boolean4 == False)
                goto INSN_181A93230
            endif
		    local3 += 1

		    INSN_181A9329B:
		    local3 += 1

		    .Dispose()

		    if (constant74 != 0)
                goto INSN_181A93394
            endif

		    if (local3 == 0)
                goto INSN_181A93303
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 352)
                goto INSN_181A93303
            endif

		    INSN_181A932F7:

		    INSN_181A93303:
		      = local27.
		      = local27.

		    System.Int32 childCount = local27.ChildCount

		    INSN_181A93347:

		    INSN_181A9335B:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_181A93371:

		    INSN_181A93394:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshDeformer
	System.String GetInformation()
		ulong local1 = 0

		MagicaCloth.StaticStringBuilder.Clear()

		MagicaCloth.Define/Error error = this.VerifyData()
		System.Int32 local3 = error.value__

		if (error != 0)
		    System.Object[] local4 = new System.Object[1]

		    if (local3 != 100)

		        if ("This mesh data is Invalid!" != 0)

		            if (local4 == 0)
                        goto INSN_181A91BEB
                    endif
		        endif
                
		        local4[0] = "This mesh data is Invalid!"

		        System.Text.StringBuilder stringBuilder = MagicaCloth.StaticStringBuilder.AppendLine(local4) //(Object[] args)
		        ulong local7 = 0

		        System.Boolean isPlaying = UnityEngine.Application.isPlaying

		        if (isPlaying != False)
                    goto INSN_181A914EE
                endif
		        System.Object[] local9 = new System.Object[1]

		        if ("Please recreate the mesh data." == 0)
                    goto INSN_181A914E2
                endif

		        if ("Please recreate the mesh data." == 0)
                    goto INSN_181A91C0B
                endif

		        INSN_181A914E2:

		        INSN_181A914EE:
		          = new [0]

		        if ("Execution stopped." == 0)
                    goto INSN_181A9152A
                endif

		        if ("Execution stopped." == 0)
                    goto INSN_181A91C2B
                endif

		        INSN_181A9152A:

		        System.Text.StringBuilder stringBuilder2 = MagicaCloth.StaticStringBuilder.AppendLine()
		        System.Object[] local12 = new System.Object[1]

		        System.String errorMessage = MagicaCloth.Define.GetErrorMessage()

		        if (errorMessage == 0)
                    goto INSN_181A915B1
                endif

		        if (errorMessage == 0)
                    goto INSN_181A91C4B
                endif

		        INSN_181A915B1:
		        local12[0] = errorMessage
		    else
		        System.Int32 100 = 100

		        System.String errorMessage2 = MagicaCloth.Define.GetErrorMessage(100) //(Error err)

		        if (errorMessage2 != 0)

		            if (errorMessage2 == 0)
                        goto INSN_181A91C6B
                    endif
		        endif
                
		    endif
            
		    System.Object[] local17 = new System.Object[2]

		    if ("Active: " == 0)
                goto INSN_181A91675
            endif

		    if ("Active: " == 0)
                goto INSN_181A91C91
            endif

		    INSN_181A91675:
		    local17[0] = "Active: "
		    MagicaCloth.RuntimeStatus status = this.status

		    if (status.isActive != False)
                goto INSN_181A916A5
            endif

		    INSN_181A916A5:
		    System.Boolean local20 =  == 0

		    if (local20 == False)
                goto INSN_181A916E1
            endif

		    if (local20 == False)
                goto INSN_181A91CB1
            endif

		    INSN_181A916E1:
		    local17[1] = local20

		    System.Text.StringBuilder stringBuilder3 = MagicaCloth.StaticStringBuilder.AppendLine(local17) //(Object[] args)
		    System.Object[] local23 = new System.Object[1]
		    MagicaCloth.CoreComponent parent = this.parent
		    System.Boolean IsVisible = parent.<IsVisible>k__BackingField

		    System.String string = System.String.Format("Visible: {0}", parent) //(String format, Object arg0)

		    if (string == 0)
                goto INSN_181A91797
            endif

		    if (string == 0)
                goto INSN_181A91CD1
            endif

		    INSN_181A91797:
		    local23[0] = string

		    System.Text.StringBuilder stringBuilder4 = MagicaCloth.StaticStringBuilder.AppendLine(local23) //(Object[] args)
		    System.Object[] local30 = new System.Object[1]
		    MagicaCloth.CoreComponent parent2 = this.parent

		    System.Boolean isCalculate = parent2.IsCalculate

		    System.String string2 = System.String.Format("Calculation:{0}", isCalculate) //(String format, Object arg0)

		    if (string2 == 0)
                goto INSN_181A91832
            endif

		    if (string2 == 0)
                goto INSN_181A91CF1
            endif

		    INSN_181A91832:
		    local30[0] = string2

		    System.Text.StringBuilder stringBuilder5 = MagicaCloth.StaticStringBuilder.AppendLine(local30) //(Object[] args)
		    System.Object[] local38 = new System.Object[2]

		    if ("Vertex: " == 0)
                goto INSN_181A9189D
            endif

		    if ("Vertex: " == 0)
                goto INSN_181A91D11
            endif

		    INSN_181A9189D:
		    local38[0] = "Vertex: "

		    MagicaCloth.MeshData meshData = this.MeshData
		    System.Int32 vertexCount = meshData.vertexCount

		    if (vertexCount == 0)
                goto INSN_181A9190A
            endif

		    if (vertexCount == 0)
                goto INSN_181A91D31
            endif

		    INSN_181A9190A:
		    local38[1] = vertexCount

		    System.Text.StringBuilder stringBuilder6 = MagicaCloth.StaticStringBuilder.AppendLine(local38) //(Object[] args)
		    System.Object[] local43 = new System.Object[2]

		    if ("Line: " == 0)
                goto INSN_181A91975
            endif

		    if ("Line: " == 0)
                goto INSN_181A91D51
            endif

		    INSN_181A91975:
		    local43[0] = "Line: "

		    MagicaCloth.MeshData meshData2 = this.MeshData
		    System.Int32 lineCount = meshData2.lineCount
		    vertexCount = lineCount

		    if (lineCount == 0)
                goto INSN_181A919E2
            endif

		    if (lineCount == 0)
                goto INSN_181A91D71
            endif

		    INSN_181A919E2:
		    local43[1] = vertexCount

		    System.Text.StringBuilder stringBuilder7 = MagicaCloth.StaticStringBuilder.AppendLine(local43) //(Object[] args)
		    System.Object[] local48 = new System.Object[2]

		    if ("Triangle: " == 0)
                goto INSN_181A91A4D
            endif

		    if ("Triangle: " == 0)
                goto INSN_181A91D91
            endif

		    INSN_181A91A4D:
		    local48[0] = "Triangle: "

		    MagicaCloth.MeshData meshData3 = this.MeshData
		    System.Int32 triangleCount = meshData3.triangleCount
		    vertexCount = triangleCount

		    if (triangleCount == 0)
                goto INSN_181A91ABA
            endif

		    if (triangleCount == 0)
                goto INSN_181A91DB1
            endif

		    INSN_181A91ABA:
		    local48[1] = vertexCount

		    System.Text.StringBuilder stringBuilder8 = MagicaCloth.StaticStringBuilder.AppendLine(local48) //(Object[] args)
		    System.Object[] local53 = new System.Object[2]

		    if ("Bone: " == 0)
                goto INSN_181A91B25
            endif

		    if ("Bone: " == 0)
                goto INSN_181A91DD1
            endif

		    INSN_181A91B25:
		    local53[0] = "Bone: "

		    MagicaCloth.MeshData meshData4 = this.MeshData
		    System.Int32 boneCount = meshData4.boneCount
		    vertexCount = boneCount

		    if (boneCount == 0)
                goto INSN_181A91B92
            endif

		    if (boneCount == 0)
                goto INSN_181A91DF1
            endif

		    INSN_181A91B92:
		    local53[1] = vertexCount
		endif
        

		System.Text.StringBuilder stringBuilder9 = MagicaCloth.StaticStringBuilder.Append(local53) //(Object[] args)
		ulong local58 = 0

		System.String string3 = MagicaCloth.StaticStringBuilder.ToString()
		return string3
		throw new System.NullReferenceException()

		INSN_181A91BEB:

		INSN_181A91C0B:

		INSN_181A91C2B:

		INSN_181A91C4B:

		INSN_181A91C6B:

		INSN_181A91C91:

		INSN_181A91CB1:

		INSN_181A91CD1:

		INSN_181A91CF1:

		INSN_181A91D11:

		INSN_181A91D31:

		INSN_181A91D51:

		INSN_181A91D71:

		INSN_181A91D91:

		INSN_181A91DB1:

		INSN_181A91DD1:

		INSN_181A91DF1:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshDeformer
	System.Void .ctor()
		System.Collections.Generic.List`1<MagicaCloth.MagicaRenderDeformer> list = new System.Collections.Generic.List`1<MagicaCloth.MagicaRenderDeformer>()

		list..ctor()
		this.renderDeformerList = list
		System.Collections.Generic.List`1<System.Int32> list2 = new System.Collections.Generic.List`1<System.Int32>()

		list2..ctor()
		this.renderDeformerHashList = list2
		this.mergeVertexDistance = 0.001
		this.sameSurfaceAngle = 80
		this.useSkinning = True
		this.maxWeightCount = 3
		this.weightPow = 3
		System.Collections.Generic.List`1<UnityEngine.Transform> list3 = new System.Collections.Generic.List`1<UnityEngine.Transform>()

		list3..ctor()
		this.boneList = list3
		System.Collections.Generic.List`1<System.Int32> list4 = new System.Collections.Generic.List`1<System.Int32>()

		list4..ctor()
		this.sharedChildMeshIndexList = list4

		base..ctor()
		return


