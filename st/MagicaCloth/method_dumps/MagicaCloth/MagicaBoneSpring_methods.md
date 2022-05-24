Type: MagicaBoneSpring


	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneSpring
	MagicaCloth.ComponentType GetComponentType()
		return 1001



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneSpring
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

	Declaring Type: MagicaCloth.MagicaBoneSpring
	MagicaCloth.BoneClothTarget get_ClothTarget()
		MagicaCloth.BoneClothTarget clothTarget = this.clothTarget
		return clothTarget



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneSpring
	MagicaCloth.MeshData get_MeshData()
		MagicaCloth.MeshData meshData = this.meshData
		return meshData



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneSpring
	System.Void Reset()

		this.WorkerInit()

		this.ResetParams()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneSpring
	System.Void OnValidate()

		base.OnValidate()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneSpring
	System.Void ClothInit()
		MagicaCloth.BoneClothTarget clothTarget = this.clothTarget

		clothTarget.AddParentTransform()

		base.ClothInit()

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerTeamData team = instance.Team
		System.Int32 teamId = this.teamId

		team.SetFlag(teamId, 16, True) //(Int32 teamId, UInt32 flag, Boolean sw)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneSpring
	System.Void ClothDispose()
		MagicaCloth.BoneClothTarget clothTarget = this.clothTarget

		clothTarget.RemoveParentTransform()

		this.WorkerInit()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneSpring
	System.Void ClothActive()

		base.ClothActive()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneSpring
	System.UInt32 UserFlag(System.Int32 index)
		MagicaCloth.ClothData clothData = this.clothData

		System.Boolean isFixedVertex = clothData.IsFixedVertex(index) //(Int32 vindex)
		return 0x167000
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneSpring
	UnityEngine.Transform UserTransform(System.Int32 index)

		if (constant1 == 0)
		endif
        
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

	Declaring Type: MagicaCloth.MagicaBoneSpring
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

	Declaring Type: MagicaCloth.MagicaBoneSpring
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

	Declaring Type: MagicaCloth.MagicaBoneSpring
	System.Boolean IsRequiresDeformer()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneSpring
	MagicaCloth.BaseMeshDeformer GetDeformer()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneSpring
	MagicaCloth.MeshData GetMeshData()
		MagicaCloth.MeshData meshData = this.meshData
		return meshData



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneSpring
	System.Void WorkerInit()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneSpring
	System.Void SetDeformerUseVertex(System.Boolean sw, MagicaCloth.BaseMeshDeformer deformer)



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneSpring
	System.Void ChangeUseUnityPhysics(System.Boolean sw)

		base.ChangeUseUnityPhysics(sw) //(Boolean sw)

		if ( > 0)
		    MagicaCloth.BoneClothTarget clothTarget = this.clothTarget

		    clothTarget.ChangeUnityPhysicsCount(sw) //(Boolean sw)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneSpring
	System.Void OnChangeCalculation()

		if (constant1 == 0)
		endif
        

		base.OnChangeCalculation()

		if ( != 1)
            goto INSN_181FB2B2C
        endif

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		if (instance.useDelay == False)
            goto INSN_181FB2B2C
        endif
		MagicaCloth.BoneClothTarget clothTarget = this.clothTarget

		clothTarget.ResetFuturePredictionParentTransform()

		MagicaCloth.MagicaPhysicsManager instance2 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerParticleData particle = instance2.Particle
		MagicaCloth.ChunkData particleChunk = this.particleChunk

		particle.ResetFuturePredictionTransform(particleChunk) //(ChunkData c)

		INSN_181FB2B2C:

		System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		if (isInstance == False)
            goto INSN_181FB2B7C
        endif

		MagicaCloth.MagicaPhysicsManager instance3 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerTeamData team = instance3.Team
		MagicaCloth.PhysicsTeam/TeamCullingMode cullingMode = this.cullingMode
		System.Int32 teamId = this.teamId
		System.Boolean local16 =  == 1

		team.ChangeBoneFlag(teamId, cullingMode, local16) //(Int32 teamId, TeamCullingMode cullingMode, Boolean isCalculation)

		INSN_181FB2B7C:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneSpring
	System.Collections.Generic.List`1<UnityEngine.Transform> GetTransformList()
		System.Collections.Generic.List`1<UnityEngine.Transform> list = new System.Collections.Generic.List`1<UnityEngine.Transform>()

		list..ctor()
		MagicaCloth.BoneClothTarget clothTarget = this.clothTarget

		System.Int32 rootCount = clothTarget.RootCount
		ulong local5 = 0

		if (rootCount > 0)
		    MagicaCloth.BoneClothTarget clothTarget2 = this.clothTarget

		    UnityEngine.Transform root = clothTarget2.GetRoot(local5) //(Int32 index)
		    ulong local10 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(root, local10) //(Object x, Object y)

		    if (boolean != False)

		        list.Add(root) //(T item)
		    endif
            
		    local5 += 1
		endif
        
		return list
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneSpring
	UnityEngine.Transform GetUseTransform(System.Int32 index)

		if (constant1 == 0)
		endif
        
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

	Declaring Type: MagicaCloth.MagicaBoneSpring
	System.Int32 get_UseTransformCount()
		System.Collections.Generic.List`1<UnityEngine.Transform> useTransformList = this.useTransformList
		System.Int32 _size = useTransformList._size
		return _size
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneSpring
	System.Int32 GetVersion()
		return 5



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneSpring
	System.Int32 GetErrorVersion()
		return 3



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneSpring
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

	Declaring Type: MagicaCloth.MagicaBoneSpring
	MagicaCloth.Define/Error VerifyData()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		MagicaCloth.Define/Error error = base.VerifyData()

		if (error == 0)
		    MagicaCloth.MeshData meshData = this.meshData
		    ulong local7 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(meshData, local7) //(Object x, Object y)

		    if (boolean == False)

		        MagicaCloth.Define/Error error2 = meshData.VerifyData()

		        if (error2 != 0)
                    goto INSN_181FB354C
                endif
		        System.Int32 meshDataHash = this.meshDataHash

		        if (meshDataHash == )
		            System.Int32 meshDataVersion = this.meshDataVersion

		            if (meshDataVersion == )
		                System.Collections.Generic.List`1<UnityEngine.Transform> useTransformList = this.useTransformList

		                if ( != local2)
		                    System.Collections.Generic.List`1<UnityEngine.Transform> useTransformList2 = this.useTransformList
		                    System.Int32 _size = useTransformList2._size

		                    if (_size == meshData.vertexCount)
		                        MagicaCloth.BoneClothTarget clothTarget = this.clothTarget

		                        System.Int32 rootCount = clothTarget.RootCount

		                        if (rootCount == meshData.vertexCount)
		                            System.Collections.Generic.List`1<UnityEngine.Vector3> useTransformPositionList = this.useTransformPositionList
		                            System.Int32 _size2 = useTransformPositionList._size
		                            System.Collections.Generic.List`1<UnityEngine.Transform> useTransformList3 = this.useTransformList
		                            System.Int32 _size3 = useTransformList3._size

		                            if (_size2 != _size3)
                                        goto INSN_181FB352B
                                    endif
		                            System.Collections.Generic.List`1<UnityEngine.Quaternion> useTransformRotationList = this.useTransformRotationList

		                            if ( != _size3)
                                        goto INSN_181FB352B
                                    endif
		                            System.Collections.Generic.List`1<UnityEngine.Vector3> useTransformScaleList = this.useTransformScaleList

		                            if ( != _size3)
                                        goto INSN_181FB352B
                                    endif

		                            System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		                            System.Boolean boolean2 = .MoveNext()

		                            if (boolean2 != False)
		                                ulong local28 = 0

		                                System.Boolean boolean3 = UnityEngine.Object.op_Equality(local1, local28) //(Object x, Object y)

		                                if (boolean3 != False)
		                                    local2 += 1
		                                else
		                                    local2 += 1
		                                endif
                                        

		                                .Dispose()

		                                if (constant44 != 0)
                                            goto INSN_181FB3562
                                        endif

		                                if (local2 == 0)
                                            goto INSN_181FB3520
                                        endif
		                                System.Int32 -1 = 4294967295

		                                if ( != 305)
                                            goto INSN_181FB3520
                                        endif

		                                INSN_181FB3520:
		                            else
		                            else
		                            else
		                            else
		                            else
		                            else
		                            endif
                                    
		                            return 200

		                            INSN_181FB3562:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneSpring
	System.String GetInformation()
		ulong local1 = 0

		MagicaCloth.StaticStringBuilder.Clear()

		MagicaCloth.Define/Error error = this.VerifyData()
		System.Int32 local3 = error.value__

		if (error != 0)
		    System.Object[] local4 = new System.Object[1]

		    if (local3 != 100)

		        if ("This bone spring is in a state error!" != 0)

		            if (local4 == 0)
                        goto INSN_181FB23A1
                    endif
		        endif
                
		        local4[0] = "This bone spring is in a state error!"

		        System.Text.StringBuilder stringBuilder = MagicaCloth.StaticStringBuilder.AppendLine(local4) //(Object[] args)
		        ulong local7 = 0

		        System.Boolean isPlaying = UnityEngine.Application.isPlaying

		        if (isPlaying != False)
                    goto INSN_181FB1C78
                endif
		        System.Object[] local9 = new System.Object[1]

		        if ("Please recreate the bone spring data." == 0)
                    goto INSN_181FB1C6C
                endif

		        if ("Please recreate the bone spring data." == 0)
                    goto INSN_181FB23C1
                endif

		        INSN_181FB1C6C:

		        INSN_181FB1C78:
		          = new [0]

		        if ("Execution stopped." == 0)
                    goto INSN_181FB1CB4
                endif

		        if ("Execution stopped." == 0)
                    goto INSN_181FB23E1
                endif

		        INSN_181FB1CB4:

		        System.Text.StringBuilder stringBuilder2 = MagicaCloth.StaticStringBuilder.AppendLine()
		        System.Object[] local12 = new System.Object[1]

		        System.String errorMessage = MagicaCloth.Define.GetErrorMessage()

		        if (errorMessage == 0)
                    goto INSN_181FB1D3B
                endif

		        if (errorMessage == 0)
                    goto INSN_181FB2401
                endif

		        INSN_181FB1D3B:
		        local12[0] = errorMessage
		    else
		        System.Int32 100 = 100

		        System.String errorMessage2 = MagicaCloth.Define.GetErrorMessage(100) //(Error err)

		        if (errorMessage2 != 0)

		            if (errorMessage2 == 0)
                        goto INSN_181FB2421
                    endif
		        endif
                
		    endif
            
		    MagicaCloth.ClothData clothData = this.clothData
		    System.Object[] local18 = new System.Object[2]

		    if ("Active: " == 0)
                goto INSN_181FB1E03
            endif

		    if ("Active: " == 0)
                goto INSN_181FB2441
            endif

		    INSN_181FB1E03:
		    local18[0] = "Active: "
		    MagicaCloth.RuntimeStatus status = this.status

		    System.Boolean isActive = status.IsActive

		    if (isActive == False)
                goto INSN_181FB1E65
            endif

		    if (isActive == False)
                goto INSN_181FB2461
            endif

		    INSN_181FB1E65:
		    local18[1] = isActive

		    System.Text.StringBuilder stringBuilder3 = MagicaCloth.StaticStringBuilder.AppendLine(local18) //(Object[] args)
		    System.Object[] local24 = new System.Object[1]
		    System.Boolean IsVisible = this.<IsVisible>k__BackingField

		    System.String string = System.String.Format("Visible: {0}", local24) //(String format, Object arg0)

		    if (string == 0)
                goto INSN_181FB1F0E
            endif

		    if (string == 0)
                goto INSN_181FB2481
            endif

		    INSN_181FB1F0E:
		    local24[0] = string

		    System.Text.StringBuilder stringBuilder4 = MagicaCloth.StaticStringBuilder.AppendLine(local24) //(Object[] args)
		    System.Object[] local30 = new System.Object[1]
		    System.Boolean local31 =  == 1

		    System.String string2 = System.String.Format("Calculation:{0}", local30) //(String format, Object arg0)

		    if (string2 == 0)
                goto INSN_181FB1F9A
            endif

		    if (string2 == 0)
                goto INSN_181FB24A1
            endif

		    INSN_181FB1F9A:
		    local30[0] = string2

		    System.Text.StringBuilder stringBuilder5 = MagicaCloth.StaticStringBuilder.AppendLine(local30) //(Object[] args)
		    System.Object[] local36 = new System.Object[2]

		    if ("Transform: " == 0)
                goto INSN_181FB2005
            endif

		    if ("Transform: " == 0)
                goto INSN_181FB24C1
            endif

		    INSN_181FB2005:
		    local36[0] = "Transform: "
		    MagicaCloth.MeshData meshData = this.meshData
		    System.Int32 vertexCount = meshData.vertexCount

		    if (vertexCount == 0)
                goto INSN_181FB2066
            endif

		    if (vertexCount == 0)
                goto INSN_181FB24E1
            endif

		    INSN_181FB2066:
		    local36[1] = vertexCount

		    System.Text.StringBuilder stringBuilder6 = MagicaCloth.StaticStringBuilder.AppendLine(local36) //(Object[] args)
		    System.Object[] local41 = new System.Object[2]

		    if ("Clamp Position: " == 0)
                goto INSN_181FB20D1
            endif

		    if ("Clamp Position: " == 0)
                goto INSN_181FB2501
            endif

		    INSN_181FB20D1:
		    local41[0] = "Clamp Position: "
		    MagicaCloth.ClothParams clothParams = this.clothParams
		    ulong local43 = 0

		    if (clothParams.useClampPositionLength == local43)
                goto INSN_181FB2118
            endif

		    System.Int32 vertexUseCount = clothData.VertexUseCount

		    INSN_181FB2118:

		    if (local46 == 0)
                goto INSN_181FB2150
            endif

		    if (local46 == 0)
                goto INSN_181FB2521
            endif

		    INSN_181FB2150:
		    local41[1] = local46

		    System.Text.StringBuilder stringBuilder7 = MagicaCloth.StaticStringBuilder.AppendLine(local41) //(Object[] args)
		    System.Object[] local49 = new System.Object[2]

		    if ("Spring: " == 0)
                goto INSN_181FB21D9
            endif

		    if ("Spring: " == 0)
                goto INSN_181FB2541
            endif

		    INSN_181FB21D9:
		    local49[0] = "Spring: "
		    MagicaCloth.ClothParams clothParams2 = this.clothParams

		    if (clothParams2.useSpring == local43)
                goto INSN_181FB221E
            endif

		    System.Int32 vertexUseCount2 = clothData.VertexUseCount

		    INSN_181FB221E:

		    if (vertexUseCount2 == 0)
                goto INSN_181FB2254
            endif

		    if (vertexUseCount2 == 0)
                goto INSN_181FB2561
            endif

		    INSN_181FB2254:
		    local49[1] = vertexUseCount2

		    System.Text.StringBuilder stringBuilder8 = MagicaCloth.StaticStringBuilder.AppendLine(local49) //(Object[] args)
		    System.Object[] local55 = new System.Object[2]

		    if ("Adjust Rotation: " == 0)
                goto INSN_181FB22DD
            endif

		    if ("Adjust Rotation: " == 0)
                goto INSN_181FB2587
            endif

		    INSN_181FB22DD:
		    local55[0] = "Adjust Rotation: "

		    System.Int32 vertexUseCount3 = clothData.VertexUseCount
		    vertexUseCount2 = vertexUseCount3

		    if (vertexUseCount3 == 0)
                goto INSN_181FB233E
            endif

		    if (vertexUseCount3 == 0)
                goto INSN_181FB25A7
            endif

		    INSN_181FB233E:
		    local55[1] = vertexUseCount2
		endif
        

		System.Text.StringBuilder stringBuilder9 = MagicaCloth.StaticStringBuilder.Append(local55) //(Object[] args)
		ulong local60 = 0

		System.String string3 = MagicaCloth.StaticStringBuilder.ToString()
		return string3
		throw new System.NullReferenceException()

		INSN_181FB23A1:

		INSN_181FB23C1:

		INSN_181FB23E1:

		INSN_181FB2401:

		INSN_181FB2421:

		INSN_181FB2441:

		INSN_181FB2461:

		INSN_181FB2481:

		INSN_181FB24A1:

		INSN_181FB24C1:

		INSN_181FB24E1:

		INSN_181FB2501:

		INSN_181FB2521:

		INSN_181FB2541:

		INSN_181FB2561:

		INSN_181FB2587:

		INSN_181FB25A7:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneSpring
	System.Void ReplaceBone(System.Collections.Generic.Dictionary`2<UnityEngine.Transform,UnityEngine.Transform> boneReplaceDict)

		if (constant1 == 0)
		endif
        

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

	Declaring Type: MagicaCloth.MagicaBoneSpring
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
		System.Collections.Generic.List`1<UnityEngine.Transform> list4 = new System.Collections.Generic.List`1<UnityEngine.Transform>()

		list4..ctor()
		MagicaCloth.BoneClothTarget clothTarget = this.clothTarget

		System.Int32 rootCount = clothTarget.RootCount

		if (rootCount > 0)
		    MagicaCloth.BoneClothTarget clothTarget2 = this.clothTarget

		    UnityEngine.Transform root = clothTarget2.GetRoot(local6) //(Int32 index)
		    ulong local18 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(root, local18) //(Object x, Object y)

		    if (boolean != False)

		        list4.Add(root) //(T item)
		    endif
            
		    local6 += 1
		endif
        

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_181FB18EA
        endif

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

		INSN_181FB18EA:

		.Dispose()

		if (local38 != 0)
            goto INSN_181FB1967
        endif
		  = local6.
		return local6
		throw new System.NullReferenceException()

		INSN_181FB1967:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneSpring
	System.Collections.Generic.List`1<System.Int32> GetEditorTriangleList()
		System.Collections.Generic.List`1<System.Int32> list = new System.Collections.Generic.List`1<System.Int32>()

		list..ctor()
		MagicaCloth.MeshData meshData = this.meshData
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(meshData, local4) //(Object x, Object y)

		if (boolean != False)
		    System.Int32[] triangleList = meshData.triangleList

		    if (triangleList != 0)
		        System.Collections.Generic.List`1<System.Int32> list2 = new System.Collections.Generic.List`1<System.Int32>()

		        list2..ctor(triangleList) //(IEnumerable`1 collection)
		    endif
            
		    return list
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneSpring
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

	Declaring Type: MagicaCloth.MagicaBoneSpring
	System.Collections.Generic.List`1<System.Int32> GetSelectionList()
		MagicaCloth.SelectionData clothSelection = this.clothSelection
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(clothSelection, local3) //(Object x, Object y)

		if (boolean != False)
		    MagicaCloth.MeshData meshData = this.meshData
		    ulong local7 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(meshData, local7) //(Object x, Object y)

		    if (boolean2 != False)
		        MagicaCloth.SelectionData clothSelection2 = this.clothSelection
		        MagicaCloth.MeshData meshData2 = this.meshData
		        ulong local12 = 0

		        System.Collections.Generic.List`1<System.Int32> selectionData = clothSelection2.GetSelectionData(meshData2, local12) //(MeshData meshData, List`1 childMeshDataList)
		        return selectionData
		    endif
            
		    ulong local14 = 0
		    return local14
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneSpring
	System.Collections.Generic.List`1<System.Int32> GetUseList()
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0

		System.Boolean isPlaying = UnityEngine.Application.isPlaying

		if (isPlaying != False)
		    MagicaCloth.ClothData clothData = this.clothData
		    ulong local8 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(clothData, local8) //(Object x, Object y)

		    if (boolean != False)
		        System.Collections.Generic.List`1<System.Int32> list = new System.Collections.Generic.List`1<System.Int32>()

		        list..ctor()
		        MagicaCloth.ClothData clothData2 = this.clothData
		        System.Collections.Generic.List`1<System.Int32> selectionData = clothData2.selectionData

		        System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		        System.Boolean boolean2 = .MoveNext()

		        if (boolean2 != False)
		            System.Boolean local16 =  != local3

		            list.Add(local16) //(T item)
		        endif
                

		        .Dispose()

		        if (local17 != 0)
                    goto INSN_181FB29C5
                endif
		        return list
		    endif
            
		    ulong local18 = 0
		    return local18
		    throw new System.NullReferenceException()

		    INSN_181FB29C5:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneSpring
	System.Collections.Generic.List`1<MagicaCloth.ShareDataObject> GetAllShareDataObject()

		System.Collections.Generic.List`1<MagicaCloth.ShareDataObject> allShareDataObject = base.GetAllShareDataObject()
		MagicaCloth.MeshData meshData = this.meshData

		allShareDataObject.Add(meshData) //(T item)
		return allShareDataObject
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneSpring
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
            

		    MagicaCloth.MeshData meshData = MagicaCloth.ShareDataObject.Clone<MagicaCloth.MeshData>()
		    this.meshData = meshData
		    return meshData
		endif
        
		return shareDataObject



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneSpring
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

		clothParams4.SetDrag(True, 0.029999999329447746, 0.029999999329447746) //(Boolean sw, Single sval, Single eval)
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

		clothParams9.SetClampPositionLength(True, 0.20000000298023224, 0.20000000298023224, local21, local20, local19, local18) //(Boolean sw, Single sval, Single eval, Single ratioX, Single ratioY, Single ratioZ, Single influence)
		MagicaCloth.ClothParams clothParams10 = this.clothParams
		ulong local23 = 0

		clothParams10.SetClampRotationAngle(local23, 30, 30, local24) //(Boolean sw, Single sval, Single eval, Single influence)
		MagicaCloth.ClothParams clothParams11 = this.clothParams

		clothParams11.SetRestoreDistance(1, 1) //(Single influence, Single structStiffness)
		MagicaCloth.ClothParams clothParams12 = this.clothParams

		clothParams12.SetRestoreRotation()
		MagicaCloth.ClothParams clothParams13 = this.clothParams

		clothParams13.SetSpring(True, 0.019999999552965164, 0.10000000149011612, local34, local33, local32, local31) //(Boolean sw, Single power, Single r, Single sclx, Single scly, Single sclz, Single intensity)
		MagicaCloth.ClothParams clothParams14 = this.clothParams
		ulong local37 = 0

		clothParams14.SetAdjustRotation(local37, 3) //(AdjustMode amode, Single power)
		MagicaCloth.ClothParams clothParams15 = this.clothParams
		ulong local39 = 0

		clothParams15.SetTriangleBend(local39, 0.029999999329447746, 0.029999999329447746) //(Boolean sw, Single sval, Single eval)
		MagicaCloth.ClothParams clothParams16 = this.clothParams
		ulong local41 = 0

		clothParams16.SetVolume(local41, 0.05000000074505806, 0.5, local42) //(Boolean sw, Single maxLength, Single stiffness, Single shear)
		MagicaCloth.ClothParams clothParams17 = this.clothParams
		ulong local44 = 0

		clothParams17.SetCollision(local44, 0.10000000149011612, 0.029999999329447746) //(Boolean sw, Single dynamicFriction, Single staticFriction)
		MagicaCloth.ClothParams clothParams18 = this.clothParams
		ulong local46 = 0
		ulong local47 = 0

		clothParams18.SetExternalForce(0.20000000298023224, local47, local46) //(Single massInfluence, Single windInfluence, Single windRandomScale)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaBoneSpring
	System.Void .ctor()

		if (constant1 == 0)
		endif
        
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


