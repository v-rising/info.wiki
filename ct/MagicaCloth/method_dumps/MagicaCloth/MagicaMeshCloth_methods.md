Type: MagicaMeshCloth


	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	MagicaCloth.ComponentType GetComponentType()
		return 0x7D0



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	System.Int32 GetDataHash()

		System.Int32 dataHash = base.GetDataHash()
		MagicaCloth.MagicaVirtualDeformer virtualDeformer = this.virtualDeformer

		System.Int32 dataHash2 = virtualDeformer.GetDataHash()
		dataHash2 += dataHash
		return dataHash2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	MagicaCloth.VirtualMeshDeformer get_Deformer()
		MagicaCloth.MagicaVirtualDeformer virtualDeformer = this.virtualDeformer
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(virtualDeformer, local3) //(Object x, Object y)

		if (boolean == False)
		    ulong local5 = 0
		    return local5
		endif
        
		MagicaCloth.MagicaVirtualDeformer virtualDeformer2 = this.virtualDeformer

		MagicaCloth.VirtualMeshDeformer deformer = virtualDeformer2.Deformer
		return deformer
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	System.Void Reset()

		base..ctor()

		this.ResetParams()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	System.Void OnValidate()

		base.OnValidate()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	System.Void OnInit()

		base.OnInit()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	System.Void OnActive()

		base.OnActive()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	System.Void OnInactive()

		base.OnInactive()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	System.Void OnDispose()

		base.OnDispose()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	System.UInt32 UserFlag(System.Int32 index)
		ulong local2 = 0
		return local2



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	UnityEngine.Transform UserTransform(System.Int32 index)
		ulong local2 = 0
		return local2



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	Unity.Mathematics.float3 UserTransformLocalPosition(System.Int32 vindex)
		this. = local3
		return this



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	Unity.Mathematics.quaternion UserTransformLocalRotation(System.Int32 vindex)
		Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity
		this. = identity
		return this



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	System.Boolean IsRequiresDeformer()
		return True



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	MagicaCloth.BaseMeshDeformer GetDeformer()

		MagicaCloth.VirtualMeshDeformer deformer = this.Deformer
		return deformer



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	MagicaCloth.MeshData GetMeshData()

		MagicaCloth.VirtualMeshDeformer deformer = this.Deformer

		RootMotion.FinalIK.IKSolver/Point[] points = deformer.GetPoints()
		return points
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	System.Void WorkerInit()

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerCompute compute = instance.Compute
		MagicaCloth.MeshParticleWorker MeshParticleWorker = compute.<MeshParticleWorker>k__BackingField

		MagicaCloth.MagicaPhysicsManager instance2 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerMeshData mesh = instance2.Mesh

		MagicaCloth.VirtualMeshDeformer deformer = this.Deformer
		System.Int32 MeshIndex = deformer.<MeshIndex>k__BackingField

		MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo virtualMeshInfo = .GetVirtualMeshInfo()
		MagicaCloth.ClothData clothData = this.clothData
		ulong local14 = 0
		ulong local15 = 0
		MagicaCloth.ChunkData vertexChunk = virtualMeshInfo.vertexChunk
		System.Int32 32 = 32

		System.Int32 vertexUseCount = clothData.VertexUseCount

		if (local15 < vertexUseCount)
		    System.Int32 startIndex = this.particleChunk.startIndex
		    startIndex += local14
		    System.Collections.Generic.List`1<System.Int32> useVertexList = clothData.useVertexList
		    ulong local21 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    System.Int32 teamId = this.teamId
		    MeshIndex += vertexChunk

		    MeshParticleWorker.Add(teamId, MeshIndex, startIndex) //(Int32 group, Int32 vindex, Int32 pindex)
		    local14 += 1
		     += 4
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	System.Void SetDeformerUseVertex(System.Boolean sw, MagicaCloth.BaseMeshDeformer deformer)
		MagicaCloth.ClothData clothData = this.clothData
		ulong local4 = 0

		System.Int32 vertexUseCount = clothData.VertexUseCount

		if (local4 < vertexUseCount)
		    MagicaCloth.ClothData clothData2 = this.clothData

		    System.Boolean isInvalidVertex = clothData2.IsInvalidVertex(local4) //(Int32 vindex)

		    if (isInvalidVertex == False)
		        System.Collections.Generic.List`1<System.Int32> useVertexList = clothData.useVertexList
		        MagicaCloth.ClothData clothData3 = this.clothData

		        System.Boolean isMoveVertex = clothData3.IsMoveVertex(local4) //(Int32 vindex)
		        System.Boolean local14 = isMoveVertex == False

		        if (sw == False)

		            System.Boolean boolean = deformer.RemoveUseVertex(isInvalidVertex, local14) //(Int32 vindex, Boolean fix)
		            local4 += 1
		        endif
                

		        System.Boolean boolean2 = deformer.AddUseVertex(isInvalidVertex, local14) //(Int32 vindex, Boolean fix)
		    endif
            
		    local4 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	System.Void ChangeUseUnityPhysics(System.Boolean sw)

		base.ChangeUseUnityPhysics(sw) //(Boolean sw)
		MagicaCloth.MagicaVirtualDeformer virtualDeformer = this.virtualDeformer

		if (virtualDeformer != 0)
		    System.Int32 useUnityPhysicsCount = virtualDeformer.useUnityPhysicsCount
		    sw += useUnityPhysicsCount
		    virtualDeformer.useUnityPhysicsCount = sw

		    UnityEngine.Debug.Assert(sw) //(Boolean condition)
		    MagicaCloth.RuntimeStatus status = virtualDeformer.status

		    System.Boolean isActive = status.IsActive

		    if (isActive != False)
		        System.Boolean local9 =  > 0

		        if (local9 != )
		            virtualDeformer.nowUseUnityPhysics = local9

		            virtualDeformer.ChangeUseUnityPhysics(local9) //(Boolean sw)
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	System.Int32 GetVersion()
		return 6



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	System.Int32 GetErrorVersion()
		return 3



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	System.Void CreateVerifyData()

		base.CreateVerifyData()
		MagicaCloth.MagicaVirtualDeformer virtualDeformer = this.virtualDeformer
		System.Int32 dataHash = virtualDeformer.dataHash
		this.virtualDeformerHash = dataHash
		System.Int32 dataVersion = virtualDeformer.dataVersion
		this.virtualDeformerVersion = dataVersion
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	MagicaCloth.Define/Error VerifyData()

		if (constant1 == 0)
		endif
        

		MagicaCloth.Define/Error error = base.VerifyData()

		if (error != 0)
            goto INSN_183B23D0C
        endif
		MagicaCloth.ClothData clothData = this.clothData
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(clothData, local5) //(Object x, Object y)

		if (boolean != False)
            goto INSN_183B23D02
        endif
		MagicaCloth.MagicaVirtualDeformer virtualDeformer = this.virtualDeformer
		ulong local9 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(virtualDeformer, local9) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_183B23CF2
        endif
		MagicaCloth.MagicaVirtualDeformer virtualDeformer2 = this.virtualDeformer

		MagicaCloth.Define/Error error2 = virtualDeformer2.VerifyData()

		if (error2 != 0)
            goto INSN_183B23D07
        endif
		MagicaCloth.MagicaVirtualDeformer virtualDeformer3 = this.virtualDeformer
		System.Int32 dataHash = virtualDeformer3.dataHash

		if (this.virtualDeformerHash != dataHash)
            goto INSN_183B23CE2
        endif
		System.Int32 dataVersion = virtualDeformer3.dataVersion
		ulong local16 = 0
		return local16

		INSN_183B23CE2:
		return 701

		INSN_183B23CF2:
		return 700

		INSN_183B23D02:

		INSN_183B23D07:

		INSN_183B23D0C:
		return 300
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	System.String GetInformation()
		ulong local1 = 0

		MagicaCloth.StaticStringBuilder.Clear()

		MagicaCloth.Define/Error error = this.VerifyData()
		System.Int32 local3 = error.value__

		if (error != 0)
		    System.Int64 local4 = 1
		    System.Object[] local5 = new System.Object[1]

		    if (local3 != 100)

		        if ("This mesh cloth is in a state error!" != 0)

		            if (local5 == 0)
                        goto INSN_183B22CF5
                    endif
		        endif
                
		        local5[0] = "This mesh cloth is in a state error!"

		        System.Text.StringBuilder stringBuilder = MagicaCloth.StaticStringBuilder.AppendLine(local5) //(Object[] args)
		        ulong local8 = 0

		        System.Boolean isPlaying = UnityEngine.Application.isPlaying
		        System.Int64 local10 = 1

		        if (isPlaying != False)
                    goto INSN_183B22038
                endif
		        System.Object[] local11 = new System.Object[1]

		        if ("Please recreate the cloth data." == 0)
                    goto INSN_183B2202C
                endif

		        if ("Please recreate the cloth data." == 0)
                    goto INSN_183B22D15
                endif

		        INSN_183B2202C:

		        INSN_183B22038:
		          = new [0]

		        if ("Execution stopped." == 0)
                    goto INSN_183B22074
                endif

		        if ("Execution stopped." == 0)
                    goto INSN_183B22D35
                endif

		        INSN_183B22074:

		        System.Text.StringBuilder stringBuilder2 = MagicaCloth.StaticStringBuilder.AppendLine()
		        System.Int64 local14 = 1
		        System.Object[] local15 = new System.Object[1]

		        System.String errorMessage = MagicaCloth.Define.GetErrorMessage()

		        if (errorMessage == 0)
                    goto INSN_183B220FB
                endif

		        if (errorMessage == 0)
                    goto INSN_183B22D55
                endif

		        INSN_183B220FB:
		        local15[0] = errorMessage
		    else
		        System.Int32 100 = 100

		        System.String errorMessage2 = MagicaCloth.Define.GetErrorMessage(100) //(Error err)

		        if (errorMessage2 != 0)

		            if (errorMessage2 == 0)
                        goto INSN_183B22D75
                    endif
		        endif
                
		    endif
            
		    MagicaCloth.ClothData clothData = this.clothData
		    System.Int64 local21 = 2
		    System.Object[] local22 = new System.Object[2]

		    if ("Active: " == 0)
                goto INSN_183B221C3
            endif

		    if ("Active: " == 0)
                goto INSN_183B22D9B
            endif

		    INSN_183B221C3:
		    local22[0] = "Active: "
		    MagicaCloth.RuntimeStatus status = this.status

		    System.Boolean isActive = status.IsActive

		    if (local26 == False)
                goto INSN_183B22223
            endif

		    if (local26 == False)
                goto INSN_183B22DBB
            endif

		    INSN_183B22223:
		    local22[1] = local26

		    System.Text.StringBuilder stringBuilder3 = MagicaCloth.StaticStringBuilder.AppendLine(local22) //(Object[] args)
		    System.Int64 local29 = 1
		    System.Object[] local30 = new System.Object[1]

		    System.String string = System.String.Format("Visible: {0}", local32) //(String format, Object arg0)

		    if (string == 0)
                goto INSN_183B222CB
            endif

		    if (string == 0)
                goto INSN_183B22DDB
            endif

		    INSN_183B222CB:
		    local30[0] = string

		    System.Text.StringBuilder stringBuilder4 = MagicaCloth.StaticStringBuilder.AppendLine(local30) //(Object[] args)
		    System.Int64 local37 = 1
		    System.Object[] local38 = new System.Object[1]
		    System.Boolean local39 =  == 1

		    System.String string2 = System.String.Format("Calculation:{0}", local40) //(String format, Object arg0)

		    if (string2 == 0)
                goto INSN_183B22356
            endif

		    if (string2 == 0)
                goto INSN_183B22DFB
            endif

		    INSN_183B22356:
		    local38[0] = string2

		    System.Text.StringBuilder stringBuilder5 = MagicaCloth.StaticStringBuilder.AppendLine(local38) //(Object[] args)
		    System.Int64 local45 = 2
		    System.Object[] local46 = new System.Object[2]

		    if ("Vertex: " == 0)
                goto INSN_183B223C1
            endif

		    if ("Vertex: " == 0)
                goto INSN_183B22E1B
            endif

		    INSN_183B223C1:
		    local46[0] = "Vertex: "

		    System.Int32 vertexUseCount = clothData.VertexUseCount

		    if (local49 == 0)
                goto INSN_183B22420
            endif

		    if (local49 == 0)
                goto INSN_183B22E3B
            endif

		    INSN_183B22420:
		    local46[1] = local49

		    System.Text.StringBuilder stringBuilder6 = MagicaCloth.StaticStringBuilder.AppendLine(local46) //(Object[] args)
		    System.Int64 local52 = 2
		    System.Object[] local53 = new System.Object[2]

		    if ("Clamp Distance: " == 0)
                goto INSN_183B2248B
            endif

		    if ("Clamp Distance: " == 0)
                goto INSN_183B22E5B
            endif

		    INSN_183B2248B:
		    local53[0] = "Clamp Distance: "

		    System.Int32 clampDistanceConstraintCount = clothData.ClampDistanceConstraintCount

		    if (local56 == 0)
                goto INSN_183B224E1
            endif

		    if (local56 == 0)
                goto INSN_183B22E7B
            endif

		    INSN_183B224E1:
		    local53[1] = local56

		    System.Text.StringBuilder stringBuilder7 = MagicaCloth.StaticStringBuilder.AppendLine(local53) //(Object[] args)
		    System.Int64 local59 = 2
		    System.Object[] local60 = new System.Object[2]

		    if ("Clamp Position: " == 0)
                goto INSN_183B2254C
            endif

		    if ("Clamp Position: " == 0)
                goto INSN_183B22E9B
            endif

		    INSN_183B2254C:
		    local60[0] = "Clamp Position: "
		    MagicaCloth.ClothParams clothParams = this.clothParams

		    if (clothParams.useClampPositionLength == False)
                goto INSN_183B22587
            endif

		    System.Int32 vertexUseCount2 = clothData.VertexUseCount

		    INSN_183B22587:

		    if (local65 == 0)
                goto INSN_183B225BC
            endif

		    if (local65 == 0)
                goto INSN_183B22EBB
            endif

		    INSN_183B225BC:
		    local60[1] = local65

		    System.Text.StringBuilder stringBuilder8 = MagicaCloth.StaticStringBuilder.AppendLine(local60) //(Object[] args)
		    System.Int64 local68 = 4
		    System.Object[] local69 = new System.Object[4]

		    if ("Clamp Rotation: " == 0)
                goto INSN_183B22645
            endif

		    if ("Clamp Rotation: " == 0)
                goto INSN_183B22EDB
            endif

		    INSN_183B22645:
		    local69[0] = "Clamp Rotation: "

		    System.Int32 clampRotationConstraintRootCount = clothData.ClampRotationConstraintRootCount

		    if (local72 == 0)
                goto INSN_183B2269B
            endif

		    if (local72 == 0)
                goto INSN_183B22EFB
            endif

		    INSN_183B2269B:
		    local69[1] = local72

		    if (" - " == 0)
                goto INSN_183B226DF
            endif

		    if (" - " == 0)
                goto INSN_183B22F1B
            endif

		    INSN_183B226DF:
		    local69[2] = " - "

		    System.Int32 clampRotationConstraintDataCount = clothData.ClampRotationConstraintDataCount

		    if (local75 == 0)
                goto INSN_183B22735
            endif

		    if (local75 == 0)
                goto INSN_183B22F3B
            endif

		    INSN_183B22735:
		    local69[3] = local75

		    System.Text.StringBuilder stringBuilder9 = MagicaCloth.StaticStringBuilder.AppendLine(local69) //(Object[] args)
		    System.Int64 local78 = 2
		    System.Object[] local79 = new System.Object[2]

		    if ("Struct Distance: " == 0)
                goto INSN_183B227A0
            endif

		    if ("Struct Distance: " == 0)
                goto INSN_183B22F5B
            endif

		    INSN_183B227A0:
		    local79[0] = "Struct Distance: "
		    ulong local80 = 0

		    System.Int32 structDistanceConstraintCount = clothData.StructDistanceConstraintCount
		    structDistanceConstraintCount -= local80

		    if (local82 == 0)
                goto INSN_183B227FB
            endif

		    if (local82 == 0)
                goto INSN_183B22F7B
            endif

		    INSN_183B227FB:
		    local79[1] = local82

		    System.Text.StringBuilder stringBuilder10 = MagicaCloth.StaticStringBuilder.AppendLine(local79) //(Object[] args)
		    System.Int64 local85 = 2
		    System.Object[] local86 = new System.Object[2]

		    if ("Bend Distance: " == 0)
                goto INSN_183B22866
            endif

		    if ("Bend Distance: " == 0)
                goto INSN_183B22F9B
            endif

		    INSN_183B22866:
		    local86[0] = "Bend Distance: "
		    ulong local87 = 0

		    System.Int32 bendDistanceConstraintCount = clothData.BendDistanceConstraintCount
		    bendDistanceConstraintCount -= local87

		    if (local89 == 0)
                goto INSN_183B228C1
            endif

		    if (local89 == 0)
                goto INSN_183B22FBB
            endif

		    INSN_183B228C1:
		    local86[1] = local89

		    System.Text.StringBuilder stringBuilder11 = MagicaCloth.StaticStringBuilder.AppendLine(local86) //(Object[] args)
		    System.Int64 local92 = 2
		    System.Object[] local93 = new System.Object[2]

		    if ("Near Distance: " == 0)
                goto INSN_183B2292C
            endif

		    if ("Near Distance: " == 0)
                goto INSN_183B22FDB
            endif

		    INSN_183B2292C:
		    local93[0] = "Near Distance: "
		    ulong local94 = 0

		    System.Int32 nearDistanceConstraintCount = clothData.NearDistanceConstraintCount
		    nearDistanceConstraintCount -= local94

		    if (local96 == 0)
                goto INSN_183B22987
            endif

		    if (local96 == 0)
                goto INSN_183B22FFB
            endif

		    INSN_183B22987:
		    local93[1] = local96

		    System.Text.StringBuilder stringBuilder12 = MagicaCloth.StaticStringBuilder.AppendLine(local93) //(Object[] args)
		    System.Int64 local99 = 2
		    System.Object[] local100 = new System.Object[2]

		    if ("Restore Rotation: " == 0)
                goto INSN_183B229F2
            endif

		    if ("Restore Rotation: " == 0)
                goto INSN_183B2301B
            endif

		    INSN_183B229F2:
		    local100[0] = "Restore Rotation: "

		    System.Int32 restoreRotationConstraintCount = clothData.RestoreRotationConstraintCount

		    if (local103 == 0)
                goto INSN_183B22A48
            endif

		    if (local103 == 0)
                goto INSN_183B2303B
            endif

		    INSN_183B22A48:
		    local100[1] = local103

		    System.Text.StringBuilder stringBuilder13 = MagicaCloth.StaticStringBuilder.AppendLine(local100) //(Object[] args)
		    System.Int64 local106 = 2
		    System.Object[] local107 = new System.Object[2]

		    if ("Triangle Bend: " == 0)
                goto INSN_183B22AB3
            endif

		    if ("Triangle Bend: " == 0)
                goto INSN_183B2305B
            endif

		    INSN_183B22AB3:
		    local107[0] = "Triangle Bend: "

		    System.Int32 triangleBendConstraintCount = clothData.TriangleBendConstraintCount

		    if (local110 == 0)
                goto INSN_183B22B09
            endif

		    if (local110 == 0)
                goto INSN_183B2307B
            endif

		    INSN_183B22B09:
		    local107[1] = local110

		    System.Text.StringBuilder stringBuilder14 = MagicaCloth.StaticStringBuilder.AppendLine(local107) //(Object[] args)
		    System.Int64 local113 = 2
		    System.Object[] local114 = new System.Object[2]

		    if ("Collider: " == 0)
                goto INSN_183B22B74
            endif

		    if ("Collider: " == 0)
                goto INSN_183B2309B
            endif

		    INSN_183B22B74:
		    local114[0] = "Collider: "
		    MagicaCloth.PhysicsTeamData teamData = this.teamData

		    System.Int32 colliderCount = teamData.ColliderCount

		    if (local118 == 0)
                goto INSN_183B22BD4
            endif

		    if (local118 == 0)
                goto INSN_183B230BB
            endif

		    INSN_183B22BD4:
		    local114[1] = local118

		    System.Text.StringBuilder stringBuilder15 = MagicaCloth.StaticStringBuilder.AppendLine(local114) //(Object[] args)
		    System.Int64 local121 = 2
		    System.Object[] local122 = new System.Object[2]

		    if ("Line Rotation: " == 0)
                goto INSN_183B22C3F
            endif

		    if ("Line Rotation: " == 0)
                goto INSN_183B230DB
            endif

		    INSN_183B22C3F:
		    local122[0] = "Line Rotation: "

		    System.Int32 lineRotationWorkerCount = clothData.LineRotationWorkerCount

		    if (local125 == 0)
                goto INSN_183B22C95
            endif

		    if (local125 == 0)
                goto INSN_183B230FB
            endif

		    INSN_183B22C95:
		    local122[1] = local125
		endif
        

		System.Text.StringBuilder stringBuilder16 = MagicaCloth.StaticStringBuilder.Append(local122) //(Object[] args)
		ulong local128 = 0

		System.String string3 = MagicaCloth.StaticStringBuilder.ToString()
		return string3
		throw new System.NullReferenceException()

		INSN_183B22CF5:

		INSN_183B22D15:

		INSN_183B22D35:

		INSN_183B22D55:

		INSN_183B22D75:

		INSN_183B22D9B:

		INSN_183B22DBB:

		INSN_183B22DDB:

		INSN_183B22DFB:

		INSN_183B22E1B:

		INSN_183B22E3B:

		INSN_183B22E5B:

		INSN_183B22E7B:

		INSN_183B22E9B:

		INSN_183B22EBB:

		INSN_183B22EDB:

		INSN_183B22EFB:

		INSN_183B22F1B:

		INSN_183B22F3B:

		INSN_183B22F5B:

		INSN_183B22F7B:

		INSN_183B22F9B:

		INSN_183B22FBB:

		INSN_183B22FDB:

		INSN_183B22FFB:

		INSN_183B2301B:

		INSN_183B2303B:

		INSN_183B2305B:

		INSN_183B2307B:

		INSN_183B2309B:

		INSN_183B230BB:

		INSN_183B230DB:

		INSN_183B230FB:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	System.Boolean IsValidPointSelect()
		MagicaCloth.SelectionData clothSelection = this.clothSelection
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(clothSelection, local3) //(Object x, Object y)

		if (boolean == False)

		    MagicaCloth.VirtualMeshDeformer deformer = this.Deformer

		    MagicaCloth.MeshData meshData = deformer.MeshData

		    System.Int32 childCount = meshData.ChildCount
		    MagicaCloth.SelectionData clothSelection2 = this.clothSelection

		    System.Int32 deformerCount = clothSelection2.DeformerCount

		    if (childCount == deformerCount)
		        return True
		    endif
            
		    ulong local13 = 0
		    return local13
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	System.Int32 GetEditorPositionNormalTangent(System.Collections.Generic.List`1<UnityEngine.Vector3>& wposList, System.Collections.Generic.List`1<UnityEngine.Vector3>& wnorList, System.Collections.Generic.List`1<UnityEngine.Vector3>& wtanList)

		MagicaCloth.VirtualMeshDeformer deformer = this.Deformer

		System.Int32 editorPositionNormalTangent = deformer.GetEditorPositionNormalTangent(wposList, wnorList, wtanList) //(List`1& wposList, List`1& wnorList, List`1& wtanList)
		return editorPositionNormalTangent
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	System.Collections.Generic.List`1<System.Int32> GetEditorTriangleList()

		MagicaCloth.VirtualMeshDeformer deformer = this.Deformer

		RootMotion.FinalIK.IKSolver/Point[] points = deformer.GetPoints()
		return points
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	System.Collections.Generic.List`1<System.Int32> GetEditorLineList()

		MagicaCloth.VirtualMeshDeformer deformer = this.Deformer

		RootMotion.FinalIK.IKSolver/Point[] points = deformer.GetPoints()
		return points
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	System.Collections.Generic.List`1<System.Int32> GetSelectionList()
		MagicaCloth.SelectionData clothSelection = this.clothSelection
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(clothSelection, local3) //(Object x, Object y)

		if (boolean != False)
		    MagicaCloth.MagicaVirtualDeformer virtualDeformer = this.virtualDeformer
		    ulong local7 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(virtualDeformer, local7) //(Object x, Object y)

		    if (boolean2 != False)
		        MagicaCloth.MagicaVirtualDeformer virtualDeformer2 = this.virtualDeformer
		        ulong local11 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Inequality(virtualDeformer2, local11) //(Object x, Object y)
		        MagicaCloth.MagicaVirtualDeformer virtualDeformer3 = this.virtualDeformer

		        MagicaCloth.VirtualMeshDeformer deformer = virtualDeformer3.Deformer

		        MagicaCloth.MeshData meshData = deformer.MeshData
		        ulong local18 = 0

		        System.Boolean boolean4 = UnityEngine.Object.op_Inequality(meshData, local18) //(Object x, Object y)

		        if (boolean4 != False)
		            MagicaCloth.SelectionData clothSelection2 = this.clothSelection

		            MagicaCloth.VirtualMeshDeformer deformer2 = this.Deformer

		            MagicaCloth.MeshData meshData2 = deformer2.MeshData

		            MagicaCloth.VirtualMeshDeformer deformer3 = this.Deformer

		            System.Collections.Generic.List`1<MagicaCloth.MeshData> renderDeformerMeshList = deformer3.GetRenderDeformerMeshList()

		            System.Collections.Generic.List`1<System.Int32> selectionData = clothSelection2.GetSelectionData(meshData2, renderDeformerMeshList) //(MeshData meshData, List`1 childMeshDataList)
		            return selectionData
		        endif
                
		        ulong local30 = 0
		        return local30
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	System.Collections.Generic.List`1<System.Int32> GetUseList()
		ulong local1 = 0

		System.Boolean isPlaying = UnityEngine.Application.isPlaying

		if (isPlaying != False)
		    MagicaCloth.MagicaVirtualDeformer virtualDeformer = this.virtualDeformer
		    ulong local5 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(virtualDeformer, local5) //(Object x, Object y)

		    if (boolean != False)
		        MagicaCloth.MagicaVirtualDeformer virtualDeformer2 = this.virtualDeformer
		        ulong local9 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Inequality(virtualDeformer2, local9) //(Object x, Object y)

		        if (boolean2 != False)
		            MagicaCloth.MagicaVirtualDeformer virtualDeformer3 = this.virtualDeformer

		            MagicaCloth.VirtualMeshDeformer deformer = virtualDeformer3.Deformer

		            if (deformer != 0)

		                MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		                MagicaCloth.PhysicsManagerMeshData mesh = instance.Mesh

		                MagicaCloth.VirtualMeshDeformer deformer2 = this.Deformer

		                MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo virtualMeshInfo = .GetVirtualMeshInfo()
		                MagicaCloth.ChunkData vertexChunk = virtualMeshInfo.vertexChunk

		                MagicaCloth.MagicaPhysicsManager instance2 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		                MagicaCloth.PhysicsManagerMeshData mesh2 = instance2.Mesh
		                MagicaCloth.FixedChunkNativeArray`1<System.Byte> virtualVertexUseList = mesh2.virtualVertexUseList
		                System.Collections.Generic.List`1<System.Int32> list = new System.Collections.Generic.List`1<System.Int32>()

		                list..ctor()
		                ulong local28 = 0

		                if (constant37 > 0)
		                    vertexChunk += local28

		                    System.Byte item = virtualVertexUseList.Item

		                    list.Add(item) //(T item)
		                    local28 += 1
		                endwhile
                        
		                goto INSN_183B235B1
                        
		            else
		                ulong local30 = 0
		            endif
                    
		            return local30

		            INSN_183B235B1:
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	System.Collections.Generic.List`1<MagicaCloth.ShareDataObject> GetAllShareDataObject()

		System.Collections.Generic.List`1<MagicaCloth.ShareDataObject> allShareDataObject = base.GetAllShareDataObject()

		MagicaCloth.VirtualMeshDeformer deformer = this.Deformer

		if (deformer != 0)

		    MagicaCloth.VirtualMeshDeformer deformer2 = this.Deformer

		    MagicaCloth.MeshData meshData = deformer2.MeshData

		    allShareDataObject.Add(meshData) //(T item)
		endif
        
		return allShareDataObject
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	MagicaCloth.ShareDataObject DuplicateShareDataObject(MagicaCloth.ShareDataObject source)

		MagicaCloth.ShareDataObject shareDataObject = base.DuplicateShareDataObject(source) //(ShareDataObject source)
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(shareDataObject, local5) //(Object x, Object y)

		if (boolean == False)

		    MagicaCloth.VirtualMeshDeformer deformer = this.Deformer

		    MagicaCloth.MeshData meshData = deformer.MeshData

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(meshData, source) //(Object x, Object y)

		    if (boolean2 == False)
		        ulong local12 = 0
		        return local12
		    endif
            

		    MagicaCloth.VirtualMeshDeformer deformer2 = this.Deformer

		    MagicaCloth.VirtualMeshDeformer deformer3 = this.Deformer

		    MagicaCloth.MeshData meshData2 = deformer3.MeshData

		    MagicaCloth.MeshData meshData3 = MagicaCloth.ShareDataObject.Clone<MagicaCloth.MeshData>(meshData2) //(T source)

		    deformer2.MeshData = meshData3

		    MagicaCloth.VirtualMeshDeformer deformer4 = this.Deformer

		    RootMotion.FinalIK.IKSolver/Point[] points = deformer4.GetPoints()
		    return points
		endif
        
		return shareDataObject
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	System.Void ResetParams()
		MagicaCloth.ClothParams clothParams = this.clothParams

		clothParams.SetRadius(0.019999999552965164, 0.019999999552965164) //(Single sval, Single eval)
		MagicaCloth.ClothParams clothParams2 = this.clothParams
		ulong local4 = 0

		clothParams2.SetMass()
		MagicaCloth.ClothParams clothParams3 = this.clothParams

		clothParams3.SetGravity(True, -9.800000190734863, -9.800000190734863) //(Boolean sw, Single sval, Single eval)
		MagicaCloth.ClothParams clothParams4 = this.clothParams

		clothParams4.SetDrag(True, 0.009999999776482582, 0.009999999776482582) //(Boolean sw, Single sval, Single eval)
		MagicaCloth.ClothParams clothParams5 = this.clothParams

		clothParams5.SetMaxVelocity(True, 3, 3) //(Boolean sw, Single sval, Single eval)
		MagicaCloth.ClothParams clothParams6 = this.clothParams

		clothParams6.SetWorldInfluence(10, 0.5, 1) //(Single maxspeed, Single moveval, Single rotval)
		MagicaCloth.ClothParams clothParams7 = this.clothParams
		ulong local12 = 0

		clothParams7.SetTeleport(local12, 0.20000000298023224, 45, local4) //(Boolean sw, Single distance, Single rotation, TeleportMode mode)
		MagicaCloth.ClothParams clothParams8 = this.clothParams

		clothParams8.SetClampDistanceRatio(True, 0.5, 1.2000000476837158, local14) //(Boolean sw, Single minval, Single maxval, Single influence)
		MagicaCloth.ClothParams clothParams9 = this.clothParams
		ulong local16 = 0
		ulong local17 = 0

		clothParams9.SetClampPositionLength(local17, local16, 0.4000000059604645, local21, local20, local19, local18) //(Boolean sw, Single sval, Single eval, Single ratioX, Single ratioY, Single ratioZ, Single influence)
		MagicaCloth.ClothParams clothParams10 = this.clothParams
		ulong local23 = 0

		clothParams10.SetClampRotationAngle(local23, 30, 30, local24) //(Boolean sw, Single sval, Single eval, Single influence)
		MagicaCloth.ClothParams clothParams11 = this.clothParams

		clothParams11.SetRestoreDistance(1, 1) //(Single influence, Single structStiffness)
		MagicaCloth.ClothParams clothParams12 = this.clothParams
		ulong local28 = 0
		ulong local29 = 0

		clothParams12.SetRestoreRotation(local29, 0.009999999776482582, local28, local30) //(Boolean sw, Single sval, Single eval, Single influence)
		MagicaCloth.ClothParams clothParams13 = this.clothParams
		ulong local32 = 0
		ulong local34 = 0
		ulong local36 = 0

		clothParams13.SetSpring(local36, local34, local32, local38, local37, local35, local33) //(Boolean sw, Single power, Single r, Single sclx, Single scly, Single sclz, Single intensity)
		MagicaCloth.ClothParams clothParams14 = this.clothParams
		ulong local41 = 0
		ulong local42 = 0

		clothParams14.SetAdjustRotation(local42, local41) //(AdjustMode amode, Single power)
		MagicaCloth.ClothParams clothParams15 = this.clothParams

		clothParams15.SetTriangleBend(True, 0.8999999761581421, 0.8999999761581421) //(Boolean sw, Single sval, Single eval)
		MagicaCloth.ClothParams clothParams16 = this.clothParams
		ulong local45 = 0

		clothParams16.SetVolume(local45, 0.05000000074505806, 0.5, local46) //(Boolean sw, Single maxLength, Single stiffness, Single shear)
		MagicaCloth.ClothParams clothParams17 = this.clothParams
		ulong local48 = 0

		clothParams17.SetCollision(local48, 0.10000000149011612, 0.029999999329447746) //(Boolean sw, Single dynamicFriction, Single staticFriction)
		MagicaCloth.ClothParams clothParams18 = this.clothParams

		clothParams18.SetExternalForce(0.30000001192092896, 1, 0.699999988079071) //(Single massInfluence, Single windInfluence, Single windRandomScale)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	System.Void .ctor()

		base..ctor()
		return


