Type: OnSpawnedSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.OnSpawnedSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Scripting.ServerScriptMapper existingSystem = world.GetExistingSystem<ProjectM.Scripting.ServerScriptMapper>()
		this._ScriptMapper = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.OnSpawnedSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Int32 2 = 2

		..ctor(2) //(Allocator label)
		ulong local4 = 0
		System.Int32 2 = 2

		..ctor(2) //(Allocator label)
		ProjectM.Scripting.ServerScriptMapper _ScriptMapper = this._ScriptMapper

		_ScriptMapper.PrepareDependencies(local1, local4) //(EntityCommandBufferSafe spawnCommandBuffer, EntityCommandBufferSafe destroyCommandBuffer)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local10 = 0

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant13 == 0)

		    if (local17 != 0)
		        System.UInt32 local19 = local17 - 1
		    endif
            

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    .DestroyEntity(local10) //(EntityQuery entityQuery)

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    [instruction error - managed method being called is null]

		    Unity.Entities.EntityManager entityManager3 = .EntityManager

		    [instruction error - managed method being called is null]

		    .FinalizeDependencies()
		    local17 += 1

		    .Dispose()

		    if (constant22 != 0)
                goto INSN_180F9CA79
            endif

		    if (local17 == 0)
                goto INSN_180F9CA36
            endif
		    System.UInt32 local32 = local17 - 1

		    if ( != 258)
                goto INSN_180F9CA36
            endif

		    INSN_180F9CA36:

		    .Dispose()

		    if (constant27 != 0)
                goto INSN_180F9CA84
            endif
		    return
		endif
        
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_180F9CA79:

		INSN_180F9CA84:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.OnSpawnedSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.OnSpawnedSystem
	System.Void <OnUpdate>b__3_0(ProjectM.Scripting.OnSpawnedCallback& onSpawnedCallback)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity spawnedEntity = onSpawnedCallback.SpawnedEntity

		System.Boolean boolean = .Exists(spawnedEntity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean2 = .Exists()

		    if (boolean2 != False)
		        ProjectM.Scripting.ServerScriptMapper _ScriptMapper = this._ScriptMapper

		        _ScriptMapper.CallOnSpawnedFunction()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.OnSpawnedSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Scripting.OnSpawnedCallback>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 constant26 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant25
		this._Query = constant27

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant26' (constant value of type System.UInt16)}, local8, local9) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.OnSpawnedSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Scripting.OnSpawnedCallback>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


