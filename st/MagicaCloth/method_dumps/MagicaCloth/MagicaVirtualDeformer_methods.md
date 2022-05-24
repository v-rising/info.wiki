Type: MagicaVirtualDeformer


	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaVirtualDeformer
	MagicaCloth.PhysicsTeam/TeamCullingMode get_cullModeCash()
		MagicaCloth.PhysicsTeam/TeamCullingMode cullModeCash = this.<cullModeCash>k__BackingField
		return cullModeCash



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaVirtualDeformer
	System.Void set_cullModeCash(MagicaCloth.PhysicsTeam/TeamCullingMode value)
		this.<cullModeCash>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaVirtualDeformer
	MagicaCloth.ComponentType GetComponentType()
		return 0xBB9



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaVirtualDeformer
	System.Int32 GetDataHash()
		MagicaCloth.VirtualMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.VirtualMeshDeformer deformer2 = this.deformer

		RootMotion.FinalIK.IKSolver/Point[] points = deformer2.GetPoints()
		return points
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaVirtualDeformer
	MagicaCloth.VirtualMeshDeformer get_Deformer()
		MagicaCloth.VirtualMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.VirtualMeshDeformer deformer2 = this.deformer
		return deformer2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaVirtualDeformer
	System.Void OnValidate()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaVirtualDeformer
	System.Void OnInit()
		System.Int64 local2 = 1

		this.LinkRenderDeformerStatus(local2) //(Boolean sw)
		MagicaCloth.VirtualMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.VirtualMeshDeformer deformer2 = this.deformer

		RootMotion.FinalIK.IKSolver/Point[] points = deformer2.GetPoints()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaVirtualDeformer
	System.Void OnDispose()
		MagicaCloth.VirtualMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.VirtualMeshDeformer deformer2 = this.deformer

		deformer2.Dispose()
		ulong local4 = 0

		this.LinkRenderDeformerStatus(local4) //(Boolean sw)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaVirtualDeformer
	System.Void OnUpdate()
		MagicaCloth.VirtualMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.VirtualMeshDeformer deformer2 = this.deformer

		RootMotion.FinalIK.IKSolver/Point[] points = deformer2.GetPoints()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaVirtualDeformer
	System.Void OnActive()
		MagicaCloth.VirtualMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.VirtualMeshDeformer deformer2 = this.deformer

		RootMotion.FinalIK.IKSolver/Point[] points = deformer2.GetPoints()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaVirtualDeformer
	System.Void OnInactive()
		MagicaCloth.VirtualMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.VirtualMeshDeformer deformer2 = this.deformer

		RootMotion.FinalIK.IKSolver/Point[] points = deformer2.GetPoints()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaVirtualDeformer
	System.Void LinkRenderDeformerStatus(System.Boolean sw)
		MagicaCloth.VirtualMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.VirtualMeshDeformer deformer2 = this.deformer

		System.Int32 renderDeformerCount = deformer2.RenderDeformerCount
		ulong local6 = 0

		if (renderDeformerCount > 0)
		    MagicaCloth.VirtualMeshDeformer deformer3 = this.deformer
		    deformer3.parent = this
		    MagicaCloth.VirtualMeshDeformer deformer4 = this.deformer

		    MagicaCloth.MagicaRenderDeformer renderDeformer = deformer4.GetRenderDeformer(local6) //(Int32 index)
		    ulong local12 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(renderDeformer, local12) //(Object x, Object y)

		    if (boolean != False)
		        MagicaCloth.RuntimeStatus status = renderDeformer.status

		        if (sw == False)
		            MagicaCloth.RuntimeStatus status2 = this.status

		            status.UnlinkParentStatus(status2) //(RuntimeStatus parent)
		        else
		            MagicaCloth.RuntimeStatus status3 = this.status

		            status.LinkParentStatus(status3) //(RuntimeStatus parent)
		        endif
                
		        local6 += 1
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaVirtualDeformer
	System.Void ChangeUseUnityPhysics(System.Boolean sw)
		MagicaCloth.VirtualMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.VirtualMeshDeformer deformer2 = this.deformer

		deformer2.ChangeUseUnityPhysics(sw) //(Boolean sw)
		MagicaCloth.VirtualMeshDeformer deformer3 = this.deformer
		ulong local5 = 0
		deformer3.parent = this
		MagicaCloth.VirtualMeshDeformer deformer4 = this.deformer

		System.Int32 renderDeformerCount = deformer4.RenderDeformerCount

		if (local5 < renderDeformerCount)
		    MagicaCloth.VirtualMeshDeformer deformer5 = this.deformer
		    deformer5.parent = this
		    MagicaCloth.VirtualMeshDeformer deformer6 = this.deformer

		    MagicaCloth.MagicaRenderDeformer renderDeformer = deformer6.GetRenderDeformer(local5) //(Int32 index)

		    if (renderDeformer != 0)

		        renderDeformer.SetUseUnityPhysics(sw) //(Boolean sw)
		    endif
            
		    MagicaCloth.VirtualMeshDeformer deformer7 = this.deformer
		    local5 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaVirtualDeformer
	System.Void UpdateCullingMode(MagicaCloth.CoreComponent caller)
		ulong local3 = 0
		ulong local4 = 0
		this.<cullModeCash>k__BackingField = local4
		MagicaCloth.RuntimeStatus status = this.status
		System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus> childStatusSet = status.<childStatusSet>k__BackingField

		System.Collections.Generic.HashSet`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if (local3 != 0)
		          = local3.

		        System.Object object = .Invoke()

		        System.Boolean boolean2 = UnityEngine.Object.op_Inequality()

		        if (boolean2 != False)
		              = object.

		            if (boolean2 > this.<cullModeCash>k__BackingField)
		                this.<cullModeCash>k__BackingField = boolean2
		            endif
                    
		            local4 += 1
		            ulong local15 = 0

		            .Dispose()

		            if (constant31 != 0)
                        goto INSN_1821F5471
                    endif

		            if (local4 == 0)
                        goto INSN_1821F520B
                    endif
		            System.Int32 -1 = 4294967295

		            INSN_1821F520B:

		            System.Int32 renderDeformerCount = .RenderDeformerCount

		            if (local15 >= renderDeformerCount)
                        goto INSN_1821F52D4
                    endif
		             += 48

		            MagicaCloth.MagicaRenderDeformer renderDeformer = .GetRenderDeformer(local15) //(Int32 index)
		            ulong local21 = 0

		            System.Boolean boolean3 = UnityEngine.Object.op_Implicit(renderDeformer) //(Object exists)

		            if (boolean3 == False)
                        goto INSN_1821F52C8
                    endif

		            if ( != 0)
                        goto INSN_1821F52D1
                    endif

		            INSN_1821F52C8:
		            local15 += 1

		            INSN_1821F52D1:
		            System.Int64 local23 = 1

		            INSN_1821F52D4:
		              = local23.
		              = local23.

		            System.Collections.Generic.HashSet`1/Enumerator<T> enumerator2 = .GetEnumerator()

		            System.Boolean boolean4 = .MoveNext()

		            if (boolean4 == False)
                        goto INSN_1821F5427
                    endif

		            if (local3 == 0)
                        goto INSN_1821F538E
                    endif
		              = local3.

		            System.Object object2 = .Invoke()

		            INSN_1821F538E:

		            System.Boolean boolean5 = UnityEngine.Object.op_Implicit(local15) //(Object exists)

		            if (boolean5 == False)
                        goto INSN_1821F5350
                    endif

		            System.Boolean boolean6 = UnityEngine.Object.op_Inequality()

		            if (boolean6 == False)
                        goto INSN_1821F5350
                    endif

		            [instruction error - managed method being called is null]

		            INSN_1821F5427:

		            .Dispose()

		            if (constant82 != 0)
                        goto INSN_1821F54A5
                    endif
		            return
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_1821F5471:

		            INSN_1821F54A5:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaVirtualDeformer
	System.Void OnChangeCalculation()
		MagicaCloth.VirtualMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.VirtualMeshDeformer deformer2 = this.deformer

		System.Boolean isCalculate = base.IsCalculate

		deformer2.ChangeCalculation(isCalculate) //(Boolean sw)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaVirtualDeformer
	System.Int32 GetVersion()
		return 2



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaVirtualDeformer
	System.Int32 GetErrorVersion()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaVirtualDeformer
	System.Void CreateVerifyData()

		base.CreateVerifyData()
		MagicaCloth.VirtualMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.VirtualMeshDeformer deformer2 = this.deformer
		System.Int32 dataHash = deformer2.dataHash
		this.deformerHash = dataHash
		deformer2.parent = this
		MagicaCloth.VirtualMeshDeformer deformer3 = this.deformer
		System.Int32 dataVersion = deformer3.dataVersion
		this.deformerVersion = dataVersion
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaVirtualDeformer
	MagicaCloth.Define/Error VerifyData()

		MagicaCloth.Define/Error error = base.VerifyData()

		if (error == 0)
		    MagicaCloth.VirtualMeshDeformer deformer = this.deformer
		    deformer.parent = this
		    MagicaCloth.VirtualMeshDeformer deformer2 = this.deformer

		    if (deformer2 == 0)
                goto INSN_1821F5554
            endif

		    MagicaCloth.Define/Error error2 = deformer2.VerifyData()

		    if (error2 == 0)
		        System.Int32 dataHash = deformer2.dataHash

		        if (this.deformerHash != dataHash)
                    goto INSN_1821F5544
                endif
		        System.Int32 dataVersion = deformer2.dataVersion
		    endif
            
		endif
        
		return error

		INSN_1821F5544:
		System.Int64 local10 = 701
		return local10

		INSN_1821F5554:
		System.Int64 local11 = 700
		return local11
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaVirtualDeformer
	System.String GetInformation()
		MagicaCloth.VirtualMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.VirtualMeshDeformer deformer2 = this.deformer

		if (deformer2 == 0)

		    System.String information = base.GetInformation()
		    return information
		endif
        
		deformer2.parent = this
		MagicaCloth.VirtualMeshDeformer deformer3 = this.deformer

		RootMotion.FinalIK.IKSolver/Point[] points = deformer3.GetPoints()
		return points
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaVirtualDeformer
	System.Void ReplaceBone(System.Collections.Generic.Dictionary`2<UnityEngine.Transform,UnityEngine.Transform> boneReplaceDict)

		this.OnValidate()
		MagicaCloth.VirtualMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.VirtualMeshDeformer deformer2 = this.deformer

		deformer2.ReplaceBone(boneReplaceDict) //(Dictionary`2 boneReplaceDict)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaVirtualDeformer
	System.Int32 GetEditorPositionNormalTangent(System.Collections.Generic.List`1<UnityEngine.Vector3>& wposList, System.Collections.Generic.List`1<UnityEngine.Vector3>& wnorList, System.Collections.Generic.List`1<UnityEngine.Vector3>& wtanList)
		MagicaCloth.VirtualMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.VirtualMeshDeformer deformer2 = this.deformer

		System.Int32 editorPositionNormalTangent = deformer2.GetEditorPositionNormalTangent(wposList, wnorList, wtanList) //(List`1& wposList, List`1& wnorList, List`1& wtanList)
		return editorPositionNormalTangent
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaVirtualDeformer
	System.Collections.Generic.List`1<System.Int32> GetEditorTriangleList()
		MagicaCloth.VirtualMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.VirtualMeshDeformer deformer2 = this.deformer

		RootMotion.FinalIK.IKSolver/Point[] points = deformer2.GetPoints()
		return points
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaVirtualDeformer
	System.Collections.Generic.List`1<System.Int32> GetEditorLineList()
		MagicaCloth.VirtualMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.VirtualMeshDeformer deformer2 = this.deformer

		RootMotion.FinalIK.IKSolver/Point[] points = deformer2.GetPoints()
		return points
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaVirtualDeformer
	System.Collections.Generic.List`1<System.Int32> GetUseList()
		ulong local1 = 0

		System.Boolean isPlaying = UnityEngine.Application.isPlaying

		if (isPlaying == False)
		    ulong local3 = 0
		    return local3
		endif
        

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance
		MagicaCloth.PhysicsManagerMeshData mesh = instance.mesh
		mesh.manager = instance
		MagicaCloth.VirtualMeshDeformer deformer = this.deformer
		MagicaCloth.PhysicsManagerMeshData mesh2 = instance.mesh
		deformer.parent = this
		MagicaCloth.VirtualMeshDeformer deformer2 = this.deformer

		MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo virtualMeshInfo = .GetVirtualMeshInfo()
		MagicaCloth.ChunkData vertexChunk = virtualMeshInfo.vertexChunk

		MagicaCloth.MagicaPhysicsManager instance2 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance
		MagicaCloth.PhysicsManagerMeshData mesh3 = instance2.mesh
		mesh3.manager = instance2
		MagicaCloth.PhysicsManagerMeshData mesh4 = instance2.mesh
		MagicaCloth.FixedChunkNativeArray`1<System.Byte> virtualVertexUseList = mesh4.virtualVertexUseList
		System.Collections.Generic.List`1<System.Int32> list = new System.Collections.Generic.List`1<System.Int32>()

		list..ctor()
		ulong local18 = 0

		if (constant25 <= 0)
            goto INSN_1821F4D11
        endif
		vertexChunk += local18

		System.Byte item = virtualVertexUseList.Item

		list.Add(item) //(T item)
		local18 += 1
		endwhile
    
		goto INSN_1821F4D3D
    
		return list

		INSN_1821F4D3D:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaVirtualDeformer
	System.Collections.Generic.List`1<MagicaCloth.ShareDataObject> GetAllShareDataObject()

		System.Collections.Generic.List`1<MagicaCloth.ShareDataObject> allShareDataObject = base.GetAllShareDataObject()
		MagicaCloth.VirtualMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.VirtualMeshDeformer deformer2 = this.deformer

		MagicaCloth.MeshData meshData = deformer2.MeshData

		allShareDataObject.Add(meshData) //(T item)
		return allShareDataObject
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaVirtualDeformer
	MagicaCloth.ShareDataObject DuplicateShareDataObject(MagicaCloth.ShareDataObject source)
		MagicaCloth.VirtualMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.VirtualMeshDeformer deformer2 = this.deformer

		MagicaCloth.MeshData meshData = deformer2.MeshData

		System.Boolean boolean = UnityEngine.Object.op_Equality(meshData, source) //(Object x, Object y)

		if (boolean == False)
		    ulong local7 = 0
		    return local7
		endif
        
		MagicaCloth.VirtualMeshDeformer deformer3 = this.deformer
		deformer3.parent = this
		MagicaCloth.VirtualMeshDeformer deformer4 = this.deformer
		deformer4.parent = this
		MagicaCloth.VirtualMeshDeformer deformer5 = this.deformer

		MagicaCloth.MeshData meshData2 = deformer5.MeshData

		MagicaCloth.MeshData meshData3 = MagicaCloth.ShareDataObject.Clone<MagicaCloth.MeshData>(meshData2) //(T source)

		deformer4.MeshData = meshData3
		MagicaCloth.VirtualMeshDeformer deformer6 = this.deformer
		deformer6.parent = this
		MagicaCloth.VirtualMeshDeformer deformer7 = this.deformer

		RootMotion.FinalIK.IKSolver/Point[] points = deformer7.GetPoints()
		return points
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaVirtualDeformer
	System.Void .ctor()
		MagicaCloth.VirtualMeshDeformer virtualMeshDeformer = new MagicaCloth.VirtualMeshDeformer()

		virtualMeshDeformer..ctor()
		this.deformer = virtualMeshDeformer
		this.<cullModeCash>k__BackingField = 4294967295

		base..ctor()
		return


