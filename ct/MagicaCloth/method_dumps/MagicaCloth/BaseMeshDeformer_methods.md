Type: BaseMeshDeformer


	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	MagicaCloth.CoreComponent get_Parent()
		MagicaCloth.CoreComponent parent = this.parent
		return parent



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Void set_Parent(MagicaCloth.CoreComponent value)
		this.parent = value



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	MagicaCloth.MeshData get_MeshData()
		MagicaCloth.MeshData meshData = this.meshData
		return meshData



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Void set_MeshData(MagicaCloth.MeshData value)
		this.meshData = value



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	UnityEngine.GameObject get_TargetObject()
		UnityEngine.GameObject targetObject = this.targetObject
		return targetObject



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Void set_TargetObject(UnityEngine.GameObject value)
		this.targetObject = value



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	MagicaCloth.RuntimeStatus get_Status()
		MagicaCloth.RuntimeStatus status = this.status
		return status



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Int32 get_MeshIndex()
		System.Int32 MeshIndex = this.<MeshIndex>k__BackingField
		return MeshIndex



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Void set_MeshIndex(System.Int32 value)
		this.<MeshIndex>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Int32 get_VertexCount()
		System.Int32 VertexCount = this.<VertexCount>k__BackingField
		return VertexCount



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Void set_VertexCount(System.Int32 value)
		this.<VertexCount>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Int32 get_SkinningVertexCount()
		System.Int32 SkinningVertexCount = this.<SkinningVertexCount>k__BackingField
		return SkinningVertexCount



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Void set_SkinningVertexCount(System.Int32 value)
		this.<SkinningVertexCount>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Int32 get_TriangleCount()
		System.Int32 TriangleCount = this.<TriangleCount>k__BackingField
		return TriangleCount



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Void set_TriangleCount(System.Int32 value)
		this.<TriangleCount>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Void Init()
		MagicaCloth.RuntimeStatus status = this.status
		System.Action action = new System.Action()

		action..ctor(this, {'OnUpdateStatus' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		status.UpdateStatusAction = action
		MagicaCloth.RuntimeStatus status2 = this.status
		System.Func`1<System.Object> func = new System.Func`1<System.Object>()

		func..ctor(this, {'<Init>b__33_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		status2.OwnerFunc = func
		MagicaCloth.RuntimeStatus status3 = this.status

		if (status3.init == False)

		    if (status3.initStart == False)

		        status3.SetInitStart()

		        this.OnInit()

		        MagicaCloth.Define/Error error = this.VerifyData()
		        MagicaCloth.RuntimeStatus status4 = this.status

		        if (error != 0)
                    goto INSN_183C5DACA
                endif

		        status4.SetInitComplete()
		        MagicaCloth.RuntimeStatus status5 = this.status

		        System.Boolean boolean = status5.UpdateStatus()
		    endif
            
		    return

		    INSN_183C5DACA:

		    status3.SetInitError()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Void OnInit()
		this.<MeshIndex>k__BackingField = 4294967295

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerMeshData mesh = instance.Mesh

		mesh.AddMesh(this) //(BaseMeshDeformer bmesh)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Void Dispose()

		System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		if (isInstance != False)

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerMeshData mesh = instance.Mesh

		    mesh.RemoveMesh(this) //(BaseMeshDeformer bmesh)
		endif
        
		MagicaCloth.RuntimeStatus status = this.status

		status.SetDispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Void OnEnable()
		MagicaCloth.RuntimeStatus status = this.status

		System.Boolean boolean = status.SetEnable(True) //(Boolean sw)
		MagicaCloth.RuntimeStatus status2 = this.status

		System.Boolean boolean2 = status2.UpdateStatus()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Void OnDisable()
		MagicaCloth.RuntimeStatus status = this.status
		ulong local3 = 0

		System.Boolean boolean = status.SetEnable(local3) //(Boolean sw)
		MagicaCloth.RuntimeStatus status2 = this.status

		System.Boolean boolean2 = status2.UpdateStatus()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Void Update()

		MagicaCloth.Define/Error error = this.VerifyData()
		MagicaCloth.RuntimeStatus status = this.status
		System.Boolean local3 = error != 0

		System.Boolean boolean = status.SetRuntimeError(local3) //(Boolean sw)
		MagicaCloth.RuntimeStatus status2 = this.status

		System.Boolean boolean2 = status2.UpdateStatus()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Void OnUpdateStatus()
		MagicaCloth.RuntimeStatus status = this.status

		System.Boolean isActive = status.IsActive

		if (isActive == False)

		    System.Int32 version = this.GetVersion()
		    return
		endif
        

		System.Int32 version2 = this.GetVersion()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Void OnActive()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Void OnInactive()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Boolean IsMeshUse()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Boolean IsActiveMesh()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Boolean get_IsSkinning()

		MagicaCloth.MeshData meshData = this.MeshData
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(meshData, local3) //(Object x, Object y)

		if (boolean == False)
		    return boolean
		endif
        

		MagicaCloth.MeshData meshData2 = this.MeshData
		System.Boolean isSkinning = meshData2.isSkinning
		return isSkinning
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Int32 get_BoneCount()

		MagicaCloth.MeshData meshData = this.MeshData
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(meshData, local3) //(Object x, Object y)

		if (boolean == False)
		    ulong local5 = 0
		    return local5
		endif
        

		MagicaCloth.MeshData meshData2 = this.MeshData

		if (meshData2.isSkinning != False)
            goto INSN_183C5DEC9
        endif
		return 1

		INSN_183C5DEC9:
		return 1
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Void AddUseMesh(System.Object parent)



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Void RemoveUseMesh(System.Object parent)



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Boolean AddUseVertex(System.Int32 vindex, System.Boolean fix)
		ulong local3 = 0
		return local3



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Boolean RemoveUseVertex(System.Int32 vindex, System.Boolean fix)
		ulong local3 = 0
		return local3



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Void ResetFuturePrediction()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Void ChangeUseUnityPhysics(System.Boolean sw)



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Int32 GetDataHash()
		ulong local1 = 0

		MagicaCloth.MeshData meshData = this.MeshData
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(meshData, local4) //(Object x, Object y)

		if (boolean != False)

		    MagicaCloth.MeshData meshData2 = this.MeshData

		    System.Int32 dataHash = meshData2.GetDataHash()
		endif
        
		UnityEngine.GameObject targetObject = this.targetObject

		System.Boolean boolean2 = UnityEngine.Object.op_Implicit(targetObject) //(Object exists)

		if (boolean2 == False)
            goto INSN_183C5D90E
        endif
		UnityEngine.GameObject targetObject2 = this.targetObject

		System.Int32 dataHash2 = MagicaCloth.DataHashExtensions.GetDataHash(targetObject2) //(Object data)
		local1 += dataHash2

		INSN_183C5D90E:
		return local1
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Int32 get_SaveDataHash()
		System.Int32 dataHash = this.dataHash
		return dataHash



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Int32 get_SaveDataVersion()
		System.Int32 dataVersion = this.dataVersion
		return dataVersion



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	MagicaCloth.Define/Error VerifyData()

		if (this.dataVersion != 0)

		    if (this.dataHash != 0)

		        MagicaCloth.MeshData meshData = this.MeshData
		        ulong local3 = 0

		        System.Boolean boolean = UnityEngine.Object.op_Equality(meshData, local3) //(Object x, Object y)

		        if (boolean == False)
		            UnityEngine.GameObject targetObject = this.targetObject
		            ulong local7 = 0

		            System.Boolean boolean2 = UnityEngine.Object.op_Equality(targetObject, local7) //(Object x, Object y)

		            if (boolean2 == False)

		                MagicaCloth.MeshData meshData2 = this.MeshData

		                MagicaCloth.Define/Error error = meshData2.VerifyData()
		                return error
		            endif
                    
		            return 0x514
		        endif
                
		        return 200
		    endif
            
		    return 101
		endif
        
		return 100
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Void CreateVerifyData()

		System.Int32 dataHash = this.GetDataHash()
		this.dataHash = dataHash

		System.Int32 version = this.GetVersion()
		this.dataVersion = version
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.String GetInformation()
		return "No information."



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Void .ctor()
		MagicaCloth.RuntimeStatus runtimeStatus = new MagicaCloth.RuntimeStatus()

		runtimeStatus..ctor()
		this.status = runtimeStatus
		this.<MeshIndex>k__BackingField = 4294967295

		this.OnActive()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseMeshDeformer
	System.Object <Init>b__33_0()
		MagicaCloth.CoreComponent parent = this.parent
		return parent


