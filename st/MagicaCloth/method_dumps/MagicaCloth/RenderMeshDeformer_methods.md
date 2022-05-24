Type: RenderMeshDeformer


	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshDeformer
	System.Boolean get_IsChangePosition()
		System.Boolean IsChangePosition = this.<IsChangePosition>k__BackingField
		return IsChangePosition



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshDeformer
	System.Void set_IsChangePosition(System.Boolean value)
		this.<IsChangePosition>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshDeformer
	System.Boolean get_IsChangeNormalTangent()
		System.Boolean IsChangeNormalTangent = this.<IsChangeNormalTangent>k__BackingField
		return IsChangeNormalTangent



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshDeformer
	System.Void set_IsChangeNormalTangent(System.Boolean value)
		this.<IsChangeNormalTangent>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshDeformer
	System.Boolean get_IsChangeBoneWeights()
		System.Boolean IsChangeBoneWeights = this.<IsChangeBoneWeights>k__BackingField
		return IsChangeBoneWeights



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshDeformer
	System.Void set_IsChangeBoneWeights(System.Boolean value)
		this.<IsChangeBoneWeights>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshDeformer
	System.Boolean get_IsWriteSkip()
		System.Boolean IsWriteSkip = this.<IsWriteSkip>k__BackingField
		return IsWriteSkip



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshDeformer
	System.Void set_IsWriteSkip(System.Boolean value)
		this.<IsWriteSkip>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshDeformer
	System.Int32 GetDataHash()

		System.Int32 dataHash = base.GetDataHash()
		UnityEngine.Mesh sharedMesh = this.sharedMesh

		System.Int32 dataHash2 = MagicaCloth.DataHashExtensions.GetDataHash(sharedMesh) //(Object data)
		dataHash += dataHash2
		System.Int32 meshOptimize = this.meshOptimize

		if (meshOptimize != 0)

		    System.Int32 dataHash3 = MagicaCloth.DataHashExtensions.GetDataHash(meshOptimize) //(Object data)
		    dataHash3 += dataHash
		    return dataHash3
		endif
        
		meshOptimize = dataHash
		return meshOptimize



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshDeformer
	UnityEngine.Mesh get_SharedMesh()
		UnityEngine.Mesh sharedMesh = this.sharedMesh
		return sharedMesh



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshDeformer
	System.Void OnValidate()
		ulong local1 = 0

		System.Boolean isPlaying = UnityEngine.Application.isPlaying

		if (isPlaying != False)
		    MagicaCloth.RuntimeStatus status = this.status

		    if (status.isActive != False)

		        if (status.dispose == False)

		            this.SetRecalculateNormalAndTangentMode()
		            return
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshDeformer
	System.Void OnInit()

		base.OnInit()
		MagicaCloth.RuntimeStatus status = this.status

		if (status.init != False)

		    if (status.initError == False)
		    endif
            
		    UnityEngine.GameObject targetObject = this.targetObject
		    ulong local5 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(targetObject, local5) //(Object x, Object y)

		    if (boolean != False)
                goto INSN_181A82542
            endif
		    UnityEngine.GameObject targetObject2 = this.targetObject

		    UnityEngine.Renderer component = targetObject2.GetComponent<UnityEngine.Renderer>()
		    this.renderer = component
		    UnityEngine.Renderer renderer = this.renderer
		    ulong local11 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(renderer, local11) //(Object x, Object y)

		    if (boolean2 != False)
                goto INSN_181A82542
            endif

		    MagicaCloth.MeshData meshData = this.MeshData

		    MagicaCloth.Define/Error error = meshData.VerifyData()

		    if (error != 0)
                goto INSN_181A82542
            endif

		    MagicaCloth.MeshData meshData2 = this.MeshData
		    System.Int32 vertexCount = meshData2.vertexCount
		    this.<VertexCount>k__BackingField = vertexCount

		    MagicaCloth.MeshData meshData3 = this.MeshData
		    System.Int32 triangleCount = meshData3.triangleCount
		    this.<TriangleCount>k__BackingField = triangleCount

		    if (triangleCount == 0)
		        UnityEngine.Mesh sharedMesh = this.sharedMesh

		        UnityEngine.Mesh mesh = UnityEngine.Object.Instantiate<UnityEngine.Mesh>(sharedMesh) //(T original)
		        this.mesh = mesh

		        .MarkDynamic()
		        UnityEngine.GameObject targetObject3 = this.targetObject

		        UnityEngine.MeshFilter component2 = targetObject3.GetComponent<UnityEngine.MeshFilter>()
		        this.meshFilter = component2

		        System.Boolean boolean3 = UnityEngine.Object.op_Implicit()

		        UnityEngine.Debug.Assert(boolean3) //(Boolean condition)
		    else
		        this.skinMeshRenderer = triangleCount
		        UnityEngine.Mesh sharedMesh2 = this.sharedMesh

		        UnityEngine.Mesh mesh2 = UnityEngine.Object.Instantiate<UnityEngine.Mesh>(sharedMesh2) //(T original)
		        this.mesh = mesh2

		        .MarkDynamic()

		        UnityEngine.Transform[] bones = triangleCount.bones
		        this.originalBones = bones
		        UnityEngine.Transform[] originalBones = this.originalBones
		        System.Collections.Generic.List`1<UnityEngine.Transform> list = new System.Collections.Generic.List`1<UnityEngine.Transform>()

		        list..ctor(originalBones) //(IEnumerable`1 collection)
		        UnityEngine.Renderer renderer2 = this.renderer

		        UnityEngine.Transform transform = renderer2.transform

		        list.Add(transform) //(T item)

		        UnityEngine.Transform[] transformArray = list.ToArray()
		        this.boneList = transformArray
		        UnityEngine.Mesh sharedMesh3 = this.sharedMesh

		        UnityEngine.Matrix4x4[] bindposes = sharedMesh3.bindposes
		        System.Collections.Generic.List`1<UnityEngine.Matrix4x4> list2 = new System.Collections.Generic.List`1<UnityEngine.Matrix4x4>()

		        list2..ctor(bindposes) //(IEnumerable`1 collection)

		        UnityEngine.Matrix4x4 identity = UnityEngine.Matrix4x4.identity
		        System.Single single = identity.m01
		        System.Single single2 = identity.m02
		        System.Single single3 = identity.m03

		        list2.Add()

		        UnityEngine.Matrix4x4[] matrix4x4Array = list2.ToArray()

		        bindposes.bindposes = matrix4x4Array
		    endif
            
		    UnityEngine.Mesh sharedMesh4 = this.sharedMesh
		    this.oldUse = False

		    System.Int32 instanceID = sharedMesh4.GetInstanceID()

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerMeshData mesh3 = instance.Mesh

		    System.Boolean isEmptySharedRenderMesh = mesh3.IsEmptySharedRenderMesh(instanceID) //(Int32 uid)

		    MagicaCloth.MagicaPhysicsManager instance2 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerMeshData mesh4 = instance2.Mesh

		    MagicaCloth.MeshData meshData4 = this.MeshData

		    MagicaCloth.MeshData meshData5 = this.MeshData
		    System.Single single4 = meshData5.baseScale.z

		    MagicaCloth.MeshData meshData6 = this.MeshData
		    System.Int32 vertexCount2 = meshData6.vertexCount

		    System.Boolean isSkinning = base.IsSkinning

		    if (isSkinning == False)
                goto INSN_181A8233B
            endif
		    UnityEngine.Transform[] boneList = this.boneList
		    System.Int32 length = boneList.Length

		    INSN_181A8233B:
		    ulong local73 = 0

		    System.Boolean isSkinning2 = base.IsSkinning

		    if (isSkinning2 == False)
                goto INSN_181A82373
            endif
		    UnityEngine.Mesh sharedMesh5 = this.sharedMesh

		    Unity.Collections.NativeArray`1<UnityEngine.BoneWeight1> allBoneWeights = .GetAllBoneWeights()

		    INSN_181A82373:
		    ulong local79 = 0

		    System.Int32 int32 = mesh4.AddRenderMesh()
		    this.<MeshIndex>k__BackingField = int32

		    if ( == 0)
                goto INSN_181A824C1
            endif

		    MagicaCloth.MagicaPhysicsManager instance3 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerMeshData mesh5 = instance3.Mesh

		    System.Boolean isSkinning3 = base.IsSkinning
		    local64 = isSkinning3

		    UnityEngine.Vector3[] vertices = this.vertices

		    UnityEngine.Vector3[] normals = this.normals

		    UnityEngine.Vector4[] tangents = this.tangents
		    UnityEngine.Mesh sharedMesh6 = this.sharedMesh

		    Unity.Collections.NativeArray`1<System.Byte> bonesPerVertex = .GetBonesPerVertex()
		    UnityEngine.Mesh sharedMesh7 = this.sharedMesh

		    Unity.Collections.NativeArray`1<UnityEngine.BoneWeight1> allBoneWeights2 = .GetAllBoneWeights()

		    mesh5.SetRenderSharedMeshData()

		    INSN_181A824C1:

		    MagicaCloth.MagicaPhysicsManager instance4 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerMeshData mesh6 = instance4.Mesh
		    System.Int32 MeshIndex = this.<MeshIndex>k__BackingField

		    mesh6.UpdateMeshState(MeshIndex) //(Int32 renderMeshIndex)

		    this.SetRecalculateNormalAndTangentMode()
		endif
        
		return

		INSN_181A82542:
		MagicaCloth.RuntimeStatus status2 = this.status
		status2.initError = True
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshDeformer
	System.Void OnActive()

		base..ctor()
		MagicaCloth.RuntimeStatus status = this.status

		if (status.init != False)

		    if (status.initError == False)

		        MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		        MagicaCloth.PhysicsManagerMeshData mesh = instance.Mesh
		        System.Int32 MeshIndex = this.<MeshIndex>k__BackingField

		        mesh.SetRenderMeshActive(MeshIndex, True) //(Int32 renderMeshIndex, Boolean sw)

		        MagicaCloth.MagicaPhysicsManager instance2 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		        MagicaCloth.PhysicsManagerMeshData mesh2 = instance2.Mesh
		        UnityEngine.GameObject targetObject = this.targetObject
		        System.Int32 MeshIndex2 = this.<MeshIndex>k__BackingField

		        UnityEngine.Transform transform = targetObject.transform

		        mesh2.AddRenderMeshBone(MeshIndex2, transform) //(Int32 renderMeshIndex, Transform rendererTransform)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshDeformer
	System.Void OnInactive()

		base..ctor()
		MagicaCloth.RuntimeStatus status = this.status

		if (status.init != False)

		    if (status.initError == False)

		        System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		        if (isInstance != False)

		            MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		            MagicaCloth.PhysicsManagerMeshData mesh = instance.Mesh
		            System.Int32 MeshIndex = this.<MeshIndex>k__BackingField

		            mesh.RemoveRenderMeshBone(MeshIndex) //(Int32 renderMeshIndex)

		            MagicaCloth.MagicaPhysicsManager instance2 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		            MagicaCloth.PhysicsManagerMeshData mesh2 = instance2.Mesh
		            System.Int32 MeshIndex2 = this.<MeshIndex>k__BackingField
		            ulong local14 = 0

		            mesh2.SetRenderMeshActive(MeshIndex2, local14) //(Int32 renderMeshIndex, Boolean sw)
		            return
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshDeformer
	System.Void Dispose()

		System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		if (isInstance != False)

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerMeshData mesh = instance.Mesh
		    System.Int32 MeshIndex = this.<MeshIndex>k__BackingField

		    mesh.RemoveRenderMesh(MeshIndex) //(Int32 renderMeshIndex)
		endif
        

		base.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshDeformer
	System.Void SetRecalculateNormalAndTangentMode()
		MagicaCloth.RenderMeshDeformer/RecalculateMode normalAndTangentUpdateMode = this.normalAndTangentUpdateMode
		ulong local3 = 0

		if (normalAndTangentUpdateMode != 1)

		    if (normalAndTangentUpdateMode == 2)
		    else
		    endif
            

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerMeshData mesh = instance.Mesh
		    System.Int32 MeshIndex = this.<MeshIndex>k__BackingField

		    mesh.SetRenderMeshFlag(MeshIndex, 8, True) //(Int32 renderMeshIndex, UInt32 flag, Boolean sw)

		    MagicaCloth.MagicaPhysicsManager instance2 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerMeshData mesh2 = instance2.Mesh
		    System.Int32 MeshIndex2 = this.<MeshIndex>k__BackingField

		    mesh2.SetRenderMeshFlag(MeshIndex2, 16, local3) //(Int32 renderMeshIndex, UInt32 flag, Boolean sw)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshDeformer
	System.Void ChangeUseUnityPhysics(System.Boolean sw)
		MagicaCloth.RuntimeStatus status = this.status

		if (status.init != False)

		    if (status.initError == False)

		        MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		        MagicaCloth.PhysicsManagerMeshData mesh = instance.Mesh
		        System.Int32 MeshIndex = this.<MeshIndex>k__BackingField

		        mesh.ChangeRenderMeshUseUnityPhysics(MeshIndex, sw) //(Int32 renderMeshIndex, Boolean sw)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshDeformer
	System.Void ChangeCalculation(System.Boolean sw)
		MagicaCloth.RuntimeStatus status = this.status

		if (status.init != False)

		    if (status.initError == False)

		        MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		        MagicaCloth.PhysicsManagerMeshData mesh = instance.Mesh
		        System.Int32 MeshIndex = this.<MeshIndex>k__BackingField

		        mesh.SetRenderMeshFlag(MeshIndex, 32, sw) //(Int32 renderMeshIndex, UInt32 flag, Boolean sw)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshDeformer
	System.Boolean IsMeshUse()
		MagicaCloth.RuntimeStatus status = this.status

		if (status.init != False)

		    if (status.initError == False)

		        MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		        MagicaCloth.PhysicsManagerMeshData mesh = instance.Mesh
		        System.Int32 MeshIndex = this.<MeshIndex>k__BackingField

		        System.Boolean isUseRenderMesh = mesh.IsUseRenderMesh(MeshIndex) //(Int32 renderMeshIndex)
		        return isUseRenderMesh
		    endif
            
		    ulong local8 = 0
		    return local8
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshDeformer
	System.Boolean IsActiveMesh()
		MagicaCloth.RuntimeStatus status = this.status

		if (status.init != False)

		    if (status.initError == False)

		        MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		        MagicaCloth.PhysicsManagerMeshData mesh = instance.Mesh
		        System.Int32 MeshIndex = this.<MeshIndex>k__BackingField

		        System.Boolean isActiveRenderMesh = mesh.IsActiveRenderMesh(MeshIndex) //(Int32 renderMeshIndex)
		        return isActiveRenderMesh
		    endif
            
		    ulong local8 = 0
		    return local8
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshDeformer
	System.Void AddUseMesh(System.Object parent)

		if (parent == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        
		System.Boolean local5 = parent != 0

		UnityEngine.Debug.Assert(local5) //(Boolean condition)
		MagicaCloth.RuntimeStatus status = this.status

		if (status.init == False)
            goto INSN_181A801E1
        endif

		if (status.initError != False)
            goto INSN_181A801E1
        endif

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerMeshData mesh = instance.Mesh
		System.Int32 MeshIndex = this.<MeshIndex>k__BackingField

		mesh.AddUseRenderMesh(MeshIndex) //(Int32 renderMeshIndex)
		this.<IsChangePosition>k__BackingField = True
		this.<IsChangeBoneWeights>k__BackingField = True
		  = parent.

		MagicaCloth.MagicaPhysicsManager instance2 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerMeshData mesh2 = instance2.Mesh
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList = mesh2.virtualMeshInfoList

		MagicaCloth.MagicaPhysicsManager item = instance2.Item
		System.IntPtr m_CachedPtr = item.m_CachedPtr

		MagicaCloth.MagicaPhysicsManager instance3 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerMeshData mesh3 = instance3.Mesh
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedVirtualMeshInfo> sharedVirtualMeshInfoList = mesh3.sharedVirtualMeshInfoList

		MagicaCloth.MagicaPhysicsManager item2 = instance3.Item

		System.Int32 renderMeshDeformerIndex = parent.GetRenderMeshDeformerIndex(this) //(RenderMeshDeformer deformer)

		MagicaCloth.MagicaPhysicsManager instance4 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance
		ulong local33 = 0

		MagicaCloth.PhysicsManagerMeshData mesh4 = instance4.Mesh
		System.Collections.Generic.Dictionary`2<System.Int64,System.Int32> sharedChildMeshIdToSharedVirtualMeshIndexDict = mesh4.sharedChildMeshIdToSharedVirtualMeshIndexDict

		System.Int32 item3 = sharedChildMeshIdToSharedVirtualMeshIndexDict.Item
		renderMeshDeformerIndex = item3

		MagicaCloth.MagicaPhysicsManager instance5 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerMeshData mesh5 = instance5.Mesh
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedChildMeshInfo> sharedChildMeshInfoList = mesh5.sharedChildMeshInfoList

		MagicaCloth.MagicaPhysicsManager item4 = instance5.Item

		MagicaCloth.MagicaPhysicsManager instance6 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerMeshData mesh6 = instance6.Mesh

		mesh6.LinkRenderMesh()

		INSN_181A801E1:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshDeformer
	System.Void RemoveUseMesh(System.Object parent)

		if (parent == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        
		System.Boolean local5 = parent != 0

		UnityEngine.Debug.Assert(local5) //(Boolean condition)
		MagicaCloth.RuntimeStatus status = this.status

		if (status.init == False)
            goto INSN_181A82911
        endif

		if (status.initError != False)
            goto INSN_181A82911
        endif
		  = parent.

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerMeshData mesh = instance.Mesh
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList = mesh.virtualMeshInfoList

		MagicaCloth.MagicaPhysicsManager item = instance.Item
		System.IntPtr m_CachedPtr = item.m_CachedPtr

		MagicaCloth.MagicaPhysicsManager instance2 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerMeshData mesh2 = instance2.Mesh
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedVirtualMeshInfo> sharedVirtualMeshInfoList = mesh2.sharedVirtualMeshInfoList

		MagicaCloth.MagicaPhysicsManager item2 = instance2.Item

		System.Int32 renderMeshDeformerIndex = parent.GetRenderMeshDeformerIndex(this) //(RenderMeshDeformer deformer)

		MagicaCloth.MagicaPhysicsManager instance3 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance
		ulong local28 = 0

		MagicaCloth.PhysicsManagerMeshData mesh3 = instance3.Mesh
		System.Collections.Generic.Dictionary`2<System.Int64,System.Int32> sharedChildMeshIdToSharedVirtualMeshIndexDict = mesh3.sharedChildMeshIdToSharedVirtualMeshIndexDict

		System.Int32 item3 = sharedChildMeshIdToSharedVirtualMeshIndexDict.Item
		renderMeshDeformerIndex = item3

		MagicaCloth.MagicaPhysicsManager instance4 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerMeshData mesh4 = instance4.Mesh
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedChildMeshInfo> sharedChildMeshInfoList = mesh4.sharedChildMeshInfoList

		MagicaCloth.MagicaPhysicsManager item4 = instance4.Item

		MagicaCloth.MagicaPhysicsManager instance5 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerMeshData mesh5 = instance5.Mesh

		mesh5.UnlinkRenderMesh()

		MagicaCloth.MagicaPhysicsManager instance6 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerMeshData mesh6 = instance6.Mesh
		System.Int32 MeshIndex = this.<MeshIndex>k__BackingField

		mesh6.RemoveUseRenderMesh(MeshIndex) //(Int32 renderMeshIndex)
		this.<IsChangePosition>k__BackingField = True
		this.<IsChangeBoneWeights>k__BackingField = True

		INSN_181A82911:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshDeformer
	System.Boolean get_IsRendererVisible()
		UnityEngine.Renderer renderer = this.renderer

		System.Boolean boolean = UnityEngine.Object.op_Implicit(renderer) //(Object exists)

		if (boolean != False)
		    UnityEngine.Renderer renderer2 = this.renderer

		    System.Boolean isVisible = renderer2.isVisible
		    return isVisible
		endif
        
		ulong local7 = 0
		return local7
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshDeformer
	System.Void Finish(System.Int32 bufferIndex)

		System.Boolean isMeshUse = this.IsMeshUse()
		MagicaCloth.CoreComponent parent = this.parent

		System.Boolean isCalculate = parent.IsCalculate
		ulong local6 = 0

		if (isCalculate == False)
		    MagicaCloth.CoreComponent parent2 = this.parent

		    if (parent2 != 0)
		        //UNKNOWN CLASS OFFSET READ HERE
		        ulong local8 = 0

		        if (parent2 != 0)
		              = parent2.

		            ..ctor(parent2) //(T value)
		        else
		        endif
                

		        if (local6 == 0)
                    goto INSN_181A8050A
                endif

		        if (local6 != 0)
                    goto INSN_181A80501
                endif

		        INSN_181A80501:

		        if (local6 == 10)
                    goto INSN_181A80860
                endif
		    endif
            

		    if (isMeshUse == False)
                goto INSN_181A80580
            endif

		    if (bufferIndex == 1)
                goto INSN_181A8051D
            endif

		    INSN_181A8051D:

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerMeshData mesh = instance.Mesh
		    System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsManagerMeshData/RenderMeshState> renderMeshStateDict = mesh.renderMeshStateDict
		    System.Int32 MeshIndex = this.<MeshIndex>k__BackingField

		    MagicaCloth.PhysicsManagerMeshData/RenderMeshState item = renderMeshStateDict.Item

		    System.Boolean isFlag = item.IsFlag(256) //(UInt32 flag)

		    INSN_181A80580:

		    if (isMeshUse == False)
                goto INSN_181A805A5
            endif

		    if (this.<IsWriteSkip>k__BackingField == local6)
                goto INSN_181A805A5
            endif
		    ulong local20 = 0
		    this.<IsWriteSkip>k__BackingField = local20

		    INSN_181A805A5:

		    if (local20 == this.oldUse)
                goto INSN_181A806AF
            endif
		    UnityEngine.MeshFilter meshFilter = this.meshFilter

		    System.Boolean boolean = UnityEngine.Object.op_Implicit(meshFilter) //(Object exists)

		    if (boolean != False)
                goto INSN_181A8066C
            endif
		    UnityEngine.SkinnedMeshRenderer skinMeshRenderer = this.skinMeshRenderer

		    System.Boolean boolean2 = UnityEngine.Object.op_Implicit(skinMeshRenderer) //(Object exists)

		    if (boolean2 == False)
                goto INSN_181A80693
            endif
		    UnityEngine.SkinnedMeshRenderer skinMeshRenderer2 = this.skinMeshRenderer

		    if (local20 == 0)
                goto INSN_181A8062E
            endif

		    INSN_181A8062E:
		    UnityEngine.Mesh sharedMesh = this.sharedMesh

		    skinMeshRenderer2.sharedMesh = sharedMesh
		    UnityEngine.SkinnedMeshRenderer skinMeshRenderer3 = this.skinMeshRenderer

		    if (local20 == 0)
                goto INSN_181A80655
            endif

		    INSN_181A80655:
		    UnityEngine.Transform[] originalBones = this.originalBones

		    skinMeshRenderer3.bones = originalBones

		    INSN_181A8066C:
		    UnityEngine.MeshFilter meshFilter2 = this.meshFilter

		    if (local20 == 0)
                goto INSN_181A8067E
            endif

		    INSN_181A8067E:
		    UnityEngine.Mesh sharedMesh2 = this.sharedMesh

		    meshFilter2.mesh = sharedMesh2

		    INSN_181A80693:
		    this.oldUse = local20

		    if (local20 == 0)
                goto INSN_181A806B4
            endif
		    this.<IsChangePosition>k__BackingField = True
		    this.<IsChangeBoneWeights>k__BackingField = 1

		    INSN_181A806AF:

		    if (local20 != 0)
                goto INSN_181A806C6
            endif

		    INSN_181A806B4:

		    if (this.<IsChangePosition>k__BackingField != local6)
                goto INSN_181A806C6
            endif

		    INSN_181A806C6:

		    if (1 == isFlag)
                goto INSN_181A807FD
            endif

		    MagicaCloth.MagicaPhysicsManager instance2 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerMeshData mesh2 = instance2.Mesh
		    UnityEngine.Mesh mesh3 = this.mesh
		    System.Int32 MeshIndex2 = this.<MeshIndex>k__BackingField

		    mesh2.CopyToRenderMeshLocalPositionData(MeshIndex2, mesh3, bufferIndex) //(Int32 renderMeshIndex, Mesh mesh, Int32 bufferIndex)
		    MagicaCloth.RenderMeshDeformer/RecalculateMode normalAndTangentUpdateMode = this.normalAndTangentUpdateMode

		    if (normalAndTangentUpdateMode == 1)
                goto INSN_181A80726
            endif
		    System.Boolean local46 = normalAndTangentUpdateMode == 2

		    INSN_181A80726:
		    System.Boolean local47 = normalAndTangentUpdateMode == 2

		    if (normalAndTangentUpdateMode != 2)
                goto INSN_181A807A9
            endif

		    if (this.<IsChangeNormalTangent>k__BackingField == local6)
                goto INSN_181A807F5
            endif
		    UnityEngine.Mesh sharedMesh3 = this.sharedMesh
		    UnityEngine.Mesh mesh4 = this.mesh

		    UnityEngine.Vector3[] normals = sharedMesh3.normals

		    mesh4.normals = normals
		    UnityEngine.Mesh sharedMesh4 = this.sharedMesh
		    UnityEngine.Mesh mesh5 = this.mesh

		    UnityEngine.Vector4[] tangents = sharedMesh4.tangents

		    mesh5.tangents = tangents

		    INSN_181A807A9:

		    MagicaCloth.MagicaPhysicsManager instance3 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerMeshData mesh6 = instance3.Mesh

		    mesh6.CopyToRenderMeshLocalNormalTangentData()

		    INSN_181A807F5:
		    this.<IsChangePosition>k__BackingField = local6

		    INSN_181A807FD:

		    if (local20 == 0)
                goto INSN_181A80860
            endif

		    System.Boolean isSkinning = base.IsSkinning

		    if (isSkinning == False)
                goto INSN_181A80860
            endif

		    if (this.<IsChangeBoneWeights>k__BackingField == isFlag)
                goto INSN_181A80860
            endif

		    MagicaCloth.MagicaPhysicsManager instance4 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerMeshData mesh7 = instance4.Mesh
		    UnityEngine.Mesh sharedMesh5 = this.sharedMesh
		    UnityEngine.Mesh mesh8 = this.mesh
		    System.Int32 MeshIndex3 = this.<MeshIndex>k__BackingField

		    mesh7.CopyToRenderMeshBoneWeightData(MeshIndex3, mesh8, sharedMesh5, bufferIndex) //(Int32 renderMeshIndex, Mesh mesh, Mesh sharedMesh, Int32 bufferIndex)
		    this.<IsChangeBoneWeights>k__BackingField = local6

		    INSN_181A80860:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshDeformer
	System.Void ReplaceBone(System.Collections.Generic.Dictionary`2<UnityEngine.Transform,UnityEngine.Transform> boneReplaceDict)
		UnityEngine.Transform[] originalBones = this.originalBones
		ulong local3 = 0

		if (originalBones != 0)

		    while (local3 < originalBones.Length)
		        UnityEngine.Transform transform = originalBones[local3]

		        UnityEngine.Transform replaceBone = MagicaCloth.MeshUtility.GetReplaceBone(transform, boneReplaceDict) //(Transform now, Dictionary`2 boneReplaceDict)

		        if (replaceBone != 0)

		            if (replaceBone == 0)
                        goto INSN_181A82AA5
                    endif
		        endif
                
		        UnityEngine.Transform[] originalBones2 = this.originalBones
		        local3 += 1
		    endwhile
            
		    UnityEngine.Transform[] boneList = this.boneList

		    if (boneList == 0)
                goto INSN_181A82A80
            endif

		    if (local3 < boneList.Length)
		        UnityEngine.Transform transform2 = boneList[local3]

		        UnityEngine.Transform replaceBone2 = MagicaCloth.MeshUtility.GetReplaceBone(transform2, boneReplaceDict) //(Transform now, Dictionary`2 boneReplaceDict)

		        if (replaceBone2 != 0)

		            if (replaceBone2 == 0)
                        goto INSN_181A82AD5
                    endif
		        endif
                
		        UnityEngine.Transform[] boneList2 = this.boneList
		        local3 += 1

		        if (boneList2 == 0)
		        endwhile
                
		        goto INSN_181A82A80
                
		    else
		        return
		    endif
            
		    throw new System.NullReferenceException()

		    INSN_181A82AA5:

		    INSN_181A82AD5:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshDeformer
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
		    UnityEngine.GameObject targetObject = this.targetObject
		    ulong local11 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(targetObject, local11) //(Object x, Object y)

		    if (boolean != False)
                goto INSN_181A80CA2
            endif
		    UnityEngine.GameObject targetObject2 = this.targetObject

		    UnityEngine.Renderer component = targetObject2.GetComponent<UnityEngine.Renderer>()
		    UnityEngine.Mesh sharedMesh = this.sharedMesh

		    System.Boolean boolean2 = MagicaCloth.MeshUtility.CalcMeshWorldPositionNormalTangent(component, sharedMesh, wposList, wnorList, wtanList) //(Renderer ren, Mesh mesh, List`1& wposList, List`1& wnorList, List`1& wtanList)
		    //UNKNOWN CLASS OFFSET READ HERE
		    return constant26
		endif
        
		MagicaCloth.RuntimeStatus status = this.status

		if (status.dispose != False)
            goto INSN_181A80CA2
        endif

		System.Boolean isMeshUse = this.IsMeshUse()

		if (isMeshUse == False)
            goto INSN_181A80CA2
        endif
		UnityEngine.GameObject targetObject3 = this.targetObject
		ulong local22 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Equality(targetObject3, local22) //(Object x, Object y)

		if (boolean3 != False)
            goto INSN_181A80CA2
        endif
		System.Int32 VertexCount = this.<VertexCount>k__BackingField
		UnityEngine.Vector3[] local25 = new UnityEngine.Vector3[VertexCount]
		System.Int32 VertexCount2 = this.<VertexCount>k__BackingField
		UnityEngine.Vector3[] local27 = new UnityEngine.Vector3[VertexCount2]
		System.Int32 VertexCount3 = this.<VertexCount>k__BackingField
		UnityEngine.Vector3[] local29 = new UnityEngine.Vector3[VertexCount3]

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerMeshData mesh = instance.Mesh
		UnityEngine.GameObject targetObject4 = this.targetObject
		System.Int32 MeshIndex = this.<MeshIndex>k__BackingField

		UnityEngine.Transform transform = targetObject4.transform

		mesh.CopyToRenderMeshWorldData(MeshIndex, transform, local25, local27, local29) //(Int32 renderMeshIndex, Transform target, Vector3[] vertices, Vector3[] normals, Vector3[] tangents)
		System.Collections.Generic.List`1<UnityEngine.Vector3> list4 = new System.Collections.Generic.List`1<UnityEngine.Vector3>()

		list4..ctor(local25) //(IEnumerable`1 collection)
		wposList._items = list4
		System.Collections.Generic.List`1<UnityEngine.Vector3> list5 = new System.Collections.Generic.List`1<UnityEngine.Vector3>()

		list5..ctor(local27) //(IEnumerable`1 collection)
		wnorList._items = list5
		System.Collections.Generic.List`1<UnityEngine.Vector3> list6 = new System.Collections.Generic.List`1<UnityEngine.Vector3>()

		list6..ctor(local29) //(IEnumerable`1 collection)
		wtanList._items = list6

		INSN_181A80CA2:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshDeformer
	System.Collections.Generic.List`1<System.Int32> GetEditorTriangleList()
		UnityEngine.Mesh sharedMesh = this.sharedMesh

		System.Boolean boolean = UnityEngine.Object.op_Implicit(sharedMesh) //(Object exists)

		if (boolean == False)
		    ulong local4 = 0
		    return local4
		endif
        
		UnityEngine.Mesh sharedMesh2 = this.sharedMesh

		System.Int32[] triangles = sharedMesh2.triangles
		System.Collections.Generic.List`1<System.Int32> list = new System.Collections.Generic.List`1<System.Int32>()

		list..ctor(triangles) //(IEnumerable`1 collection)
		return list
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshDeformer
	System.Collections.Generic.List`1<System.Int32> GetEditorLineList()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshDeformer
	System.Int32 GetVersion()
		return 2



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshDeformer
	MagicaCloth.Define/Error VerifyData()

		MagicaCloth.Define/Error error = base.VerifyData()

		if (error == 0)
		    UnityEngine.Mesh sharedMesh = this.sharedMesh
		    ulong local5 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(sharedMesh, local5) //(Object x, Object y)

		    if (boolean != False)
                goto INSN_181A82D92
            endif
		    UnityEngine.Mesh sharedMesh2 = this.sharedMesh

		    System.Boolean isReadable = sharedMesh2.isReadable

		    if (isReadable == False)
                goto INSN_181A82D7D
            endif

		    UnityEngine.Mesh targetSharedMesh = this.GetTargetSharedMesh()

		    MagicaCloth.MeshData meshData = this.MeshData
		    ulong local14 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(meshData, local14) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_181A82D4C
            endif
		    ulong local17 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality(targetSharedMesh, local17) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_181A82D4C
            endif

		    MagicaCloth.MeshData meshData2 = this.MeshData
		    System.Int32 vertexCount = meshData2.vertexCount

		    System.Int32 vertexCount2 = targetSharedMesh.vertexCount

		    if (vertexCount == vertexCount2)
                goto INSN_181A82D4C
            endif
		endif
        
		return error

		INSN_181A82D4C:
		UnityEngine.Mesh sharedMesh3 = this.sharedMesh

		System.Int32 vertexCount3 = sharedMesh3.vertexCount
		ulong local26 = 0
		return local26

		INSN_181A82D7D:
		return 0x579

		INSN_181A82D92:
		return 0x578
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshDeformer
	UnityEngine.Mesh GetTargetSharedMesh()
		UnityEngine.GameObject targetObject = this.targetObject
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(targetObject, local3) //(Object x, Object y)

		if (boolean == False)
		    UnityEngine.GameObject targetObject2 = this.targetObject

		    UnityEngine.Renderer component = targetObject2.GetComponent<UnityEngine.Renderer>()
		    ulong local8 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(component, local8) //(Object x, Object y)

		    if (boolean2 == False)

		        if (component != 0)
		            //UNKNOWN CLASS OFFSET READ HERE

		            if ( == SkinnedMeshRenderer)
		            else
		                ulong local10 = 0
		            endif
                    

		            if (component == 0)
                        goto INSN_181A81A17
                    endif
		            //UNKNOWN CLASS OFFSET READ HERE

		            if ( != SkinnedMeshRenderer)
                        goto INSN_181A819EB
                    endif

		            INSN_181A819EB:
		            ulong local12 = 0

		            UnityEngine.Mesh sharedMesh = local12.sharedMesh
		            return sharedMesh
		        endif
                
		        UnityEngine.GameObject targetObject3 = this.targetObject

		        UnityEngine.MeshFilter component2 = targetObject3.GetComponent<UnityEngine.MeshFilter>()
		        this.meshFilter = component2
		        UnityEngine.MeshFilter meshFilter = this.meshFilter

		        UnityEngine.Mesh sharedMesh2 = meshFilter.sharedMesh
		        return sharedMesh2
		    endif
            
		    ulong local20 = 0
		    return local20
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshDeformer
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
                        goto INSN_181A8167C
                    endif
		        endif
                
		        local4[0] = "This mesh data is Invalid!"

		        System.Text.StringBuilder stringBuilder = MagicaCloth.StaticStringBuilder.AppendLine(local4) //(Object[] args)
		        ulong local7 = 0

		        System.Boolean isPlaying = UnityEngine.Application.isPlaying

		        if (isPlaying != False)
                    goto INSN_181A80F7E
                endif
		        System.Object[] local9 = new System.Object[1]

		        if ("Please create the mesh data." == 0)
                    goto INSN_181A80F72
                endif

		        if ("Please create the mesh data." == 0)
                    goto INSN_181A8169C
                endif

		        INSN_181A80F72:

		        INSN_181A80F7E:
		          = new [0]

		        if ("Execution stopped." == 0)
                    goto INSN_181A80FBA
                endif

		        if ("Execution stopped." == 0)
                    goto INSN_181A816BC
                endif

		        INSN_181A80FBA:

		        System.Text.StringBuilder stringBuilder2 = MagicaCloth.StaticStringBuilder.AppendLine()
		        System.Object[] local12 = new System.Object[1]

		        System.String errorMessage = MagicaCloth.Define.GetErrorMessage()

		        if (errorMessage == 0)
                    goto INSN_181A81041
                endif

		        if (errorMessage == 0)
                    goto INSN_181A816DC
                endif

		        INSN_181A81041:
		        local12[0] = errorMessage
		    else
		        System.Int32 100 = 100

		        System.String errorMessage2 = MagicaCloth.Define.GetErrorMessage(100) //(Error err)

		        if (errorMessage2 != 0)

		            if (errorMessage2 == 0)
                        goto INSN_181A816FC
                    endif
		        endif
                
		    endif
            
		    System.Object[] local17 = new System.Object[2]

		    if ("Active: " == 0)
                goto INSN_181A81105
            endif

		    if ("Active: " == 0)
                goto INSN_181A81722
            endif

		    INSN_181A81105:
		    local17[0] = "Active: "
		    MagicaCloth.RuntimeStatus status = this.status

		    if (status.isActive != False)
                goto INSN_181A81135
            endif

		    INSN_181A81135:
		    System.Boolean local20 =  == 0

		    if (local20 == False)
                goto INSN_181A81171
            endif

		    if (local20 == False)
                goto INSN_181A81742
            endif

		    INSN_181A81171:
		    local17[1] = local20

		    System.Text.StringBuilder stringBuilder3 = MagicaCloth.StaticStringBuilder.AppendLine(local17) //(Object[] args)
		    System.Object[] local23 = new System.Object[1]
		    MagicaCloth.CoreComponent parent = this.parent
		    System.Boolean IsVisible = parent.<IsVisible>k__BackingField

		    System.String string = System.String.Format("Visible: {0}", parent) //(String format, Object arg0)

		    if (string == 0)
                goto INSN_181A81227
            endif

		    if (string == 0)
                goto INSN_181A81762
            endif

		    INSN_181A81227:
		    local23[0] = string

		    System.Text.StringBuilder stringBuilder4 = MagicaCloth.StaticStringBuilder.AppendLine(local23) //(Object[] args)
		    System.Object[] local30 = new System.Object[1]
		    MagicaCloth.CoreComponent parent2 = this.parent

		    System.Boolean isCalculate = parent2.IsCalculate

		    System.String string2 = System.String.Format("Calculation:{0}", isCalculate) //(String format, Object arg0)

		    if (string2 == 0)
                goto INSN_181A812C2
            endif

		    if (string2 == 0)
                goto INSN_181A81782
            endif

		    INSN_181A812C2:
		    local30[0] = string2

		    System.Text.StringBuilder stringBuilder5 = MagicaCloth.StaticStringBuilder.AppendLine(local30) //(Object[] args)
		    System.Object[] local38 = new System.Object[2]

		    if ("Skinning: " == 0)
                goto INSN_181A8132D
            endif

		    if ("Skinning: " == 0)
                goto INSN_181A817A2
            endif

		    INSN_181A8132D:
		    local38[0] = "Skinning: "

		    MagicaCloth.MeshData meshData = this.MeshData
		    System.Boolean isSkinning = meshData.isSkinning

		    if (isSkinning == False)
                goto INSN_181A8139B
            endif

		    if (isSkinning == False)
                goto INSN_181A817C2
            endif

		    INSN_181A8139B:
		    local38[1] = isSkinning

		    System.Text.StringBuilder stringBuilder6 = MagicaCloth.StaticStringBuilder.AppendLine(local38) //(Object[] args)
		    System.Object[] local43 = new System.Object[2]

		    if ("Vertex: " == 0)
                goto INSN_181A81406
            endif

		    if ("Vertex: " == 0)
                goto INSN_181A817E2
            endif

		    INSN_181A81406:
		    local43[0] = "Vertex: "

		    MagicaCloth.MeshData meshData2 = this.MeshData
		    System.Int32 vertexCount = meshData2.vertexCount

		    if (vertexCount == 0)
                goto INSN_181A81473
            endif

		    if (vertexCount == 0)
                goto INSN_181A81802
            endif

		    INSN_181A81473:
		    local43[1] = vertexCount

		    System.Text.StringBuilder stringBuilder7 = MagicaCloth.StaticStringBuilder.AppendLine(local43) //(Object[] args)
		    System.Object[] local48 = new System.Object[2]

		    if ("Triangle: " == 0)
                goto INSN_181A814DE
            endif

		    if ("Triangle: " == 0)
                goto INSN_181A81822
            endif

		    INSN_181A814DE:
		    local48[0] = "Triangle: "

		    MagicaCloth.MeshData meshData3 = this.MeshData
		    System.Int32 triangleCount = meshData3.triangleCount
		    vertexCount = triangleCount

		    if (triangleCount == 0)
                goto INSN_181A8154B
            endif

		    if (triangleCount == 0)
                goto INSN_181A81842
            endif

		    INSN_181A8154B:
		    local48[1] = vertexCount

		    System.Text.StringBuilder stringBuilder8 = MagicaCloth.StaticStringBuilder.AppendLine(local48) //(Object[] args)
		    System.Object[] local53 = new System.Object[2]

		    if ("Bone: " == 0)
                goto INSN_181A815B6
            endif

		    if ("Bone: " == 0)
                goto INSN_181A81862
            endif

		    INSN_181A815B6:
		    local53[0] = "Bone: "

		    MagicaCloth.MeshData meshData4 = this.MeshData
		    System.Int32 boneCount = meshData4.boneCount
		    vertexCount = boneCount

		    if (boneCount == 0)
                goto INSN_181A81623
            endif

		    if (boneCount == 0)
                goto INSN_181A81882
            endif

		    INSN_181A81623:
		    local53[1] = vertexCount
		endif
        

		System.Text.StringBuilder stringBuilder9 = MagicaCloth.StaticStringBuilder.Append(local53) //(Object[] args)
		ulong local58 = 0

		System.String string3 = MagicaCloth.StaticStringBuilder.ToString()
		return string3
		throw new System.NullReferenceException()

		INSN_181A8167C:

		INSN_181A8169C:

		INSN_181A816BC:

		INSN_181A816DC:

		INSN_181A816FC:

		INSN_181A81722:

		INSN_181A81742:

		INSN_181A81762:

		INSN_181A81782:

		INSN_181A817A2:

		INSN_181A817C2:

		INSN_181A817E2:

		INSN_181A81802:

		INSN_181A81822:

		INSN_181A81842:

		INSN_181A81862:

		INSN_181A81882:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshDeformer
	System.Void .ctor()
		this.normalAndTangentUpdateMode = 1

		base..ctor()
		return


