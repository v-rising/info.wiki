Type: InteractSystemClient


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager existingSystem = world.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.PostUpdateBarrier existingSystem3 = world3.GetExistingSystem<ProjectM.PostUpdateBarrier>()
		this._DestroyBarrierSystem = existingSystem3

		Unity.Entities.World world4 = base.World

		ProjectM.CollisionSystem existingSystem4 = world4.GetExistingSystem<ProjectM.CollisionSystem>()
		this._CollisionSystem = existingSystem4

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerDebugSettings = constant25

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		this._ServerTime = constant28

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor3 = SingletonAccessor`1.Create()
		this._DayNightCycle = constant31

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor4 = SingletonAccessor`1.Create()
		this._BalanceSettings = constant34
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient
	System.Void OnUpdate()
		ulong local5 = 0
		ulong local8 = 0
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkId> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Network.NetworkId>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		ProjectM.Terrain.TerrainManager _TerrainManager = this._TerrainManager

		ProjectM.Terrain.TerrainChunkLookup chunksAndComplete = .GetChunksAndComplete()
		ProjectM.CollisionSystem _CollisionSystem = this._CollisionSystem

		Unity.Physics.CollisionWorld collisionWorldAndComplete = _CollisionSystem.GetCollisionWorldAndComplete()
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		System.Int32 4 = 4
		System.Int32 3 = 3

		..ctor(4, 3) //(Int32 initialCapacity, Allocator allocator)
		SingletonAccessor`1<ProjectM.ServerTime> _ServerTime = this._ServerTime
		SingletonAccessor`1<ProjectM.DayNightCycle> _DayNightCycle = this._DayNightCycle
		SingletonAccessor`1<ProjectM.ServerGameBalanceSettings> _BalanceSettings = this._BalanceSettings
		SingletonAccessor`1<ProjectM.SyncedServerDebugSettings> _ServerDebugSettings = this._ServerDebugSettings

		ProjectM.InteractValidator interactValidator = ProjectM.InteractValidator.Create()

		Unity.Entities.BufferFromEntity`1<ProjectM.InteractAbilityBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.InteractAbilityBuffer>()
		  = bufferFromEntity.
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem2 = this._PrefabCollectionSystem
		SingletonAccessor`1<ProjectM.ServerTime> _ServerTime2 = this._ServerTime
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap2 = _PrefabCollectionSystem2._PrefabGuidToEntityMap
		SingletonAccessor`1<ProjectM.DayNightCycle> _DayNightCycle2 = this._DayNightCycle
		SingletonAccessor`1<ProjectM.ServerGameBalanceSettings> _BalanceSettings2 = this._BalanceSettings
		SingletonAccessor`1<ProjectM.SyncedServerDebugSettings> _ServerDebugSettings2 = this._ServerDebugSettings

		ProjectM.GameplayConditionChecker gameplayConditionChecker = ProjectM.GameplayConditionChecker.Create()

		ProjectM.AbilityGetters abilityGetters = ProjectM.AbilityGetters.Create()

		System.Boolean boolean = .HasSingleton()

		if (boolean != False)

		    T singleton = .GetSingleton()
		endif
        

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>InteractEventJob_entityQuery = this.<>InteractEventJob_entityQuery
		ulong local69 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled == False)
            goto INSN_1828DAE8A
        endif
		 += 8

		INSN_1828DAE8A:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Gameplay.Systems.InteractSystemClient/ProjectM.Gameplay.Systems.<>c__DisplayClass_InteractEventJob.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>InteractEventJob_profilerMarker = this.<>InteractEventJob_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Gameplay.Systems.InteractSystemClient/ProjectM.Gameplay.Systems.<>c__DisplayClass_InteractEventJob>()
		System.Int64 local75 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant80 != 0)
            goto INSN_1828DAF74
        endif

		if (local75 == 0)
            goto INSN_1828DAF13
        endif
		System.UInt32 local77 = local75 - 1

		INSN_1828DAF13:

		.WriteToDisplayClass()

		.Dispose()

		if (constant86 != 0)
            goto INSN_1828DAF84
        endif
		return

		INSN_1828DAF74:
		throw new System.NullReferenceException()

		INSN_1828DAF84:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient
	System.Void OnCreateForCompiler()

		if (constant1 == 0)
		endif
        

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.Gameplay.Systems.InteractSystemClient.<>GetEntityQuery_ForInteractEventJob_From()
		this.<>InteractEventJob_entityQuery = constant8
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.InteractSystemClient/ProjectM.Gameplay.Systems.<>c__DisplayClass_InteractEventJob.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Gameplay.Systems.InteractSystemClient/ProjectM.Gameplay.Systems.<>c__DisplayClass_InteractEventJob.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.Systems.InteractSystemClient/ProjectM.Gameplay.Systems.<>c__DisplayClass_InteractEventJob.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant18 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("InteractEventJob", {'constant18' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>InteractEventJob_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForInteractEventJob_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[5]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalControlled>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Interactor>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityAimData>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityBar_Client>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[4] = componentType5
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant37
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient
	static System.Void Initialize$<>c__DisplayClass_InteractEventJob_RunWithoutJobSystem_000014D9$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


