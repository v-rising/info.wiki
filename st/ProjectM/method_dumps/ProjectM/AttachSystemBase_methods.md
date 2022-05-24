Type: AttachSystemBase


	Generated Pseudocode:

	Declaring Type: ProjectM.AttachSystemBase
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.AttachParentIdSystem existingSystem = world.GetExistingSystem<ProjectM.AttachParentIdSystem>()
		this._AttachParentIdSystem = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AttachSystemBase
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local4 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local8 = 0

		[instruction error - managed method being called is null]

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local8) //(IntPtr markerPtr)

		if (constant8 == 0)

		    [instruction error - managed method being called is null]

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    [instruction error - managed method being called is null]

		    .Dispose()
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.AttachSystemBase
	System.String GetNameAndPrefabGuid(Unity.Entities.Entity entity)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>()

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		System.String debugName = UnsafeEntityManagerUtility.GetDebugName(entityManager2, entity) //(EntityManager entityManager, Entity entity)

		System.String string = System.String.Format("{0} (Entity: {1}, PrefabGuid: {2})", debugName, debugName, local10) //(String format, Object arg0, Object arg1, Object arg2)
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.AttachSystemBase
	static System.Void UpdateDepthRecursively(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, System.Int32 depth)
		ulong local3 = 0

		.SetSharedComponentData<ProjectM.AttachedDepth>()

		System.Boolean boolean = .HasComponent<ProjectM.AttachedBuffer>(entity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer = .GetBuffer<ProjectM.AttachedBuffer>()
		    ulong local6 = 0

		    System.Int32 length = .Length

		    if (length > 0)
		        System.Int32 local9 = depth + 1

		        T item = .Item
		          = .

		        ProjectM.AttachSystemBase.UpdateDepthRecursively()

		        Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer2 = .GetBuffer<ProjectM.AttachedBuffer>()
		        local6 += 1

		        System.Int32 length2 = .Length
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AttachSystemBase
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AttachSystemBase
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.AttachSystemBase.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 constant6 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant5

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant6' (constant value of type System.UInt16)}, local4, local5) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AttachSystemBase
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Attach>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Attached>()
		local6[0] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.DisabledWaitingForSync>()
		local6[1] = componentType3
		entityQueryDesc.None = local6
		entityQueryDesc.Options = 10

		[instruction error - managed method being called is null]
		componentSystem. = constant35
		return componentSystem
		throw new System.NullReferenceException()


