Type: MagicaBoneCloth


	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	MagicaCloth.ComponentType GetComponentType()
		return 1000



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	System.Int32 GetDataHash()

		System.Int32 dataHash = base.GetDataHash()
		MagicaCloth.MeshData meshData = this.meshData

		System.Int32 dataHash2 = meshData.GetDataHash()
		MagicaCloth.BoneClothTarget clothTarget = this.clothTarget

		System.Int32 dataHash3 = clothTarget.GetDataHash()
		System.Collections.Generic.List`1<UnityEngine.Transform> useTransformList = this.useTransformList

		System.Int32 dataHash4 = MagicaCloth.DataHashExtensions.GetDataHash<UnityEngine.Transform>(useTransformList) //(List`1 data)
		System.Collections.Generic.List`1<UnityEngine.Vector3> useTransformPositionList = this.useTransformPositionList

		System.Int32 dataHash5 = MagicaCloth.DataHashExtensions.GetDataHash<UnityEngine.Vector3>(useTransformPositionList) //(List`1 data)
		System.Collections.Generic.List`1<UnityEngine.Quaternion> useTransformRotationList = this.useTransformRotationList

		System.Int32 dataHash6 = MagicaCloth.DataHashExtensions.GetDataHash<UnityEngine.Quaternion>(useTransformRotationList) //(List`1 data)
		System.Collections.Generic.List`1<UnityEngine.Vector3> useTransformScaleList = this.useTransformScaleList

		System.Int32 dataHash7 = MagicaCloth.DataHashExtensions.GetDataHash<UnityEngine.Vector3>(useTransformScaleList) //(List`1 data)
		dataHash7 += dataHash6
		dataHash7 += dataHash5
		dataHash7 += dataHash4
		dataHash7 += dataHash3
		dataHash7 += dataHash2
		dataHash7 += dataHash
		return dataHash7
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	MagicaCloth.BoneClothTarget get_ClothTarget()
		MagicaCloth.BoneClothTarget clothTarget = this.clothTarget
		return clothTarget



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	MagicaCloth.MeshData get_MeshData()
		MagicaCloth.MeshData meshData = this.meshData
		return meshData



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	System.Void Reset()

		this.WorkerInit()

		this.ResetParams()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	System.Void OnValidate()

		base.OnValidate()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	System.Void ClothInit()
		MagicaCloth.BoneClothTarget clothTarget = this.clothTarget

		clothTarget.AddParentTransform()

		base.ClothInit()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	System.Void ClothDispose()
		MagicaCloth.BoneClothTarget clothTarget = this.clothTarget

		clothTarget.RemoveParentTransform()

		this.WorkerInit()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	System.Void ClothActive()

		base.ClothActive()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	System.UInt32 UserFlag(System.Int32 index)
		MagicaCloth.ClothData clothData = this.clothData

		System.Boolean isFixedVertex = clothData.IsFixedVertex(index) //(Int32 vindex)
		return 0x167000
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	UnityEngine.Transform UserTransform(System.Int32 index)
		MagicaCloth.ClothData clothData = this.clothData
		System.Collections.Generic.List`1<System.Int32> useVertexList = clothData.useVertexList
		ulong local4 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		System.Collections.Generic.List`1<UnityEngine.Transform> useTransformList = this.useTransformList
		T[] _items = useVertexList._items
		T t = _items[index]
		ulong local8 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items2 = useTransformList._items
		T t2 = _items2[t]
		return t2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	Unity.Mathematics.float3 UserTransformLocalPosition(System.Int32 vindex)
		  = vindex.
		ulong local2 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = vindex.
		ulong local3 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = vindex.

		[instruction error - managed method being called is null]
		this. = 
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	Unity.Mathematics.quaternion UserTransformLocalRotation(System.Int32 vindex)
		  = vindex.
		ulong local2 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = vindex.
		ulong local3 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = vindex.
		local3 += local3

		[instruction error - managed method being called is null]
		this. = 
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	MagicaCloth.BaseMeshDeformer GetDeformer()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	MagicaCloth.MeshData GetMeshData()
		MagicaCloth.MeshData meshData = this.meshData
		return meshData



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	System.Void WorkerInit()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	System.Boolean IsRequiresDeformer()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	System.Void SetDeformerUseVertex(System.Boolean sw, MagicaCloth.BaseMeshDeformer deformer)



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	System.Void ChangeUseUnityPhysics(System.Boolean sw)

		base.ChangeUseUnityPhysics(sw) //(Boolean sw)

		if ( > 0)
		    MagicaCloth.BoneClothTarget clothTarget = this.clothTarget

		    clothTarget.ChangeUnityPhysicsCount(sw) //(Boolean sw)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	System.Void OnChangeCalculation()

		if (constant1 == 0)
		endif
        

		base.OnChangeCalculation()

		if ( != 1)
            goto INSN_181FB04CC
        endif

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		if (instance.useDelay == False)
            goto INSN_181FB04CC
        endif
		MagicaCloth.BoneClothTarget clothTarget = this.clothTarget

		clothTarget.ResetFuturePredictionParentTransform()

		MagicaCloth.MagicaPhysicsManager instance2 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerParticleData particle = instance2.Particle
		MagicaCloth.ChunkData particleChunk = this.particleChunk

		particle.ResetFuturePredictionTransform(particleChunk) //(ChunkData c)

		INSN_181FB04CC:

		System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		if (isInstance == False)
            goto INSN_181FB051C
        endif

		MagicaCloth.MagicaPhysicsManager instance3 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerTeamData team = instance3.Team
		MagicaCloth.PhysicsTeam/TeamCullingMode cullingMode = this.cullingMode
		System.Int32 teamId = this.teamId
		System.Boolean local16 =  == 1

		team.ChangeBoneFlag(teamId, cullingMode, local16) //(Int32 teamId, TeamCullingMode cullingMode, Boolean isCalculation)

		INSN_181FB051C:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	System.Collections.Generic.List`1<UnityEngine.Transform> GetTransformList()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Collections.Generic.HashSet`1<UnityEngine.Transform> hashSet = new System.Collections.Generic.HashSet`1<UnityEngine.Transform>()

		hashSet..ctor()
		MagicaCloth.BoneClothTarget clothTarget = this.clothTarget

		System.Int32 rootCount = clothTarget.RootCount

		if (rootCount > 0)
		    MagicaCloth.BoneClothTarget clothTarget2 = this.clothTarget

		    UnityEngine.Transform root = clothTarget2.GetRoot(local2) //(Int32 index)
		    ulong local11 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(root, local11) //(Object x, Object y)

		    if (boolean != False)

		        UnityEngine.Transform[] componentsInChildren = root.GetComponentsInChildren<UnityEngine.Transform>()

		        if (local2 < componentsInChildren.Length)
		            UnityEngine.Transform transform = componentsInChildren[local2]

		            System.Boolean boolean2 = hashSet.Add(transform) //(T item)
		            local2 += 1
		        endwhile
                
		        goto INSN_181FB0353
                
		        local2 += 1
		    endif
            
		    System.Collections.Generic.List`1<UnityEngine.Transform> list = new System.Collections.Generic.List`1<UnityEngine.Transform>()

		    list..ctor()

		    System.Collections.Generic.HashSet`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean3 = .MoveNext()

		    if (boolean3 == False)
                goto INSN_181FB02E4
            endif

		    list.Add(local1) //(T item)

		    INSN_181FB02E4:

		    .Dispose()

		    if (local20 != 0)
                goto INSN_181FB036B
            endif
		    return list
		    throw new System.NullReferenceException()

		    INSN_181FB036B:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	UnityEngine.Transform GetUseTransform(System.Int32 index)
		MagicaCloth.ClothData clothData = this.clothData
		System.Collections.Generic.List`1<System.Int32> useVertexList = clothData.useVertexList
		ulong local4 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		System.Collections.Generic.List`1<UnityEngine.Transform> useTransformList = this.useTransformList
		T[] _items = useVertexList._items
		T t = _items[index]
		ulong local8 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items2 = useTransformList._items
		T t2 = _items2[t]
		return t2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	System.Int32 get_UseTransformCount()
		System.Collections.Generic.List`1<UnityEngine.Transform> useTransformList = this.useTransformList
		System.Int32 _size = useTransformList._size
		return _size
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	System.Int32 GetVersion()
		return 6



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	System.Int32 GetErrorVersion()
		return 3



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	System.Void CreateVerifyData()

		base.CreateVerifyData()
		MagicaCloth.MeshData meshData = this.meshData
		System.Int32 dataHash = meshData.dataHash
		this.meshDataHash = dataHash
		System.Int32 dataVersion = meshData.dataVersion
		this.meshDataVersion = dataVersion
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	MagicaCloth.Define/Error VerifyData()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		MagicaCloth.Define/Error error = base.VerifyData()

		if (error == 0)
		    MagicaCloth.ClothData clothData = this.clothData
		    ulong local7 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(clothData, local7) //(Object x, Object y)

		    if (boolean == False)
		        MagicaCloth.MeshData meshData = this.meshData
		        ulong local11 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Equality(meshData, local11) //(Object x, Object y)

		        if (boolean2 == False)
		            MagicaCloth.MeshData meshData2 = this.meshData

		            MagicaCloth.Define/Error error2 = meshData2.VerifyData()

		            if (error2 != 0)
                        goto INSN_181FB0EDD
                    endif
		            System.Int32 meshDataHash = this.meshDataHash
		            MagicaCloth.MeshData meshData3 = this.meshData

		            if (meshDataHash == )
		                System.Int32 meshDataVersion = this.meshDataVersion

		                if (meshDataVersion == )
		                    System.Collections.Generic.List`1<UnityEngine.Transform> useTransformList = this.useTransformList

		                    if ( != local2)
		                        System.Collections.Generic.List`1<UnityEngine.Transform> useTransformList2 = this.useTransformList
		                        System.Int32 _size = useTransformList2._size
		                        MagicaCloth.MeshData meshData4 = this.meshData

		                        if (_size == meshData4.vertexCount)

		                            System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		                            System.Boolean boolean3 = .MoveNext()

		                            if (boolean3 != False)
		                                ulong local26 = 0

		                                System.Boolean boolean4 = UnityEngine.Object.op_Equality(local1, local26) //(Object x, Object y)

		                                if (boolean4 != False)
		                                    local2 += 1
		                                else
		                                    local2 += 1
		                                endif
                                        

		                                .Dispose()

		                                if (constant44 != 0)
                                            goto INSN_181FB0EF3
                                        endif

		                                if (local2 == 0)
                                            goto INSN_181FB0EB1
                                        endif
		                                System.Int32 -1 = 4294967295

		                                if ( != 227)
                                            goto INSN_181FB0EB1
                                        endif

		                                INSN_181FB0EB1:
		                            else
		                            else
		                            else
		                            else
		                            else
		                            else
		                            endif
                                    
		                            return 300

		                            INSN_181FB0EF3:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	System.String GetInformation()
		ulong local1 = 0

		MagicaCloth.StaticStringBuilder.Clear()

		MagicaCloth.Define/Error error = this.VerifyData()
		System.Int32 local3 = error.value__

		if (error != 0)
		    System.Int64 local4 = 1
		    System.Object[] local5 = new System.Object[1]

		    if (local3 != 100)

		        if ("This bone cloth is in a state error!" != 0)

		            if (local5 == 0)
                        goto INSN_181FAFAD3
                    endif
		        endif
                
		        local5[0] = "This bone cloth is in a state error!"

		        System.Text.StringBuilder stringBuilder = MagicaCloth.StaticStringBuilder.AppendLine(local5) //(Object[] args)
		        ulong local8 = 0

		        System.Boolean isPlaying = UnityEngine.Application.isPlaying
		        System.Int64 local10 = 1

		        if (isPlaying != False)
                    goto INSN_181FAEB77
                endif
		        System.Object[] local11 = new System.Object[1]

		        if ("Please recreate the bone cloth data." == 0)
                    goto INSN_181FAEB6B
                endif

		        if ("Please recreate the bone cloth data." == 0)
                    goto INSN_181FAFAF3
                endif

		        INSN_181FAEB6B:

		        INSN_181FAEB77:
		          = new [0]

		        if ("Execution stopped." == 0)
                    goto INSN_181FAEBB3
                endif

		        if ("Execution stopped." == 0)
                    goto INSN_181FAFB13
                endif

		        INSN_181FAEBB3:

		        System.Text.StringBuilder stringBuilder2 = MagicaCloth.StaticStringBuilder.AppendLine()
		        System.Int64 local14 = 1
		        System.Object[] local15 = new System.Object[1]

		        System.String errorMessage = MagicaCloth.Define.GetErrorMessage()

		        if (errorMessage == 0)
                    goto INSN_181FAEC3A
                endif

		        if (errorMessage == 0)
                    goto INSN_181FAFB33
                endif

		        INSN_181FAEC3A:
		        local15[0] = errorMessage
		    else
		        System.Int32 100 = 100

		        System.String errorMessage2 = MagicaCloth.Define.GetErrorMessage(100) //(Error err)

		        if (errorMessage2 != 0)

		            if (errorMessage2 == 0)
                        goto INSN_181FAFB53
                    endif
		        endif
                
		    endif
            
		    MagicaCloth.ClothData clothData = this.clothData
		    System.Int64 local21 = 2
		    System.Object[] local22 = new System.Object[2]

		    if ("Active: " == 0)
                goto INSN_181FAED02
            endif

		    if ("Active: " == 0)
                goto INSN_181FAFB73
            endif

		    INSN_181FAED02:
		    local22[0] = "Active: "
		    MagicaCloth.RuntimeStatus status = this.status

		    System.Boolean isActive = status.IsActive

		    if (local26 == False)
                goto INSN_181FAED62
            endif

		    if (local26 == False)
                goto INSN_181FAFB93
            endif

		    INSN_181FAED62:
		    local22[1] = local26

		    System.Text.StringBuilder stringBuilder3 = MagicaCloth.StaticStringBuilder.AppendLine(local22) //(Object[] args)
		    System.Int64 local29 = 1
		    System.Object[] local30 = new System.Object[1]

		    System.String string = System.String.Format("Visible: {0}", local32) //(String format, Object arg0)

		    if (string == 0)
                goto INSN_181FAEE09
            endif

		    if (string == 0)
                goto INSN_181FAFBB3
            endif

		    INSN_181FAEE09:
		    local30[0] = string

		    System.Text.StringBuilder stringBuilder4 = MagicaCloth.StaticStringBuilder.AppendLine(local30) //(Object[] args)
		    System.Int64 local37 = 1
		    System.Object[] local38 = new System.Object[1]
		    System.Boolean local39 =  == 1

		    System.String string2 = System.String.Format("Calculation:{0}", local40) //(String format, Object arg0)

		    if (string2 == 0)
                goto INSN_181FAEE93
            endif

		    if (string2 == 0)
                goto INSN_181FAFBD3
            endif

		    INSN_181FAEE93:
		    local38[0] = string2

		    System.Text.StringBuilder stringBuilder5 = MagicaCloth.StaticStringBuilder.AppendLine(local38) //(Object[] args)
		    System.Int64 local45 = 2
		    System.Object[] local46 = new System.Object[2]

		    if ("Transform: " == 0)
                goto INSN_181FAEEFE
            endif

		    if ("Transform: " == 0)
                goto INSN_181FAFBF3
            endif

		    INSN_181FAEEFE:
		    local46[0] = "Transform: "
		    MagicaCloth.MeshData meshData = this.meshData
		    System.Int32 vertexCount = meshData.vertexCount

		    if (vertexCount == 0)
                goto INSN_181FAEF5D
            endif

		    if (vertexCount == 0)
                goto INSN_181FAFC13
            endif

		    INSN_181FAEF5D:
		    local46[1] = vertexCount

		    System.Text.StringBuilder stringBuilder6 = MagicaCloth.StaticStringBuilder.AppendLine(local46) //(Object[] args)
		    System.Int64 local51 = 2
		    System.Object[] local52 = new System.Object[2]

		    if ("Line: " == 0)
                goto INSN_181FAEFC8
            endif

		    if ("Line: " == 0)
                goto INSN_181FAFC33
            endif

		    INSN_181FAEFC8:
		    local52[0] = "Line: "
		    MagicaCloth.MeshData meshData2 = this.meshData
		    System.Int32 lineCount = meshData2.lineCount
		    vertexCount = lineCount

		    if (lineCount == 0)
                goto INSN_181FAF027
            endif

		    if (lineCount == 0)
                goto INSN_181FAFC53
            endif

		    INSN_181FAF027:
		    local52[1] = vertexCount

		    System.Text.StringBuilder stringBuilder7 = MagicaCloth.StaticStringBuilder.AppendLine(local52) //(Object[] args)
		    System.Int64 local57 = 2
		    System.Object[] local58 = new System.Object[2]

		    if ("Triangle: " == 0)
                goto INSN_181FAF092
            endif

		    if ("Triangle: " == 0)
                goto INSN_181FAFC73
            endif

		    INSN_181FAF092:
		    local58[0] = "Triangle: "
		    MagicaCloth.MeshData meshData3 = this.meshData
		    System.Int32 triangleCount = meshData3.triangleCount
		    vertexCount = triangleCount

		    if (triangleCount == 0)
                goto INSN_181FAF0F1
            endif

		    if (triangleCount == 0)
                goto INSN_181FAFC93
            endif

		    INSN_181FAF0F1:
		    local58[1] = vertexCount

		    System.Text.StringBuilder stringBuilder8 = MagicaCloth.StaticStringBuilder.AppendLine(local58) //(Object[] args)
		    System.Int64 local63 = 2
		    System.Object[] local64 = new System.Object[2]

		    if ("Clamp Distance: " == 0)
                goto INSN_181FAF15C
            endif

		    if ("Clamp Distance: " == 0)
                goto INSN_181FAFCB3
            endif

		    INSN_181FAF15C:
		    local64[0] = "Clamp Distance: "

		    System.Int32 clampDistanceConstraintCount = clothData.ClampDistanceConstraintCount

		    if (local67 == 0)
                goto INSN_181FAF1BB
            endif

		    if (local67 == 0)
                goto INSN_181FAFCD3
            endif

		    INSN_181FAF1BB:
		    local64[1] = local67

		    System.Text.StringBuilder stringBuilder9 = MagicaCloth.StaticStringBuilder.AppendLine(local64) //(Object[] args)
		    System.Int64 local70 = 2
		    System.Object[] local71 = new System.Object[2]

		    if ("Clamp Position: " == 0)
                goto INSN_181FAF226
            endif

		    if ("Clamp Position: " == 0)
                goto INSN_181FAFCF3
            endif

		    INSN_181FAF226:
		    local71[0] = "Clamp Position: "
		    MagicaCloth.ClothParams clothParams = this.clothParams

		    if (clothParams.useClampPositionLength == False)
                goto INSN_181FAF261
            endif

		    System.Int32 vertexUseCount = clothData.VertexUseCount

		    INSN_181FAF261:

		    if (local76 == 0)
                goto INSN_181FAF296
            endif

		    if (local76 == 0)
                goto INSN_181FAFD13
            endif

		    INSN_181FAF296:
		    local71[1] = local76

		    System.Text.StringBuilder stringBuilder10 = MagicaCloth.StaticStringBuilder.AppendLine(local71) //(Object[] args)
		    System.Int64 local79 = 4
		    System.Object[] local80 = new System.Object[4]

		    if ("Clamp Rotation: " == 0)
                goto INSN_181FAF31F
            endif

		    if ("Clamp Rotation: " == 0)
                goto INSN_181FAFD33
            endif

		    INSN_181FAF31F:
		    local80[0] = "Clamp Rotation: "

		    System.Int32 clampRotationConstraintRootCount = clothData.ClampRotationConstraintRootCount

		    if (local83 == 0)
                goto INSN_181FAF375
            endif

		    if (local83 == 0)
                goto INSN_181FAFD53
            endif

		    INSN_181FAF375:
		    local80[1] = local83

		    if (" - " == 0)
                goto INSN_181FAF3B9
            endif

		    if (" - " == 0)
                goto INSN_181FAFD73
            endif

		    INSN_181FAF3B9:
		    local80[2] = " - "

		    System.Int32 clampRotationConstraintDataCount = clothData.ClampRotationConstraintDataCount

		    if (local86 == 0)
                goto INSN_181FAF40F
            endif

		    if (local86 == 0)
                goto INSN_181FAFD93
            endif

		    INSN_181FAF40F:
		    local80[3] = local86

		    System.Text.StringBuilder stringBuilder11 = MagicaCloth.StaticStringBuilder.AppendLine(local80) //(Object[] args)
		    System.Int64 local89 = 2
		    System.Object[] local90 = new System.Object[2]

		    if ("Struct Distance: " == 0)
                goto INSN_181FAF47A
            endif

		    if ("Struct Distance: " == 0)
                goto INSN_181FAFDB3
            endif

		    INSN_181FAF47A:
		    local90[0] = "Struct Distance: "
		    ulong local91 = 0

		    System.Int32 structDistanceConstraintCount = clothData.StructDistanceConstraintCount
		    structDistanceConstraintCount -= local91

		    if (local93 == 0)
                goto INSN_181FAF4D5
            endif

		    if (local93 == 0)
                goto INSN_181FAFDD3
            endif

		    INSN_181FAF4D5:
		    local90[1] = local93

		    System.Text.StringBuilder stringBuilder12 = MagicaCloth.StaticStringBuilder.AppendLine(local90) //(Object[] args)
		    System.Int64 local96 = 2
		    System.Object[] local97 = new System.Object[2]

		    if ("Bend Distance: " == 0)
                goto INSN_181FAF540
            endif

		    if ("Bend Distance: " == 0)
                goto INSN_181FAFDF3
            endif

		    INSN_181FAF540:
		    local97[0] = "Bend Distance: "
		    ulong local98 = 0

		    System.Int32 bendDistanceConstraintCount = clothData.BendDistanceConstraintCount
		    bendDistanceConstraintCount -= local98

		    if (local100 == 0)
                goto INSN_181FAF59B
            endif

		    if (local100 == 0)
                goto INSN_181FAFE13
            endif

		    INSN_181FAF59B:
		    local97[1] = local100

		    System.Text.StringBuilder stringBuilder13 = MagicaCloth.StaticStringBuilder.AppendLine(local97) //(Object[] args)
		    System.Int64 local103 = 2
		    System.Object[] local104 = new System.Object[2]

		    if ("Near Distance: " == 0)
                goto INSN_181FAF606
            endif

		    if ("Near Distance: " == 0)
                goto INSN_181FAFE33
            endif

		    INSN_181FAF606:
		    local104[0] = "Near Distance: "
		    ulong local105 = 0

		    System.Int32 nearDistanceConstraintCount = clothData.NearDistanceConstraintCount
		    nearDistanceConstraintCount -= local105

		    if (local107 == 0)
                goto INSN_181FAF661
            endif

		    if (local107 == 0)
                goto INSN_181FAFE53
            endif

		    INSN_181FAF661:
		    local104[1] = local107

		    System.Text.StringBuilder stringBuilder14 = MagicaCloth.StaticStringBuilder.AppendLine(local104) //(Object[] args)
		    System.Int64 local110 = 2
		    System.Object[] local111 = new System.Object[2]

		    if ("Restore Rotation: " == 0)
                goto INSN_181FAF6CC
            endif

		    if ("Restore Rotation: " == 0)
                goto INSN_181FAFE73
            endif

		    INSN_181FAF6CC:
		    local111[0] = "Restore Rotation: "

		    System.Int32 restoreRotationConstraintCount = clothData.RestoreRotationConstraintCount

		    if (local114 == 0)
                goto INSN_181FAF722
            endif

		    if (local114 == 0)
                goto INSN_181FAFE93
            endif

		    INSN_181FAF722:
		    local111[1] = local114

		    System.Text.StringBuilder stringBuilder15 = MagicaCloth.StaticStringBuilder.AppendLine(local111) //(Object[] args)
		    System.Int64 local117 = 2
		    System.Object[] local118 = new System.Object[2]

		    if ("Triangle Bend: " == 0)
                goto INSN_181FAF78D
            endif

		    if ("Triangle Bend: " == 0)
                goto INSN_181FAFEB3
            endif

		    INSN_181FAF78D:
		    local118[0] = "Triangle Bend: "

		    System.Int32 triangleBendConstraintCount = clothData.TriangleBendConstraintCount

		    if (local121 == 0)
                goto INSN_181FAF7E3
            endif

		    if (local121 == 0)
                goto INSN_181FAFED3
            endif

		    INSN_181FAF7E3:
		    local118[1] = local121

		    System.Text.StringBuilder stringBuilder16 = MagicaCloth.StaticStringBuilder.AppendLine(local118) //(Object[] args)
		    System.Int64 local124 = 1
		    System.Object[] local125 = new System.Object[1]

		    if ("Rotation Interpolation: " == 0)
                goto INSN_181FAF84E
            endif

		    if (local125 == 0)
                goto INSN_181FAFEF3
            endif

		    INSN_181FAF84E:
		    local125[0] = "Rotation Interpolation: "

		    System.Text.StringBuilder stringBuilder17 = MagicaCloth.StaticStringBuilder.Append(local125) //(Object[] args)

		    System.Int32 lineRotationWorkerCount = clothData.LineRotationWorkerCount

		    if (lineRotationWorkerCount <= 0)
                goto INSN_181FAF90C
            endif
		    System.Int64 local130 = 1
		    System.Object[] local131 = new System.Object[1]

		    if ("Line " == 0)
                goto INSN_181FAF8CB
            endif

		    if (local131 == 0)
                goto INSN_181FAFF13
            endif

		    INSN_181FAF8CB:
		    local131[0] = "Line "

		    System.Text.StringBuilder stringBuilder18 = MagicaCloth.StaticStringBuilder.Append(local131) //(Object[] args)

		    INSN_181FAF90C:

		    System.Int32 triangleRotationWorkerCount = clothData.TriangleRotationWorkerCount

		    if (triangleRotationWorkerCount <= 0)
                goto INSN_181FAF9A7
            endif
		    System.Int64 local136 = 1
		    System.Object[] local137 = new System.Object[1]

		    if ("Triangle " == 0)
                goto INSN_181FAF966
            endif

		    if (local137 == 0)
                goto INSN_181FAFF33
            endif

		    INSN_181FAF966:
		    local137[0] = "Triangle "

		    System.Text.StringBuilder stringBuilder19 = MagicaCloth.StaticStringBuilder.Append(local137) //(Object[] args)

		    INSN_181FAF9A7:
		    ulong local140 = 0

		    System.Text.StringBuilder stringBuilder20 = MagicaCloth.StaticStringBuilder.AppendLine()
		    System.Int64 local142 = 2
		    System.Object[] local143 = new System.Object[2]

		    if ("Collider: " == 0)
                goto INSN_181FAFA14
            endif

		    if ("Collider: " == 0)
                goto INSN_181FAFF53
            endif

		    INSN_181FAFA14:
		    local143[0] = "Collider: "
		    MagicaCloth.PhysicsTeamData teamData = this.teamData

		    System.Int32 colliderCount = teamData.ColliderCount

		    if (local147 == 0)
                goto INSN_181FAFA74
            endif

		    if (local147 == 0)
                goto INSN_181FAFF79
            endif

		    INSN_181FAFA74:
		    local143[1] = local147
		endif
        

		System.Text.StringBuilder stringBuilder21 = MagicaCloth.StaticStringBuilder.Append(local143) //(Object[] args)
		ulong local150 = 0

		System.String string3 = MagicaCloth.StaticStringBuilder.ToString()
		return string3
		throw new System.NullReferenceException()

		INSN_181FAFAD3:

		INSN_181FAFAF3:

		INSN_181FAFB13:

		INSN_181FAFB33:

		INSN_181FAFB53:

		INSN_181FAFB73:

		INSN_181FAFB93:

		INSN_181FAFBB3:

		INSN_181FAFBD3:

		INSN_181FAFBF3:

		INSN_181FAFC13:

		INSN_181FAFC33:

		INSN_181FAFC53:

		INSN_181FAFC73:

		INSN_181FAFC93:

		INSN_181FAFCB3:

		INSN_181FAFCD3:

		INSN_181FAFCF3:

		INSN_181FAFD13:

		INSN_181FAFD33:

		INSN_181FAFD53:

		INSN_181FAFD73:

		INSN_181FAFD93:

		INSN_181FAFDB3:

		INSN_181FAFDD3:

		INSN_181FAFDF3:

		INSN_181FAFE13:

		INSN_181FAFE33:

		INSN_181FAFE53:

		INSN_181FAFE73:

		INSN_181FAFE93:

		INSN_181FAFEB3:

		INSN_181FAFED3:

		INSN_181FAFEF3:

		INSN_181FAFF13:

		INSN_181FAFF33:

		INSN_181FAFF53:

		INSN_181FAFF79:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	System.Void ReplaceBone(System.Collections.Generic.Dictionary`2<UnityEngine.Transform,UnityEngine.Transform> boneReplaceDict)

		base.ReplaceBone(boneReplaceDict) //(Dictionary`2 boneReplaceDict)
		System.Collections.Generic.List`1<UnityEngine.Transform> useTransformList = this.useTransformList
		ulong local4 = 0
		System.Int32 32 = 32

		while (local4 < )
		    ulong local5 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = useTransformList._items
		     local8 = _items[]

		    UnityEngine.Transform replaceBone = MagicaCloth.MeshUtility.GetReplaceBone()

		    useTransformList.set_Item(local4, replaceBone) //(Int32 index, T value)
		    System.Collections.Generic.List`1<UnityEngine.Transform> useTransformList2 = this.useTransformList
		    local4 += 1
		     += 8
		endwhile
        
		MagicaCloth.BoneClothTarget clothTarget = this.clothTarget

		clothTarget.ReplaceBone(boneReplaceDict) //(Dictionary`2 boneReplaceDict)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	System.Int32 GetEditorPositionNormalTangent(System.Collections.Generic.List`1<UnityEngine.Vector3>& wposList, System.Collections.Generic.List`1<UnityEngine.Vector3>& wnorList, System.Collections.Generic.List`1<UnityEngine.Vector3>& wtanList)
		ulong local5 = 0
		ulong local6 = 0
		System.Collections.Generic.List`1<UnityEngine.Vector3> list = new System.Collections.Generic.List`1<UnityEngine.Vector3>()

		list..ctor()
		wposList._items = list
		System.Collections.Generic.List`1<UnityEngine.Vector3> list2 = new System.Collections.Generic.List`1<UnityEngine.Vector3>()

		list2..ctor()
		wnorList._items = list2
		System.Collections.Generic.List`1<UnityEngine.Vector3> list3 = new System.Collections.Generic.List`1<UnityEngine.Vector3>()

		list3..ctor()
		wtanList._items = list3

		System.Collections.Generic.List`1<UnityEngine.Transform> transformList = this.GetTransformList()

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    UnityEngine.Vector3 position = .position
		    System.Single single = position.z

		    .Add()

		    UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		    System.Single single2 = forward.z

		    UnityEngine.Vector3 vector3 = .TransformDirection(local5) //(Vector3 direction)
		    System.Single single3 = vector3.z

		    .Add()

		    UnityEngine.Vector3 up = UnityEngine.Vector3.up
		    System.Single single4 = up.z

		    UnityEngine.Vector3 vector32 = .TransformDirection(local5) //(Vector3 direction)
		    System.Single single5 = vector32.z

		    .Add()
		endif
        

		.Dispose()

		if (local30 != 0)
            goto INSN_181FAE7DD
        endif
		  = local6.
		return local6
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181FAE7DD:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	System.Collections.Generic.List`1<System.Int32> GetEditorTriangleList()

		if (constant1 == 0)
		endif
        
		System.Collections.Generic.List`1<System.Int32> list = new System.Collections.Generic.List`1<System.Int32>()

		list..ctor()
		MagicaCloth.MeshData meshData = this.meshData
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(meshData, local4) //(Object x, Object y)

		if (boolean == False)
            goto INSN_181FAE8C0
        endif
		System.Int32[] triangleList = meshData.triangleList

		if (triangleList == 0)
            goto INSN_181FAE8C0
        endif
		System.Collections.Generic.List`1<System.Int32> list2 = new System.Collections.Generic.List`1<System.Int32>()

		list2..ctor(triangleList) //(IEnumerable`1 collection)

		INSN_181FAE8C0:
		return list2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	System.Collections.Generic.List`1<System.Int32> GetEditorLineList()
		System.Collections.Generic.List`1<System.Int32> list = new System.Collections.Generic.List`1<System.Int32>()

		list..ctor()
		MagicaCloth.MeshData meshData = this.meshData
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(meshData, local4) //(Object x, Object y)

		if (boolean != False)
		    System.Int32[] lineList = meshData.lineList

		    if (lineList != 0)
		        System.Collections.Generic.List`1<System.Int32> list2 = new System.Collections.Generic.List`1<System.Int32>()

		        list2..ctor(lineList) //(IEnumerable`1 collection)
		    endif
            
		    return list
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	System.Collections.Generic.List`1<System.Int32> GetSelectionList()

		if (constant1 == 0)
		endif
        
		MagicaCloth.SelectionData clothSelection = this.clothSelection
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(clothSelection, local3) //(Object x, Object y)

		if (boolean == False)
            goto INSN_181FB006D
        endif
		MagicaCloth.MeshData meshData = this.meshData
		ulong local7 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(meshData, local7) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_181FB006D
        endif
		MagicaCloth.SelectionData clothSelection2 = this.clothSelection
		MagicaCloth.MeshData meshData2 = this.meshData
		ulong local12 = 0

		System.Collections.Generic.List`1<System.Int32> selectionData = clothSelection2.GetSelectionData(meshData2, local12) //(MeshData meshData, List`1 childMeshDataList)
		return selectionData

		INSN_181FB006D:
		ulong local14 = 0
		return local14
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	System.Collections.Generic.List`1<System.Int32> GetUseList()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	System.Collections.Generic.List`1<MagicaCloth.ShareDataObject> GetAllShareDataObject()

		System.Collections.Generic.List`1<MagicaCloth.ShareDataObject> allShareDataObject = base.GetAllShareDataObject()
		MagicaCloth.MeshData meshData = this.meshData

		allShareDataObject.Add(meshData) //(T item)
		return allShareDataObject
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
	MagicaCloth.ShareDataObject DuplicateShareDataObject(MagicaCloth.ShareDataObject source)

		if (constant1 == 0)
		endif
        

		MagicaCloth.ShareDataObject shareDataObject = base.DuplicateShareDataObject(source) //(ShareDataObject source)
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(shareDataObject, local5) //(Object x, Object y)

		if (boolean != False)
            goto INSN_181FAE1E9
        endif

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(this, source) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_181FAE1B9
        endif
		ulong local9 = 0
		return local9

		INSN_181FAE1B9:

		MagicaCloth.MeshData meshData = MagicaCloth.ShareDataObject.Clone<MagicaCloth.MeshData>()
		return meshData

		INSN_181FAE1E9:
		return constant21



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneCloth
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

		clothParams8.SetClampDistanceRatio(True, 0.699999988079071, 1.100000023841858, local14) //(Boolean sw, Single minval, Single maxval, Single influence)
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

	Declaring Type: MagicaCloth.MagicaBoneCloth
	System.Void .ctor()
		MagicaCloth.BoneClothTarget boneClothTarget = new MagicaCloth.BoneClothTarget()

		boneClothTarget..ctor()
		this.clothTarget = boneClothTarget
		System.Collections.Generic.List`1<UnityEngine.Transform> list = new System.Collections.Generic.List`1<UnityEngine.Transform>()

		list..ctor()
		this.useTransformList = list
		System.Collections.Generic.List`1<UnityEngine.Vector3> list2 = new System.Collections.Generic.List`1<UnityEngine.Vector3>()

		list2..ctor()
		this.useTransformPositionList = list2
		System.Collections.Generic.List`1<UnityEngine.Quaternion> list3 = new System.Collections.Generic.List`1<UnityEngine.Quaternion>()

		list3..ctor()
		this.useTransformRotationList = list3
		System.Collections.Generic.List`1<UnityEngine.Vector3> list4 = new System.Collections.Generic.List`1<UnityEngine.Vector3>()

		list4..ctor()
		this.useTransformScaleList = list4

		base..ctor()
		return


