Type: TrailSystemManager


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailSystemManager
	static ProjectM.Presentation.Trails.TrailSystemManager get_Instance()
		ProjectM.Presentation.Trails.TrailSystemManager Instance = ProjectM.Presentation.Trails.TrailSystemManager.<Instance>k__BackingField
		return Instance



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailSystemManager
	static System.Void set_Instance(ProjectM.Presentation.Trails.TrailSystemManager value)
		 += 8
		ProjectM.Presentation.Trails.TrailSystemManager.TRAIL_STEPS = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailSystemManager
	System.Int32 get_ActiveParticleSystemsCount()
		ProjectM.Presentation.Trails.FastIterationDictionary`2<ProjectM.Presentation.Trails.TrailSystemID,ProjectM.Presentation.Trails.TrailSystemManager/AllocatedTrailSystem> _ActiveTrailSystems = this._ActiveTrailSystems

		System.Int32 count = _ActiveTrailSystems.Count
		return count
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailSystemManager
	System.Int32 get_FreeParticleSystemsCount()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailSystemManager
	System.Int32 get_FreeParticleMeshesCount()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailSystemManager
	System.Int32 get_ActiveParticleMeshes()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailSystemManager
	System.Int32 get_ParticleMeshFails()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailSystemManager
	static System.Void Initialize()
		UnityEngine.GameObject gameObject = new UnityEngine.GameObject()

		gameObject..ctor("Particle System Manager") //(String name)

		ProjectM.Presentation.Trails.TrailSystemManager trailSystemManager = gameObject.AddComponent<ProjectM.Presentation.Trails.TrailSystemManager>()
		 += 8
		ProjectM.Presentation.Trails.TrailSystemManager.TRAIL_STEPS = trailSystemManager

		UnityEngine.Object.DontDestroyOnLoad(gameObject) //(Object target)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailSystemManager
	System.Void Awake()
		UnityEngine.GameObject gameObject = new UnityEngine.GameObject()

		gameObject..ctor("Particle Meshes") //(String name)

		UnityEngine.Transform transform = gameObject.transform
		this._ParticleMeshParent = transform
		UnityEngine.Transform _ParticleMeshParent = this._ParticleMeshParent

		UnityEngine.GameObject gameObject2 = _ParticleMeshParent.gameObject

		UnityEngine.Object.DontDestroyOnLoad(gameObject2) //(Object target)
		ProjectM.Presentation.Trails.FastIterationDictionary`2<ProjectM.Presentation.Trails.TrailSystemID,ProjectM.Presentation.Trails.TrailSystemManager/AllocatedTrailSystem> fastIterationDictionary = new ProjectM.Presentation.Trails.FastIterationDictionary`2<ProjectM.Presentation.Trails.TrailSystemID,ProjectM.Presentation.Trails.TrailSystemManager/AllocatedTrailSystem>()

		fastIterationDictionary..ctor(30) //(Int32 capacity)
		this._ActiveTrailSystems = fastIterationDictionary
		System.Func`2<ProjectM.Presentation.Trails.TrailSystemManager/MeshKey,UnityEngine.GameObject> func = new System.Func`2<ProjectM.Presentation.Trails.TrailSystemManager/MeshKey,UnityEngine.GameObject>()

		func..ctor(this, {'CreateNewTrailMesh' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Presentation.Trails.GameObjectPool`1<ProjectM.Presentation.Trails.TrailSystemManager/MeshKey> gameObjectPool = new ProjectM.Presentation.Trails.GameObjectPool`1<ProjectM.Presentation.Trails.TrailSystemManager/MeshKey>()

		gameObjectPool..ctor(func) //(Func`2 instantiateFunc)
		this._MeshPool = gameObjectPool
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailSystemManager
	System.Void LateUpdate()
		ulong local1 = 0

		System.Single time = UnityEngine.Time.time

		this.UpdateTrailSystems(time) //(Single time)
		ulong local4 = 0

		System.Single time2 = UnityEngine.Time.time
		ProjectM.Presentation.Trails.FastIterationDictionary`2<ProjectM.Presentation.Trails.TrailSystemID,ProjectM.Presentation.Trails.TrailSystemManager/AllocatedTrailSystem> _ActiveTrailSystems = this._ActiveTrailSystems

		System.Int32 count = _ActiveTrailSystems.Count
		ulong local8 = 0

		if (count > 0)
		    ProjectM.Presentation.Trails.FastIterationDictionary`2<ProjectM.Presentation.Trails.TrailSystemID,ProjectM.Presentation.Trails.TrailSystemManager/AllocatedTrailSystem> _ActiveTrailSystems2 = this._ActiveTrailSystems
		    TValue[] values = _ActiveTrailSystems2.Values
		    time = time2
		    System.Int32 0 = 0
		     += 0

		    this.UpdateTrailMesh()
		    local8 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailSystemManager
	System.Void OnApplicationFocus(System.Boolean focus)
		. = 18446744073709551614
		ulong local2 = 0

		if (focus != False)
		    ProjectM.Presentation.Trails.FastIterationDictionary`2<ProjectM.Presentation.Trails.TrailSystemID,ProjectM.Presentation.Trails.TrailSystemManager/AllocatedTrailSystem> _ActiveTrailSystems = this._ActiveTrailSystems

		    System.Int32 count = _ActiveTrailSystems.Count

		    if (count > 0)
		        ProjectM.Presentation.Trails.FastIterationDictionary`2<ProjectM.Presentation.Trails.TrailSystemID,ProjectM.Presentation.Trails.TrailSystemManager/AllocatedTrailSystem> _ActiveTrailSystems2 = this._ActiveTrailSystems
		        TValue[] values = _ActiveTrailSystems2.Values
		        System.Int32 0 = 0
		         local7 = values[]

		        System.Boolean boolean = UnityEngine.Object.op_Inequality()

		        if (boolean != False)
		            ProjectM.Presentation.Trails.FastIterationDictionary`2<ProjectM.Presentation.Trails.TrailSystemID,ProjectM.Presentation.Trails.TrailSystemManager/AllocatedTrailSystem> _ActiveTrailSystems3 = this._ActiveTrailSystems
		            TValue[] values2 = _ActiveTrailSystems3.Values
		             local13 = values2[]

		            local13.ResetIndices()
		        endif
                
		        local2 += 1
		    endif
            
		    ProjectM.Presentation.Trails.GameObjectPool`1<ProjectM.Presentation.Trails.TrailSystemManager/MeshKey> _MeshPool = this._MeshPool

		    System.Collections.Generic.IEnumerable`1<ProjectM.Presentation.Trails.TrailSystemManager/MeshKey> iEnumerable = _MeshPool.Keys()

		    if (iEnumerable == 0)
                goto INSN_181DBD14A
            endif

		    if (local2 < local20)
		        local2 += local2

		        if (local2 == local20)
                    goto INSN_181DBD0AC
                endif
		        local2 += 1
		    endif
            
		      = iEnumerable.
		    ProjectM.Presentation.Trails.GameObjectPool`1<ProjectM.Presentation.Trails.TrailSystemManager/MeshKey> _MeshPool2 = this._MeshPool

		    System.Collections.Generic.IEnumerable`1<UnityEngine.GameObject> iEnumerable2 = _MeshPool2.InstancesForKey()

		    if (iEnumerable2 == 0)
                goto INSN_181DBD0C6
            endif

		    ProjectM.Presentation.Trails.TrailMesh component = iEnumerable2.GetComponent<ProjectM.Presentation.Trails.TrailMesh>()
		    ulong local28 = 0

		    component.ResetIndices()
		endwhile
        
		goto INSN_181DBD1E6
        
		local28 += local28
		component += constant37

		INSN_181DBD0C6:
		local2 += 1

		if (iEnumerable2 == 0)
            goto INSN_181DBD117
        endif

		INSN_181DBD117:

		if (constant51 != 0)
            goto INSN_181DBD1EC
        endif

		if (local2 != 0)
		endwhile
        
		goto INSN_181DBD200
        
		System.Int32 -1 = 4294967295

		if ( == 174)

		    INSN_181DBD14A:

		    if (iEnumerable == 0)
                goto INSN_181DBD17A
            endif

		    INSN_181DBD17A:

		    if (constant58 != 0)
                goto INSN_181DBD206
            endif
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailSystemManager
	ProjectM.Presentation.Trails.TrailSystemID RequestTrailSystem(ProjectM.Presentation.Trails.EmitterData emitterData, System.Int32 maxParticleCount)
		ulong local5 = 0
		System.Int32 _IdCounter = this._IdCounter
		this._IdCounter = local5
		System.Collections.Generic.List`1<ProjectM.Presentation.Trails.StunParticleSystem> _FreeSystems = this._FreeSystems
		System.Int32 32 = 32

		while (local5 < )
		    ulong local8 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _FreeSystems._items
		     local10 = _items[]
		    System.Collections.Generic.List`1<ProjectM.Presentation.Trails.StunParticleSystem> _FreeSystems2 = this._FreeSystems

		    if ("{il2cpp array field local10->}" != maxParticleCount)
		        local5 += 1
		         += 8
		    endwhile
            
		    goto INSN_181DBD37C
            
		    System.Collections.Generic.List`1<ProjectM.Presentation.Trails.StunParticleSystem> _FreeSystems3 = this._FreeSystems

		    _FreeSystems3.RemoveAt(local5) //(Int32 index)

		    if (local5 != 0)
                goto INSN_181DBD399
            endif

		    INSN_181DBD37C:
		    ProjectM.Presentation.Trails.StunParticleSystem stunParticleSystem = new ProjectM.Presentation.Trails.StunParticleSystem()

		    stunParticleSystem..ctor(maxParticleCount) //(Int32 maxParticleCount)

		    INSN_181DBD399:
		    UnityEngine.AnimationCurve sizeOverLifetime = emitterData.SizeOverLifetime
		    UnityEngine.AnimationCurve offsetYOverLifetime = emitterData.OffsetYOverLifetime
		    UnityEngine.Material material = emitterData.Material
		    System.Int16 tilesU = emitterData.TilesU
		    System.Single single = emitterData.Position.z
		      = emitterData.
		    System.Int32 _IdCounter2 = this._IdCounter
		    ulong local24 = 0

		    System.Single time = UnityEngine.Time.time
		    ulong local26 = 0
		    ProjectM.Presentation.Trails.FastIterationDictionary`2<ProjectM.Presentation.Trails.TrailSystemID,ProjectM.Presentation.Trails.TrailSystemManager/AllocatedTrailSystem> _ActiveTrailSystems = this._ActiveTrailSystems
		    local26.m_value = time
		    local26. = single
		    local26. = time
		    local26. = single
		    local26. = time
		    local26. = single
		    local26. = time
		    local26. = time
		    local26. = single
		    local26. = time

		    System.Int32 int32 = _ActiveTrailSystems.Add()
		    return _IdCounter2
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailSystemManager
	System.Boolean ValidId(ProjectM.Presentation.Trails.TrailSystemID id)
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailSystemManager
	ProjectM.Presentation.Trails.StunParticleSystem GetParticleSystem(ProjectM.Presentation.Trails.TrailSystemID id)
		ProjectM.Presentation.Trails.FastIterationDictionary`2<ProjectM.Presentation.Trails.TrailSystemID,ProjectM.Presentation.Trails.TrailSystemManager/AllocatedTrailSystem> _ActiveTrailSystems = this._ActiveTrailSystems

		System.Boolean boolean = _ActiveTrailSystems.TryGetIndex()

		if (boolean == False)
		    ulong local5 = 0
		    return local5
		endif
        
		ProjectM.Presentation.Trails.FastIterationDictionary`2<ProjectM.Presentation.Trails.TrailSystemID,ProjectM.Presentation.Trails.TrailSystemManager/AllocatedTrailSystem> _ActiveTrailSystems2 = this._ActiveTrailSystems
		TValue[] values = _ActiveTrailSystems2.Values
		 local8 = values[local3]
		return local8
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailSystemManager
	System.Void SetEmitterData(ProjectM.Presentation.Trails.TrailSystemID id, ProjectM.Presentation.Trails.EmitterData data)
		ProjectM.Presentation.Trails.FastIterationDictionary`2<ProjectM.Presentation.Trails.TrailSystemID,ProjectM.Presentation.Trails.TrailSystemManager/AllocatedTrailSystem> _ActiveTrailSystems = this._ActiveTrailSystems

		System.Boolean boolean = _ActiveTrailSystems.TryGetIndex()

		if (boolean != False)
		    ProjectM.Presentation.Trails.FastIterationDictionary`2<ProjectM.Presentation.Trails.TrailSystemID,ProjectM.Presentation.Trails.TrailSystemManager/AllocatedTrailSystem> _ActiveTrailSystems2 = this._ActiveTrailSystems
		    TValue[] values = _ActiveTrailSystems2.Values
		    UnityEngine.AnimationCurve sizeOverLifetime = data.SizeOverLifetime
		    local4. = constant10
		    UnityEngine.AnimationCurve offsetYOverLifetime = data.OffsetYOverLifetime
		    local4. = sizeOverLifetime
		    UnityEngine.Material material = data.Material
		    local4. = offsetYOverLifetime
		    System.Int16 tilesU = data.TilesU
		    local4. = material
		    System.Single single = data.Position.z
		    local4. = tilesU
		    System.Single single2 = data.Rotation.w
		    local4. = single
		      = data.
		    local4. = single2
		    local4. = single
		    values += local4
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailSystemManager
	System.Void ReturnParticleSystem(ProjectM.Presentation.Trails.TrailSystemID id, System.Boolean clearParticles)
		ProjectM.Presentation.Trails.FastIterationDictionary`2<ProjectM.Presentation.Trails.TrailSystemID,ProjectM.Presentation.Trails.TrailSystemManager/AllocatedTrailSystem> _ActiveTrailSystems = this._ActiveTrailSystems

		System.Boolean boolean = _ActiveTrailSystems.TryGetIndex()

		if (boolean != False)

		    if (clearParticles != False)
		        ProjectM.Presentation.Trails.FastIterationDictionary`2<ProjectM.Presentation.Trails.TrailSystemID,ProjectM.Presentation.Trails.TrailSystemManager/AllocatedTrailSystem> _ActiveTrailSystems2 = this._ActiveTrailSystems
		        TValue[] values = _ActiveTrailSystems2.Values
		         local8 = values[local4]

		        local8.ClearParticleSystem()
		    endif
            
		    ProjectM.Presentation.Trails.FastIterationDictionary`2<ProjectM.Presentation.Trails.TrailSystemID,ProjectM.Presentation.Trails.TrailSystemManager/AllocatedTrailSystem> _ActiveTrailSystems3 = this._ActiveTrailSystems
		    TValue[] values2 = _ActiveTrailSystems3.Values
		    local4. = 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailSystemManager
	System.Int32 ParticleCount(ProjectM.Presentation.Trails.TrailSystemID id)
		ulong local2 = 0
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailSystemManager
	System.Void UpdateTrailSystems(System.Single time)
		ProjectM.Presentation.Trails.FastIterationDictionary`2<ProjectM.Presentation.Trails.TrailSystemID,ProjectM.Presentation.Trails.TrailSystemManager/AllocatedTrailSystem> _ActiveTrailSystems = this._ActiveTrailSystems

		System.Int32 count = _ActiveTrailSystems.Count
		ulong local4 = 0

		if (count > 0)
		    ProjectM.Presentation.Trails.FastIterationDictionary`2<ProjectM.Presentation.Trails.TrailSystemID,ProjectM.Presentation.Trails.TrailSystemManager/AllocatedTrailSystem> _ActiveTrailSystems2 = this._ActiveTrailSystems
		    TValue[] values = _ActiveTrailSystems2.Values
		    System.Int32 0 = 0
		     local7 = values[]
		     += 0

		    System.Boolean boolean = local7.UpdateParticleSystem()

		    if (boolean == False)
		        ProjectM.Presentation.Trails.FastIterationDictionary`2<ProjectM.Presentation.Trails.TrailSystemID,ProjectM.Presentation.Trails.TrailSystemManager/AllocatedTrailSystem> _ActiveTrailSystems3 = this._ActiveTrailSystems
		        TValue[] values2 = _ActiveTrailSystems3.Values
		        System.Collections.Generic.Stack`1<ProjectM.Presentation.Trails.TrailSystemID> _ToRemove = this._ToRemove
		         local13 = values2[]

		        _ToRemove.Push()
		    endif
            
		    local4 += 1
		endif
        
		System.Collections.Generic.Stack`1<ProjectM.Presentation.Trails.TrailSystemID> _ToRemove2 = this._ToRemove

		while ( > 0)

		    ProjectM.Presentation.Trails.TrailSystemID trailSystemID = _ToRemove2.Pop()
		    ProjectM.Presentation.Trails.FastIterationDictionary`2<ProjectM.Presentation.Trails.TrailSystemID,ProjectM.Presentation.Trails.TrailSystemManager/AllocatedTrailSystem> _ActiveTrailSystems4 = this._ActiveTrailSystems

		    TValue tValue = .Get(_ActiveTrailSystems4) //(TKey key)
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality()

		    if (boolean2 != False)

		        this.FreeTrailMesh()
		    endif
            
		    ProjectM.Presentation.Trails.FastIterationDictionary`2<ProjectM.Presentation.Trails.TrailSystemID,ProjectM.Presentation.Trails.TrailSystemManager/AllocatedTrailSystem> _ActiveTrailSystems5 = this._ActiveTrailSystems

		    _ActiveTrailSystems5.Remove(trailSystemID) //(TKey key)
		    System.Collections.Generic.List`1<ProjectM.Presentation.Trails.StunParticleSystem> _FreeSystems = this._FreeSystems

		    _FreeSystems.Add()
		    System.Collections.Generic.Stack`1<ProjectM.Presentation.Trails.TrailSystemID> _ToRemove3 = this._ToRemove
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailSystemManager
	System.Boolean UpdateParticleSystem(System.Single time, ProjectM.Presentation.Trails.TrailSystemManager/AllocatedTrailSystem& instance)
		ProjectM.Presentation.Trails.StunParticleSystem particleSystem = instance.ParticleSystem

		System.Boolean boolean = particleSystem.UpdateParticleSystem()

		if (boolean == False)

		    if (instance.WaitingForFinish != boolean)
		        return boolean
		    endif
            
		    System.Int64 local6 = 1
		    return local6
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailSystemManager
	System.Void UpdateTrailMeshes(System.Single time)
		ProjectM.Presentation.Trails.FastIterationDictionary`2<ProjectM.Presentation.Trails.TrailSystemID,ProjectM.Presentation.Trails.TrailSystemManager/AllocatedTrailSystem> _ActiveTrailSystems = this._ActiveTrailSystems

		System.Int32 count = _ActiveTrailSystems.Count
		ulong local4 = 0

		if (count > 0)
		    ProjectM.Presentation.Trails.FastIterationDictionary`2<ProjectM.Presentation.Trails.TrailSystemID,ProjectM.Presentation.Trails.TrailSystemManager/AllocatedTrailSystem> _ActiveTrailSystems2 = this._ActiveTrailSystems
		    TValue[] values = _ActiveTrailSystems2.Values
		    System.Int32 0 = 0
		     += 0

		    this.UpdateTrailMesh()
		    local4 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailSystemManager
	System.Void UpdateTrailMesh(System.Single time, ProjectM.Presentation.Trails.TrailSystemManager/AllocatedTrailSystem& instance)
		ProjectM.Presentation.Trails.StunParticleSystem particleSystem = instance.ParticleSystem
		ulong local4 = 0

		System.Int32 particlesAlive = particleSystem.ParticlesAlive
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality()

		if (boolean != False)

		    this.FreeTrailMesh(local8) //(TrailMesh mesh)
		endif
        
		return
		ProjectM.Presentation.Trails.MeshType meshType = instance.EmitterData.MeshType

		System.Int32 vertexStep = this.GetVertexStep(boolean, meshType) //(Int32 particles, MeshType meshType)

		System.Boolean boolean2 = UnityEngine.Object.op_Equality()

		if (boolean2 != False)
            goto INSN_181DBD8D1
        endif

		INSN_181DBD8D1:
		ulong local19 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality()

		if (boolean3 == False)
            goto INSN_181DBD90E
        endif

		this.FreeTrailMesh(local19) //(TrailMesh mesh)

		INSN_181DBD90E:
		ProjectM.Presentation.Trails.MeshType meshType2 = instance.EmitterData.MeshType
		System.Int32 local24 = meshType2.value__

		System.Int32 vertexStep2 = this.GetVertexStep()
		ProjectM.Presentation.Trails.GameObjectPool`1<ProjectM.Presentation.Trails.TrailSystemManager/MeshKey> _MeshPool = this._MeshPool

		UnityEngine.GameObject instance = _MeshPool.GetInstance()

		ProjectM.Presentation.Trails.TrailMesh component = instance.GetComponent<ProjectM.Presentation.Trails.TrailMesh>()

		UnityEngine.GameObject gameObject = component.gameObject

		UnityEngine.Transform transform = gameObject.transform

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single = zero.z

		transform.set_localPosition()

		UnityEngine.GameObject gameObject2 = component.gameObject

		gameObject2.SetActive(True) //(Boolean value)

		UnityEngine.GameObject gameObject3 = .gameObject
		System.Int32 layer = instance.EmitterData.Layer

		gameObject3.layer = layer
		ProjectM.Presentation.Trails.StunParticleSystem particleSystem2 = instance.ParticleSystem

		ProjectM.Presentation.Trails.ParticleArrayData particleArrayData = .GetParticleArrayData()
		ProjectM.Presentation.Trails.ParticlePositionData[] positionData = particleArrayData.PositionData

		.UpdateMesh()

		if ( != 0)

		    UnityEngine.Transform transform2 = .transform
		    System.Single single2 = instance.EmitterData.Position.z

		    transform2.set_position()

		    UnityEngine.Transform transform3 = transform2.transform
		    UnityEngine.Quaternion rotation = instance.EmitterData.Rotation

		    transform3.rotation = rotation
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailSystemManager
	System.Int32 CalculateVerticesNeeded(System.Int32 particleCount, ProjectM.Presentation.Trails.MeshType meshType)

		if (meshType != 0)

		    if (meshType != 1)

		        if (meshType != 2)
		            ulong local3 = 0
		            return local3
		        endif
                
		        return 
		    endif
            
		    return 
		endif
        
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailSystemManager
	System.Int32 GetVertexStep(System.Int32 particles, ProjectM.Presentation.Trails.MeshType meshType)
		System.Int32 local3 = meshType.value__
		ulong local4 = 0

		if (local3 != 1)

		    if (local3 == 2)
		    endif
            
		    System.Int32[] tRAIL_STEPS = ProjectM.Presentation.Trails.TrailSystemManager.TRAIL_STEPS
		    System.Int32 length = tRAIL_STEPS.Length

		    while (local4 < length)
		        System.Int32 int32 = tRAIL_STEPS[local4]

		        if (particles > int32)
		            local4 += 1
		        endwhile
                
		        goto INSN_181DBCB4E
                
		    endif
            
		    return local4
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailSystemManager
	System.Void FreeTrailMesh(ProjectM.Presentation.Trails.TrailMesh mesh)

		UnityEngine.GameObject gameObject = mesh.gameObject
		ulong local5 = 0

		gameObject.SetActive(local5) //(Boolean value)
		ProjectM.Presentation.Trails.MeshType _MeshType = mesh._MeshType
		ProjectM.Presentation.Trails.GameObjectPool`1<ProjectM.Presentation.Trails.TrailSystemManager/MeshKey> _MeshPool = this._MeshPool
		System.Int32 _MaxParticleCount = mesh._MaxParticleCount

		UnityEngine.GameObject gameObject2 = mesh.gameObject

		_MeshPool.ReturnInstance()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailSystemManager
	ProjectM.Presentation.Trails.TrailMesh GetFreeTrailMesh(System.Int32 particles, ProjectM.Presentation.Trails.MeshType meshType)
		System.Int32 local3 = meshType.value__

		System.Int32 vertexStep = this.GetVertexStep()
		ProjectM.Presentation.Trails.GameObjectPool`1<ProjectM.Presentation.Trails.TrailSystemManager/MeshKey> _MeshPool = this._MeshPool

		UnityEngine.GameObject instance = _MeshPool.GetInstance()

		ProjectM.Presentation.Trails.TrailMesh component = instance.GetComponent<ProjectM.Presentation.Trails.TrailMesh>()

		UnityEngine.GameObject gameObject = component.gameObject

		UnityEngine.Transform transform = gameObject.transform

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single = zero.z

		transform.set_localPosition()

		UnityEngine.GameObject gameObject2 = component.gameObject

		gameObject2.SetActive(True) //(Boolean value)
		return component
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailSystemManager
	UnityEngine.GameObject CreateNewTrailMesh(ProjectM.Presentation.Trails.TrailSystemManager/MeshKey meshInfo)

		System.String string = .ToString()

		System.String string2 = System.String.Concat(" Mesh(", " Mesh(", string, ")") //(String str0, String str1, String str2, String str3)
		UnityEngine.GameObject gameObject = new UnityEngine.GameObject()

		gameObject..ctor(string2) //(String name)

		UnityEngine.Transform transform = gameObject.transform
		UnityEngine.Transform _ParticleMeshParent = this._ParticleMeshParent

		transform.parent = _ParticleMeshParent

		UnityEngine.MeshFilter meshFilter = gameObject.AddComponent<UnityEngine.MeshFilter>()

		UnityEngine.MeshRenderer meshRenderer = gameObject.AddComponent<UnityEngine.MeshRenderer>()
		ulong local16 = 0

		meshRenderer.shadowCastingMode = local16

		ProjectM.Presentation.Trails.TrailMesh trailMesh = gameObject.AddComponent<ProjectM.Presentation.Trails.TrailMesh>()

		trailMesh.Initialize()
		return gameObject
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailSystemManager
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.Presentation.Trails.StunParticleSystem> list = new System.Collections.Generic.List`1<ProjectM.Presentation.Trails.StunParticleSystem>()

		list..ctor()
		this._FreeSystems = list
		System.Collections.Generic.Stack`1<ProjectM.Presentation.Trails.TrailSystemID> stack = new System.Collections.Generic.Stack`1<ProjectM.Presentation.Trails.TrailSystemID>()

		stack..ctor()
		this._ToRemove = stack

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailSystemManager
	static System.Void .cctor()
		System.Int32[] local0 = new System.Int32[7]

		local0 = new System.Int32[] {32, 64, 128, 256, 512, 1024, 2048}
		ProjectM.Presentation.Trails.TrailSystemManager.TRAIL_STEPS = local0


