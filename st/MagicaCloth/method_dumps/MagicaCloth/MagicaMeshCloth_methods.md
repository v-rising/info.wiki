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

		MagicaCloth.Define/Error error = base.VerifyData()

		if (error == 0)
		    MagicaCloth.ClothData clothData = this.clothData
		    ulong local5 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(clothData, local5) //(Object x, Object y)

		    if (boolean == False)
		        MagicaCloth.MagicaVirtualDeformer virtualDeformer = this.virtualDeformer
		        ulong local9 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Equality(virtualDeformer, local9) //(Object x, Object y)

		        if (boolean2 == False)
		            MagicaCloth.MagicaVirtualDeformer virtualDeformer2 = this.virtualDeformer

		            MagicaCloth.Define/Error error2 = virtualDeformer2.VerifyData()

		            if (error2 != 0)
                        goto INSN_181FB6EB7
                    endif
		            MagicaCloth.MagicaVirtualDeformer virtualDeformer3 = this.virtualDeformer
		            System.Int32 dataHash = virtualDeformer3.dataHash

		            if (this.virtualDeformerHash == dataHash)
		                System.Int32 dataVersion = virtualDeformer3.dataVersion
		                ulong local16 = 0
		                return local16
		            endif
                    
		            return 701
		        endif
                
		        return 700
		    endif
            

		    INSN_181FB6EB7:
		endif
        
		return error
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	System.String GetInformation()

		if (constant1 == 0)
		endif
        
		ulong local1 = 0

		MagicaCloth.StaticStringBuilder.Clear()

		MagicaCloth.Define/Error error = this.VerifyData()
		System.Int32 local3 = error.value__

		if (error == 0)
            goto INSN_181FB532E
        endif
		System.Int64 local4 = 1
		System.Object[] local5 = new System.Object[1]

		if (local3 == 100)
            goto INSN_181FB52EF
        endif

		if ("This mesh cloth is in a state error!" == 0)
            goto INSN_181FB5148
        endif

		if (local5 == 0)
            goto INSN_181FB5EA5
        endif

		INSN_181FB5148:
		local5[0] = "This mesh cloth is in a state error!"

		System.Text.StringBuilder stringBuilder = MagicaCloth.StaticStringBuilder.AppendLine(local5) //(Object[] args)
		ulong local8 = 0

		System.Boolean isPlaying = UnityEngine.Application.isPlaying
		System.Int64 local10 = 1

		if (isPlaying != False)
            goto INSN_181FB51E8
        endif
		System.Object[] local11 = new System.Object[1]

		if ("Please recreate the cloth data." == 0)
            goto INSN_181FB51DC
        endif

		if ("Please recreate the cloth data." == 0)
            goto INSN_181FB5EC5
        endif

		INSN_181FB51DC:

		INSN_181FB51E8:
		  = new [0]

		if ("Execution stopped." == 0)
            goto INSN_181FB5224
        endif

		if ("Execution stopped." == 0)
            goto INSN_181FB5EE5
        endif

		INSN_181FB5224:

		System.Text.StringBuilder stringBuilder2 = MagicaCloth.StaticStringBuilder.AppendLine()
		System.Int64 local14 = 1
		System.Object[] local15 = new System.Object[1]

		System.String errorMessage = MagicaCloth.Define.GetErrorMessage()

		if (errorMessage == 0)
            goto INSN_181FB52AB
        endif

		if (errorMessage == 0)
            goto INSN_181FB5F05
        endif

		INSN_181FB52AB:
		local15[0] = errorMessage

		INSN_181FB52EF:
		System.Int32 100 = 100

		System.String errorMessage2 = MagicaCloth.Define.GetErrorMessage(100) //(Error err)

		if (errorMessage2 == 0)
            goto INSN_181FB5322
        endif

		if (errorMessage2 == 0)
            goto INSN_181FB5F25
        endif

		INSN_181FB5322:

		INSN_181FB532E:
		MagicaCloth.ClothData clothData = this.clothData
		  = new [0]

		if ("Active: " == 0)
            goto INSN_181FB5373
        endif

		if ("Active: " == 0)
            goto INSN_181FB5F4B
        endif

		INSN_181FB5373:
		MagicaCloth.RuntimeStatus status = this.status

		System.Boolean isActive = status.IsActive

		if (local25 == False)
            goto INSN_181FB53D3
        endif

		if (local25 == False)
            goto INSN_181FB5F6B
        endif

		INSN_181FB53D3:
		local25.m_value = local25

		System.Text.StringBuilder stringBuilder3 = MagicaCloth.StaticStringBuilder.AppendLine()
		System.Int64 local28 = 1
		System.Object[] local29 = new System.Object[1]

		System.String string = System.String.Format("Visible: {0}", local31) //(String format, Object arg0)

		if (string == 0)
            goto INSN_181FB547B
        endif

		if (string == 0)
            goto INSN_181FB5F8B
        endif

		INSN_181FB547B:
		local29[0] = string

		System.Text.StringBuilder stringBuilder4 = MagicaCloth.StaticStringBuilder.AppendLine(local29) //(Object[] args)
		System.Int64 local36 = 1
		System.Object[] local37 = new System.Object[1]
		System.Boolean local38 =  == 1

		System.String string2 = System.String.Format("Calculation:{0}", local39) //(String format, Object arg0)

		if (string2 == 0)
            goto INSN_181FB5506
        endif

		if (string2 == 0)
            goto INSN_181FB5FAB
        endif

		INSN_181FB5506:
		local37[0] = string2

		System.Text.StringBuilder stringBuilder5 = MagicaCloth.StaticStringBuilder.AppendLine(local37) //(Object[] args)
		System.Int64 local44 = 2
		System.Object[] local45 = new System.Object[2]

		if ("Vertex: " == 0)
            goto INSN_181FB5571
        endif

		if ("Vertex: " == 0)
            goto INSN_181FB5FCB
        endif

		INSN_181FB5571:
		local45[0] = "Vertex: "

		System.Int32 vertexUseCount = clothData.VertexUseCount

		if (local48 == 0)
            goto INSN_181FB55D0
        endif

		if (local48 == 0)
            goto INSN_181FB5FEB
        endif

		INSN_181FB55D0:
		local45[1] = local48

		System.Text.StringBuilder stringBuilder6 = MagicaCloth.StaticStringBuilder.AppendLine(local45) //(Object[] args)
		System.Int64 local51 = 2
		System.Object[] local52 = new System.Object[2]

		if ("Clamp Distance: " == 0)
            goto INSN_181FB563B
        endif

		if ("Clamp Distance: " == 0)
            goto INSN_181FB600B
        endif

		INSN_181FB563B:
		local52[0] = "Clamp Distance: "

		System.Int32 clampDistanceConstraintCount = clothData.ClampDistanceConstraintCount

		if (local55 == 0)
            goto INSN_181FB5691
        endif

		if (local55 == 0)
            goto INSN_181FB602B
        endif

		INSN_181FB5691:
		local52[1] = local55

		System.Text.StringBuilder stringBuilder7 = MagicaCloth.StaticStringBuilder.AppendLine(local52) //(Object[] args)
		System.Int64 local58 = 2
		System.Object[] local59 = new System.Object[2]

		if ("Clamp Position: " == 0)
            goto INSN_181FB56FC
        endif

		if ("Clamp Position: " == 0)
            goto INSN_181FB604B
        endif

		INSN_181FB56FC:
		local59[0] = "Clamp Position: "
		MagicaCloth.ClothParams clothParams = this.clothParams

		if (clothParams.useClampPositionLength == False)
            goto INSN_181FB5737
        endif

		System.Int32 vertexUseCount2 = clothData.VertexUseCount

		INSN_181FB5737:

		if (local64 == 0)
            goto INSN_181FB576C
        endif

		if (local64 == 0)
            goto INSN_181FB606B
        endif

		INSN_181FB576C:
		local59[1] = local64

		System.Text.StringBuilder stringBuilder8 = MagicaCloth.StaticStringBuilder.AppendLine(local59) //(Object[] args)
		System.Int64 local67 = 4
		System.Object[] local68 = new System.Object[4]

		if ("Clamp Rotation: " == 0)
            goto INSN_181FB57F5
        endif

		if ("Clamp Rotation: " == 0)
            goto INSN_181FB608B
        endif

		INSN_181FB57F5:
		local68[0] = "Clamp Rotation: "

		System.Int32 clampRotationConstraintRootCount = clothData.ClampRotationConstraintRootCount

		if (local71 == 0)
            goto INSN_181FB584B
        endif

		if (local71 == 0)
            goto INSN_181FB60AB
        endif

		INSN_181FB584B:
		local68[1] = local71

		if (" - " == 0)
            goto INSN_181FB588F
        endif

		if (" - " == 0)
            goto INSN_181FB60CB
        endif

		INSN_181FB588F:
		local68[2] = " - "

		System.Int32 clampRotationConstraintDataCount = clothData.ClampRotationConstraintDataCount

		if (local74 == 0)
            goto INSN_181FB58E5
        endif

		if (local74 == 0)
            goto INSN_181FB60EB
        endif

		INSN_181FB58E5:
		local68[3] = local74

		System.Text.StringBuilder stringBuilder9 = MagicaCloth.StaticStringBuilder.AppendLine(local68) //(Object[] args)
		System.Int64 local77 = 2
		System.Object[] local78 = new System.Object[2]

		if ("Struct Distance: " == 0)
            goto INSN_181FB5950
        endif

		if ("Struct Distance: " == 0)
            goto INSN_181FB610B
        endif

		INSN_181FB5950:
		local78[0] = "Struct Distance: "
		ulong local79 = 0

		System.Int32 structDistanceConstraintCount = clothData.StructDistanceConstraintCount
		structDistanceConstraintCount -= local79

		if (local81 == 0)
            goto INSN_181FB59AB
        endif

		if (local81 == 0)
            goto INSN_181FB612B
        endif

		INSN_181FB59AB:
		local78[1] = local81

		System.Text.StringBuilder stringBuilder10 = MagicaCloth.StaticStringBuilder.AppendLine(local78) //(Object[] args)
		System.Int64 local84 = 2
		System.Object[] local85 = new System.Object[2]

		if ("Bend Distance: " == 0)
            goto INSN_181FB5A16
        endif

		if ("Bend Distance: " == 0)
            goto INSN_181FB614B
        endif

		INSN_181FB5A16:
		local85[0] = "Bend Distance: "
		ulong local86 = 0

		System.Int32 bendDistanceConstraintCount = clothData.BendDistanceConstraintCount
		bendDistanceConstraintCount -= local86

		if (local88 == 0)
            goto INSN_181FB5A71
        endif

		if (local88 == 0)
            goto INSN_181FB616B
        endif

		INSN_181FB5A71:
		local85[1] = local88

		System.Text.StringBuilder stringBuilder11 = MagicaCloth.StaticStringBuilder.AppendLine(local85) //(Object[] args)
		System.Int64 local91 = 2
		System.Object[] local92 = new System.Object[2]

		if ("Near Distance: " == 0)
            goto INSN_181FB5ADC
        endif

		if ("Near Distance: " == 0)
            goto INSN_181FB618B
        endif

		INSN_181FB5ADC:
		local92[0] = "Near Distance: "
		ulong local93 = 0

		System.Int32 nearDistanceConstraintCount = clothData.NearDistanceConstraintCount
		nearDistanceConstraintCount -= local93

		if (local95 == 0)
            goto INSN_181FB5B37
        endif

		if (local95 == 0)
            goto INSN_181FB61AB
        endif

		INSN_181FB5B37:
		local92[1] = local95

		System.Text.StringBuilder stringBuilder12 = MagicaCloth.StaticStringBuilder.AppendLine(local92) //(Object[] args)
		System.Int64 local98 = 2
		System.Object[] local99 = new System.Object[2]

		if ("Restore Rotation: " == 0)
            goto INSN_181FB5BA2
        endif

		if ("Restore Rotation: " == 0)
            goto INSN_181FB61CB
        endif

		INSN_181FB5BA2:
		local99[0] = "Restore Rotation: "

		System.Int32 restoreRotationConstraintCount = clothData.RestoreRotationConstraintCount

		if (local102 == 0)
            goto INSN_181FB5BF8
        endif

		if (local102 == 0)
            goto INSN_181FB61EB
        endif

		INSN_181FB5BF8:
		local99[1] = local102

		System.Text.StringBuilder stringBuilder13 = MagicaCloth.StaticStringBuilder.AppendLine(local99) //(Object[] args)
		System.Int64 local105 = 2
		System.Object[] local106 = new System.Object[2]

		if ("Triangle Bend: " == 0)
            goto INSN_181FB5C63
        endif

		if ("Triangle Bend: " == 0)
            goto INSN_181FB620B
        endif

		INSN_181FB5C63:
		local106[0] = "Triangle Bend: "

		System.Int32 triangleBendConstraintCount = clothData.TriangleBendConstraintCount

		if (local109 == 0)
            goto INSN_181FB5CB9
        endif

		if (local109 == 0)
            goto INSN_181FB622B
        endif

		INSN_181FB5CB9:
		local106[1] = local109

		System.Text.StringBuilder stringBuilder14 = MagicaCloth.StaticStringBuilder.AppendLine(local106) //(Object[] args)
		System.Int64 local112 = 2
		System.Object[] local113 = new System.Object[2]

		if ("Collider: " == 0)
            goto INSN_181FB5D24
        endif

		if ("Collider: " == 0)
            goto INSN_181FB624B
        endif

		INSN_181FB5D24:
		local113[0] = "Collider: "
		MagicaCloth.PhysicsTeamData teamData = this.teamData

		System.Int32 colliderCount = teamData.ColliderCount

		if (local117 == 0)
            goto INSN_181FB5D84
        endif

		if (local117 == 0)
            goto INSN_181FB626B
        endif

		INSN_181FB5D84:
		local113[1] = local117

		System.Text.StringBuilder stringBuilder15 = MagicaCloth.StaticStringBuilder.AppendLine(local113) //(Object[] args)
		System.Int64 local120 = 2
		System.Object[] local121 = new System.Object[2]

		if ("Line Rotation: " == 0)
            goto INSN_181FB5DEF
        endif

		if ("Line Rotation: " == 0)
            goto INSN_181FB628B
        endif

		INSN_181FB5DEF:
		local121[0] = "Line Rotation: "

		System.Int32 lineRotationWorkerCount = clothData.LineRotationWorkerCount

		if (local124 == 0)
            goto INSN_181FB5E45
        endif

		if (local124 == 0)
            goto INSN_181FB62AB
        endif

		INSN_181FB5E45:
		local121[1] = local124

		System.Text.StringBuilder stringBuilder16 = MagicaCloth.StaticStringBuilder.Append(local121) //(Object[] args)
		ulong local127 = 0

		System.String string3 = MagicaCloth.StaticStringBuilder.ToString()
		return string3
		throw new System.NullReferenceException()

		INSN_181FB5EA5:

		INSN_181FB5EC5:

		INSN_181FB5EE5:

		INSN_181FB5F05:

		INSN_181FB5F25:

		INSN_181FB5F4B:

		INSN_181FB5F6B:

		INSN_181FB5F8B:

		INSN_181FB5FAB:

		INSN_181FB5FCB:

		INSN_181FB5FEB:

		INSN_181FB600B:

		INSN_181FB602B:

		INSN_181FB604B:

		INSN_181FB606B:

		INSN_181FB608B:

		INSN_181FB60AB:

		INSN_181FB60CB:

		INSN_181FB60EB:

		INSN_181FB610B:

		INSN_181FB612B:

		INSN_181FB614B:

		INSN_181FB616B:

		INSN_181FB618B:

		INSN_181FB61AB:

		INSN_181FB61CB:

		INSN_181FB61EB:

		INSN_181FB620B:

		INSN_181FB622B:

		INSN_181FB624B:

		INSN_181FB626B:

		INSN_181FB628B:

		INSN_181FB62AB:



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
                        
		                goto INSN_181FB6761
                        
		            else
		                ulong local30 = 0
		            endif
                    
		            return local30

		            INSN_181FB6761:
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaMeshCloth
	System.Collections.Generic.List`1<MagicaCloth.ShareDataObject> GetAllShareDataObject()

		if (constant1 == 0)
		endif
        

		System.Collections.Generic.List`1<MagicaCloth.ShareDataObject> allShareDataObject = base.GetAllShareDataObject()

		MagicaCloth.VirtualMeshDeformer deformer = this.Deformer

		if (deformer == 0)
            goto INSN_181FB4E2F
        endif

		MagicaCloth.VirtualMeshDeformer deformer2 = this.Deformer

		MagicaCloth.MeshData meshData = deformer2.MeshData

		allShareDataObject.Add(meshData) //(T item)

		INSN_181FB4E2F:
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


