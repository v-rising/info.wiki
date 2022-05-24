Type: MagicaMeshSpring


	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	MagicaCloth.ComponentType GetComponentType()
		return 0x7D1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	System.Int32 GetDataHash()

		System.Int32 dataHash = base.GetDataHash()
		MagicaCloth.MagicaVirtualDeformer virtualDeformer = this.virtualDeformer

		System.Int32 dataHash2 = virtualDeformer.GetDataHash()
		UnityEngine.Transform centerTransform = this.centerTransform

		System.Int32 dataHash3 = MagicaCloth.DataHashExtensions.GetDataHash(centerTransform) //(Object data)
		MagicaCloth.SpringData springData = this.springData

		System.Int32 dataHash4 = springData.GetDataHash()
		dataHash4 += dataHash3
		dataHash4 += dataHash2
		dataHash4 += dataHash
		return dataHash4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	MagicaCloth.VirtualMeshDeformer get_Deformer()
		MagicaCloth.MagicaVirtualDeformer virtualDeformer = this.virtualDeformer
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(virtualDeformer, local3) //(Object x, Object y)

		if (boolean == False)
		    ulong local5 = 0
		    return local5
		endif
        
		MagicaCloth.MagicaVirtualDeformer virtualDeformer2 = this.virtualDeformer
		MagicaCloth.VirtualMeshDeformer deformer = virtualDeformer2.deformer
		deformer.parent = virtualDeformer2
		MagicaCloth.VirtualMeshDeformer deformer2 = virtualDeformer2.deformer
		return deformer2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	MagicaCloth.SpringData get_SpringData()
		MagicaCloth.SpringData springData = this.springData
		return springData



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	System.Int32 get_UseVertexCount()
		MagicaCloth.SpringData springData = this.springData
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(springData, local3) //(Object x, Object y)

		if (boolean == False)
		    MagicaCloth.SpringData springData2 = this.springData

		    System.Int32 useVertexCount = springData2.UseVertexCount
		    return useVertexCount
		endif
        
		ulong local8 = 0
		return local8
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	UnityEngine.Transform get_CenterTransform()
		UnityEngine.Transform centerTransform = this.centerTransform
		return centerTransform



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	System.Void set_CenterTransform(UnityEngine.Transform value)
		this.centerTransform = value



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	MagicaCloth.MagicaMeshSpring/Axis get_DirectionAxis()
		MagicaCloth.MagicaMeshSpring/Axis directionAxis = this.directionAxis
		return directionAxis



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	System.Void set_DirectionAxis(MagicaCloth.MagicaMeshSpring/Axis value)
		this.directionAxis = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	UnityEngine.Vector3 get_CenterTransformDirection()

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		System.Single single = forward.z
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Implicit()

		if (boolean != False)

		    if (boolean <= True)
		         += constant12

		        UnityEngine.Vector3 right = .right
		    endif
            
		    this. = single
		    return this

		    UnityEngine.Vector3 up = .up

		    UnityEngine.Vector3 forward2 = .forward

		    UnityEngine.Vector3 right2 = .right

		    UnityEngine.Vector3 up2 = .up

		    UnityEngine.Vector3 forward3 = .forward
		    System.Single single2 = forward3.z
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	MagicaCloth.SpringData/DeformerData GetDeformerData()
		MagicaCloth.SpringData springData = this.springData
		MagicaCloth.SpringData/DeformerData deformerData = springData.deformerData
		return deformerData
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	System.Void Reset()

		this.VerifyDeformer()

		this.ResetParams()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	System.Void OnValidate()

		base.OnValidate()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	System.Void ClothInit()

		MagicaCloth.ClothData clothData = MagicaCloth.ShareDataObject.CreateShareData<MagicaCloth.ClothData>("ClothData_work") //(String dataName)
		System.Collections.Generic.List`1<System.Int32> selectionData = clothData.selectionData
		System.Int64 local3 = 1

		selectionData.Add(local3) //(T item)
		System.Collections.Generic.List`1<System.UInt32> vertexFlagLevelList = clothData.vertexFlagLevelList
		ulong local5 = 0

		vertexFlagLevelList.Add(local5) //(T item)
		System.Collections.Generic.List`1<System.Single> vertexDepthList = clothData.vertexDepthList

		vertexDepthList.Add(local5) //(T item)
		System.Collections.Generic.List`1<System.Int32> rootList = clothData.rootList
		ulong local9 = 0

		rootList.Add(local9) //(T item)
		System.Collections.Generic.List`1<System.Int32> useVertexList = clothData.useVertexList
		ulong local11 = 0

		useVertexList.Add(local11) //(T item)
		MagicaCloth.SpringData springData = this.springData
		System.Single single = springData.initScale.z
		clothData.initScale.z = single
		clothData.dataHash = 1

		System.Int32 version = clothData.GetVersion()
		clothData.dataVersion = version
		this.clothData = clothData
		System.Int32 dataHash = clothData.dataHash
		this.clothDataHash = dataHash
		System.Int32 dataVersion = clothData.dataVersion
		this.clothDataVersion = dataVersion

		base.ClothInit()

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance
		MagicaCloth.PhysicsManagerTeamData team = instance.team
		team.manager = instance
		MagicaCloth.PhysicsManagerTeamData team2 = instance.team
		System.Int32 teamId = this.teamId
		System.Int64 local22 = 1
		System.Int64 local23 = 16

		team2.SetFlag(teamId, local23, local22) //(Int32 teamId, UInt32 flag, Boolean sw)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	System.Void ClothActive()

		base.ClothActive()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	System.UInt32 UserFlag(System.Int32 index)
		return 0x6000



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	UnityEngine.Transform UserTransform(System.Int32 index)
		UnityEngine.Transform centerTransform = this.centerTransform
		return centerTransform



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	Unity.Mathematics.float3 UserTransformLocalPosition(System.Int32 vindex)
		  = vindex.

		UnityEngine.Vector3 localPosition = .localPosition
		System.Single single = localPosition.z

		[instruction error - managed method being called is null]
		  = single.
		this. = single
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	Unity.Mathematics.quaternion UserTransformLocalRotation(System.Int32 vindex)
		  = vindex.

		UnityEngine.Quaternion localRotation = .localRotation

		[instruction error - managed method being called is null]
		this. = constant16
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	System.Boolean IsRequiresDeformer()
		return True



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	MagicaCloth.BaseMeshDeformer GetDeformer()
		MagicaCloth.MagicaVirtualDeformer virtualDeformer = this.virtualDeformer

		System.Boolean boolean = UnityEngine.Object.op_Implicit(virtualDeformer) //(Object exists)

		if (boolean == False)
		    ulong local4 = 0
		    return local4
		endif
        
		MagicaCloth.MagicaVirtualDeformer virtualDeformer2 = this.virtualDeformer
		MagicaCloth.VirtualMeshDeformer deformer = virtualDeformer2.deformer
		deformer.parent = virtualDeformer2
		MagicaCloth.VirtualMeshDeformer deformer2 = virtualDeformer2.deformer
		return deformer2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	MagicaCloth.MeshData GetMeshData()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	System.Void WorkerInit()
		MagicaCloth.ChunkData particleChunk = this.particleChunk

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance
		MagicaCloth.PhysicsManagerCompute compute = instance.compute
		compute.manager = instance
		MagicaCloth.PhysicsManagerCompute compute2 = instance.compute
		MagicaCloth.SpringMeshWorker SpringMeshWorker = compute2.<SpringMeshWorker>k__BackingField

		MagicaCloth.BaseMeshDeformer deformer = this.GetDeformer()
		System.Boolean local7 = deformer != 0

		UnityEngine.Debug.Assert(local7) //(Boolean condition)

		deformer.Init()
		MagicaCloth.SpringData springData = this.springData
		MagicaCloth.SpringData/DeformerData deformerData = springData.deformerData
		System.Boolean local11 = deformerData != 0

		UnityEngine.Debug.Assert(local11) //(Boolean condition)

		MagicaCloth.MagicaPhysicsManager instance2 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance
		MagicaCloth.PhysicsManagerMeshData mesh = instance2.mesh
		mesh.manager = instance2
		MagicaCloth.PhysicsManagerMeshData mesh2 = instance2.mesh

		MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo virtualMeshInfo = .GetVirtualMeshInfo()
		ulong local19 = 0
		MagicaCloth.ChunkData vertexChunk = virtualMeshInfo.vertexChunk

		System.Int32 useVertexCount = deformerData.UseVertexCount

		if (local19 < useVertexCount)
		    System.Int32[] useVertexIndexList = deformerData.useVertexIndexList
		    System.Single[] weightList = deformerData.weightList
		    System.Single single = weightList[local19]
		    System.Int32 teamId = this.teamId
		    System.Int32 local27 = particleChunk.chunkNo
		    System.Int32 local28 = vertexChunk.chunkNo

		    SpringMeshWorker.Add(teamId, local28, local27, single) //(Int32 group, Int32 vertexIndex, Int32 particleIndex, Single weight)
		    local19 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	System.Void SetDeformerUseVertex(System.Boolean sw, MagicaCloth.BaseMeshDeformer deformer)
		MagicaCloth.SpringData springData = this.springData
		MagicaCloth.SpringData/DeformerData deformerData = springData.deformerData

		System.Int32 useVertexCount = deformerData.UseVertexCount
		ulong local7 = 0

		if (useVertexCount > 0)
		    System.Int32[] useVertexIndexList = deformerData.useVertexIndexList
		    System.Int32 int32 = useVertexIndexList[local7]
		    ulong local10 = 0

		    if (sw == False)

		        System.Boolean boolean = deformer.RemoveUseVertex(int32, local10) //(Int32 vindex, Boolean fix)
		    else

		        System.Boolean boolean2 = deformer.AddUseVertex(int32, local10) //(Int32 vindex, Boolean fix)
		    endif
            
		    local7 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	System.Void ChangeUseUnityPhysics(System.Boolean sw)

		base.ChangeUseUnityPhysics(sw) //(Boolean sw)
		MagicaCloth.MagicaVirtualDeformer virtualDeformer = this.virtualDeformer

		if (virtualDeformer != 0)

		    virtualDeformer.SetUseUnityPhysics(sw) //(Boolean sw)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	System.Void OnChangeCalculation()

		base.OnChangeCalculation()

		System.Boolean isCalculate = base.IsCalculate

		if (isCalculate != False)

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    if (instance.useDelay != False)

		        MagicaCloth.MagicaPhysicsManager instance2 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance
		        MagicaCloth.PhysicsManagerParticleData particle = instance2.particle
		        particle.manager = instance2
		        MagicaCloth.PhysicsManagerParticleData particle2 = instance2.particle
		        MagicaCloth.ChunkData particleChunk = this.particleChunk

		        particle2.ResetFuturePredictionTransform(particleChunk) //(ChunkData c)
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	System.Int32 GetVersion()
		return 5



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	System.Int32 GetErrorVersion()
		return 3



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	System.Void CreateVerifyData()

		base.CreateVerifyData()
		MagicaCloth.MagicaVirtualDeformer virtualDeformer = this.virtualDeformer
		System.Int32 dataHash = virtualDeformer.dataHash
		this.virtualDeformerHash = dataHash
		System.Int32 dataVersion = virtualDeformer.dataVersion
		MagicaCloth.SpringData springData = this.springData
		this.virtualDeformerVersion = dataVersion
		System.Int32 dataHash2 = springData.dataHash
		this.springDataHash = dataHash2
		System.Int32 dataVersion2 = springData.dataVersion
		this.springDataVersion = dataVersion2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	MagicaCloth.Define/Error VerifyData()

		MagicaCloth.Define/Error error = base.VerifyData()

		if (error == 0)
		    MagicaCloth.MagicaVirtualDeformer virtualDeformer = this.virtualDeformer
		    ulong local5 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(virtualDeformer, local5) //(Object x, Object y)

		    if (boolean == False)
		        MagicaCloth.MagicaVirtualDeformer virtualDeformer2 = this.virtualDeformer

		        MagicaCloth.Define/Error error2 = virtualDeformer2.VerifyData()

		        if (error2 != 0)
                    goto INSN_183D3A4A2
                endif
		        MagicaCloth.MagicaVirtualDeformer virtualDeformer3 = this.virtualDeformer
		        System.Int32 dataHash = virtualDeformer3.dataHash

		        if (this.virtualDeformerHash == dataHash)
		            System.Int32 dataVersion = virtualDeformer3.dataVersion

		            if (this.virtualDeformerVersion == dataVersion)
		                UnityEngine.Transform centerTransform = this.centerTransform
		                ulong local14 = 0

		                System.Boolean boolean2 = UnityEngine.Object.op_Equality(centerTransform, local14) //(Object x, Object y)

		                if (boolean2 == False)
		                    MagicaCloth.SpringData springData = this.springData
		                    ulong local18 = 0

		                    System.Boolean boolean3 = UnityEngine.Object.op_Equality(springData, local18) //(Object x, Object y)

		                    if (boolean3 == False)

		                        MagicaCloth.Define/Error error3 = springData.VerifyData()

		                        if (error3 != 0)
                                    goto INSN_183D3A4A2
                                endif
		                        System.Int32 dataHash2 = springData.dataHash

		                        if (this.springDataHash == dataHash2)
		                            System.Int32 dataVersion2 = springData.dataVersion
		                            ulong local23 = 0
		                            return local23
		                        endif
                                
		                        return 0x4B1
		                    endif
                            
		                    return 0x4B0
		                endif
                        
		                return 0x44C
		            endif
                    
		            return 702
		        endif
                
		        return 701
		    endif
            

		    INSN_183D3A4A2:
		endif
        
		return error
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	System.String GetInformation()
		ulong local1 = 0

		MagicaCloth.StaticStringBuilder.Clear()

		MagicaCloth.Define/Error error = this.VerifyData()
		System.Int32 local3 = error.value__

		if (error != 0)
		    System.Object[] local4 = new System.Object[1]

		    if (local3 != 100)

		        if ("This mesh spring is in a state error!" != 0)

		            if (local4 == 0)
                        goto INSN_183D39A1C
                    endif
		        endif
                
		        local4[0] = "This mesh spring is in a state error!"

		        System.Text.StringBuilder stringBuilder = MagicaCloth.StaticStringBuilder.AppendLine(local4) //(Object[] args)
		        ulong local7 = 0

		        System.Boolean isPlaying = UnityEngine.Application.isPlaying

		        if (isPlaying != False)
                    goto INSN_183D3957A
                endif
		        System.Object[] local9 = new System.Object[1]

		        if ("Please recreate the mesh spring data." == 0)
                    goto INSN_183D3956E
                endif

		        if ("Please recreate the mesh spring data." == 0)
                    goto INSN_183D39A3C
                endif

		        INSN_183D3956E:

		        INSN_183D3957A:
		          = new [0]

		        if ("Execution stopped." == 0)
                    goto INSN_183D395B6
                endif

		        if ("Execution stopped." == 0)
                    goto INSN_183D39A5C
                endif

		        INSN_183D395B6:

		        System.Text.StringBuilder stringBuilder2 = MagicaCloth.StaticStringBuilder.AppendLine()
		        System.Object[] local12 = new System.Object[1]

		        System.String errorMessage = MagicaCloth.Define.GetErrorMessage()

		        if (errorMessage == 0)
                    goto INSN_183D3963D
                endif

		        if (errorMessage == 0)
                    goto INSN_183D39A7C
                endif

		        INSN_183D3963D:
		        local12[0] = errorMessage
		    else
		        System.Int32 100 = 100

		        System.String errorMessage2 = MagicaCloth.Define.GetErrorMessage(100) //(Error err)

		        if (errorMessage2 != 0)

		            if (errorMessage2 == 0)
                        goto INSN_183D39A9C
                    endif
		        endif
                
		    endif
            
		    System.Object[] local17 = new System.Object[2]

		    if ("Active: " == 0)
                goto INSN_183D39701
            endif

		    if ("Active: " == 0)
                goto INSN_183D39AC2
            endif

		    INSN_183D39701:
		    local17[0] = "Active: "
		    MagicaCloth.RuntimeStatus status = this.status

		    System.Boolean isActive = status.IsActive

		    if (isActive == False)
                goto INSN_183D39763
            endif

		    if (isActive == False)
                goto INSN_183D39AE2
            endif

		    INSN_183D39763:
		    local17[1] = isActive

		    System.Text.StringBuilder stringBuilder3 = MagicaCloth.StaticStringBuilder.AppendLine(local17) //(Object[] args)
		    System.Object[] local23 = new System.Object[1]
		    System.Boolean IsVisible = this.<IsVisible>k__BackingField

		    System.String string = System.String.Format("Visible: {0}", local23) //(String format, Object arg0)

		    if (string == 0)
                goto INSN_183D3980C
            endif

		    if (string == 0)
                goto INSN_183D39B02
            endif

		    INSN_183D3980C:
		    local23[0] = string

		    System.Text.StringBuilder stringBuilder4 = MagicaCloth.StaticStringBuilder.AppendLine(local23) //(Object[] args)
		    System.Object[] local29 = new System.Object[1]

		    System.Boolean isCalculate = base.IsCalculate

		    System.String string2 = System.String.Format("Calculation:{0}", isCalculate) //(String format, Object arg0)

		    if (string2 == 0)
                goto INSN_183D3989D
            endif

		    if (string2 == 0)
                goto INSN_183D39B22
            endif

		    INSN_183D3989D:
		    local29[0] = string2

		    System.Text.StringBuilder stringBuilder5 = MagicaCloth.StaticStringBuilder.AppendLine(local29) //(Object[] args)
		    System.Object[] local36 = new System.Object[2]

		    if ("Use Deformer Vertex: " == 0)
                goto INSN_183D39908
            endif

		    if ("Use Deformer Vertex: " == 0)
                goto INSN_183D39B42
            endif

		    INSN_183D39908:
		    local36[0] = "Use Deformer Vertex: "
		    MagicaCloth.SpringData springData = this.springData
		    ulong local39 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(springData, local39) //(Object x, Object y)

		    if (boolean != False)
                goto INSN_183D3998C
            endif
		    MagicaCloth.SpringData springData2 = this.springData

		    System.Int32 useVertexCount = springData2.UseVertexCount

		    INSN_183D3998C:
		    ulong local44 = 0

		    if (local45 == 0)
                goto INSN_183D399C3
            endif

		    if (local45 == 0)
                goto INSN_183D39B62
            endif

		    INSN_183D399C3:
		    local36[1] = local45
		endif
        

		System.Text.StringBuilder stringBuilder6 = MagicaCloth.StaticStringBuilder.Append(local36) //(Object[] args)
		ulong local48 = 0

		System.String string3 = MagicaCloth.StaticStringBuilder.ToString()
		return string3
		throw new System.NullReferenceException()

		INSN_183D39A1C:

		INSN_183D39A3C:

		INSN_183D39A5C:

		INSN_183D39A7C:

		INSN_183D39A9C:

		INSN_183D39AC2:

		INSN_183D39AE2:

		INSN_183D39B02:

		INSN_183D39B22:

		INSN_183D39B42:

		INSN_183D39B62:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	System.Void VerifyDeformer()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	System.Void ReplaceBone(System.Collections.Generic.Dictionary`2<UnityEngine.Transform,UnityEngine.Transform> boneReplaceDict)
		UnityEngine.Transform centerTransform = this.centerTransform

		System.Boolean boolean = UnityEngine.Object.op_Implicit(centerTransform) //(Object exists)

		if (boolean != False)
		    UnityEngine.Transform centerTransform2 = this.centerTransform

		    UnityEngine.Transform replaceBone = MagicaCloth.MeshUtility.GetReplaceBone(centerTransform2, boneReplaceDict) //(Transform now, Dictionary`2 boneReplaceDict)
		    this.centerTransform = replaceBone
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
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
		UnityEngine.Transform centerTransform = this.centerTransform
		ulong local9 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(centerTransform, local9) //(Object x, Object y)

		if (boolean == False)

		    UnityEngine.Vector3 position = .position
		    System.Single single = position.z

		    .Add()

		    UnityEngine.Vector3 forward = .forward
		    System.Single single2 = forward.z

		    .Add()

		    UnityEngine.Vector3 up = .up
		    System.Single single3 = up.z

		    .Add()
		else
		    ulong local20 = 0
		endif
        
		return local20
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	System.Collections.Generic.List`1<System.Int32> GetEditorTriangleList()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	System.Collections.Generic.List`1<System.Int32> GetEditorLineList()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	System.Collections.Generic.List`1<System.Int32> GetSelectionList()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	System.Collections.Generic.List`1<System.Int32> GetUseList()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	System.Collections.Generic.List`1<MagicaCloth.ShareDataObject> GetAllShareDataObject()

		if (constant1 == 0)
		endif
        

		System.Collections.Generic.List`1<MagicaCloth.ShareDataObject> allShareDataObject = base.GetAllShareDataObject()
		MagicaCloth.SpringData springData = this.springData

		allShareDataObject.Add(springData) //(T item)
		return allShareDataObject
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	MagicaCloth.ShareDataObject DuplicateShareDataObject(MagicaCloth.ShareDataObject source)

		MagicaCloth.ShareDataObject shareDataObject = base.DuplicateShareDataObject(source) //(ShareDataObject source)
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(shareDataObject, local5) //(Object x, Object y)

		if (boolean == False)

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(this, source) //(Object x, Object y)

		    if (boolean2 == False)
		        ulong local9 = 0
		        return local9
		    endif
            

		    MagicaCloth.SpringData springData = MagicaCloth.ShareDataObject.Clone<MagicaCloth.SpringData>()
		    this.springData = springData
		    return springData
		endif
        
		return shareDataObject



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	System.Void ResetParams()
		MagicaCloth.ClothParams clothParams = this.clothParams

		clothParams.SetRadius(0.019999999552965164, 0.019999999552965164) //(Single sval, Single eval)
		MagicaCloth.ClothParams clothParams2 = this.clothParams
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0

		clothParams2.SetMass(1, 1, local6, local5, local4) //(Single sval, Single eval, Boolean useEval, Single cval, Boolean useCval)
		MagicaCloth.ClothParams clothParams3 = this.clothParams
		ulong local8 = 0

		clothParams3.SetGravity(local8, -9.800000190734863, -9.800000190734863) //(Boolean sw, Single sval, Single eval)
		MagicaCloth.ClothParams clothParams4 = this.clothParams

		clothParams4.SetDrag(True, 0.009999999776482582, 0.009999999776482582) //(Boolean sw, Single sval, Single eval)
		MagicaCloth.ClothParams clothParams5 = this.clothParams

		clothParams5.SetMaxVelocity(True, 3, 3) //(Boolean sw, Single sval, Single eval)
		MagicaCloth.ClothParams clothParams6 = this.clothParams

		clothParams6.SetWorldInfluence(10, 0.5, 1) //(Single maxspeed, Single moveval, Single rotval)
		MagicaCloth.ClothParams clothParams7 = this.clothParams
		ulong local13 = 0

		clothParams7.SetTeleport(local13, 0.20000000298023224, 45, local4) //(Boolean sw, Single distance, Single rotation, TeleportMode mode)
		MagicaCloth.ClothParams clothParams8 = this.clothParams
		ulong local15 = 0

		clothParams8.SetClampDistanceRatio(local15, 0.10000000149011612, 1.0499999523162842, local16) //(Boolean sw, Single minval, Single maxval, Single influence)
		MagicaCloth.ClothParams clothParams9 = this.clothParams

		clothParams9.SetClampPositionLength(True, 0.10000000149011612, 0.10000000149011612, local21, local20, local19, local18) //(Boolean sw, Single sval, Single eval, Single ratioX, Single ratioY, Single ratioZ, Single influence)
		MagicaCloth.ClothParams clothParams10 = this.clothParams
		ulong local23 = 0

		clothParams10.SetClampRotationAngle(local23, 30, 30, local24) //(Boolean sw, Single sval, Single eval, Single influence)
		MagicaCloth.ClothParams clothParams11 = this.clothParams

		clothParams11.SetRestoreDistance(1, 1) //(Single influence, Single structStiffness)
		MagicaCloth.ClothParams clothParams12 = this.clothParams

		clothParams12.SetRestoreRotation()
		MagicaCloth.ClothParams clothParams13 = this.clothParams

		clothParams13.SetSpring(True, 0.019999999552965164, 0.14000000059604645, local34, local33, local32, local31) //(Boolean sw, Single power, Single r, Single sclx, Single scly, Single sclz, Single intensity)
		MagicaCloth.ClothParams clothParams14 = this.clothParams
		ulong local36 = 0

		clothParams14.SetSpringDirectionAtten(1, local36, 0.6000000238418579) //(Single sval, Single eval, Single cval)
		MagicaCloth.ClothParams clothParams15 = this.clothParams
		ulong local38 = 0

		clothParams15.SetSpringDistanceAtten(1, local38, 0.4000000059604645) //(Single sval, Single eval, Single cval)
		MagicaCloth.ClothParams clothParams16 = this.clothParams
		ulong local41 = 0

		clothParams16.SetAdjustRotation(local41, 5) //(AdjustMode amode, Single power)
		MagicaCloth.ClothParams clothParams17 = this.clothParams
		ulong local43 = 0

		clothParams17.SetTriangleBend(local43, 0.029999999329447746, 0.029999999329447746) //(Boolean sw, Single sval, Single eval)
		MagicaCloth.ClothParams clothParams18 = this.clothParams
		ulong local45 = 0

		clothParams18.SetVolume(local45, 0.05000000074505806, 0.5, local46) //(Boolean sw, Single maxLength, Single stiffness, Single shear)
		MagicaCloth.ClothParams clothParams19 = this.clothParams
		ulong local48 = 0

		clothParams19.SetCollision(local48, 0.10000000149011612, 0.029999999329447746) //(Boolean sw, Single dynamicFriction, Single staticFriction)
		MagicaCloth.ClothParams clothParams20 = this.clothParams
		ulong local50 = 0
		ulong local51 = 0

		clothParams20.SetExternalForce(0.20000000298023224, local51, local50) //(Single massInfluence, Single windInfluence, Single windRandomScale)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshSpring
	System.Void .ctor()

		base..ctor()
		return


