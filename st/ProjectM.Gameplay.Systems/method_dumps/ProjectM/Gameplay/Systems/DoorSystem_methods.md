Type: DoorSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DoorSystem
	System.Boolean get_IsServer()
		System.Boolean local1 = this.IsClient == False
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DoorSystem
	System.Void .ctor(System.Boolean isClient)

		base..ctor()
		this.IsClient = isClient
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DoorSystem
	System.Void OnCreate()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Disabled' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'DisabledTileModel' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		ulong local9 = 0

		..ctor(componentType, componentType2) //(ComponentType a, ComponentType b)
		this._DisablingComponents = local9
		this. = local9
		this. = local9
		this. = local9

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DoorSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local8 = 0

		[instruction error - managed method being called is null]

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local8) //(IntPtr markerPtr)

		if (constant7 == 0)

		    [instruction error - managed method being called is null]
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DoorSystem
	System.Void AutoCloseDoorTimer(ProjectM.Door& door)

		if (this.IsClient == False)
		    ulong local2 = 0

		    if (local2 < door.AutoCloseTime)

		        System.Boolean boolean = base.HasSingleton<ProjectM.ServerTime>()

		        if (boolean != False)

		            ProjectM.ServerTime singleton = .GetSingleton<ProjectM.ServerTime>()

		            if (constant11 != 0)
		                return
		            endif
                    
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DoorSystem
	System.Void Enable(Unity.Entities.Entity entity)
		ulong local3 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ulong local6 = 0

		System.Boolean boolean = this.Exists(entity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager
		      = this.
		      = this.
		      = this.

		    this.RemoveComponent(entity, local6) //(Entity entity, ComponentTypes componentTypes)
		    ulong local12 = 0

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.DoorChildren> buffer = this.GetBuffer<ProjectM.DoorChildren>(local12) //(Entity entity)

		    System.Int32 length = this.Length

		    if (length > 0)

		        Unity.Entities.EntityManager entityManager4 = base.EntityManager

		        ProjectM.DoorChildren item = this.Item
		          = this.
		          = this.
		          = this.

		        this.RemoveComponent()
		        ulong local21 = 0

		        Unity.Entities.EntityManager entityManager5 = base.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.DoorChildren> buffer2 = this.GetBuffer<ProjectM.DoorChildren>(local21) //(Entity entity)
		        local3 += 1

		        System.Int32 length2 = this.Length
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DoorSystem
	System.Void Disable(Unity.Entities.Entity entity)
		ulong local3 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ulong local6 = 0

		System.Boolean boolean = this.Exists(entity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager
		      = this.
		      = this.
		      = this.

		    this.AddComponents(entity, local6) //(Entity entity, ComponentTypes types)
		    ulong local12 = 0

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.DoorChildren> buffer = this.GetBuffer<ProjectM.DoorChildren>(local12) //(Entity entity)

		    System.Int32 length = this.Length

		    if (length > 0)

		        Unity.Entities.EntityManager entityManager4 = base.EntityManager

		        ProjectM.DoorChildren item = this.Item
		          = this.
		          = this.
		          = this.

		        this.AddComponents()
		        ulong local21 = 0

		        Unity.Entities.EntityManager entityManager5 = base.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.DoorChildren> buffer2 = this.GetBuffer<ProjectM.DoorChildren>(local21) //(Entity entity)
		        local3 += 1

		        System.Int32 length2 = this.Length
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DoorSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Door>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 constant28 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant27

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant28' (constant value of type System.UInt16)}, local8, local9) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		Unity.Entities.ComponentType[] local11 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServerTime>()
		local11[0] = componentType2

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ServerTime_20 = constant39
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DoorSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Door>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


