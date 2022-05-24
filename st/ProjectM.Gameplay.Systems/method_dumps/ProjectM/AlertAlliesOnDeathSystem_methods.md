Type: AlertAlliesOnDeathSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.AlertAlliesOnDeathSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.CollisionDetectionSystem_Server existingSystem = world.GetExistingSystem<ProjectM.CollisionDetectionSystem_Server>()
		this._CollisionDetectionSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.SpawnBarrier existingSystem2 = world2.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.Terrain.TerrainManager existingSystem3 = world3.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem3

		Unity.Entities.World world4 = base.World

		ProjectM.FactionLookupSystem existingSystem4 = world4.GetExistingSystem<ProjectM.FactionLookupSystem>()
		this._FactionLookupSystem = existingSystem4

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._DayNightCycleAccessor = constant24

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		ulong local19 = 0
		this._ServerTimeAccessor = constant29

		..ctor(4, 4) //(Int32 initialCapacity, Allocator allocator)
		this._CachedTeamsChecked = local19
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertAlliesOnDeathSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertAlliesOnDeathSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		System.Int64 local4 = 752
		ulong local5 = 0
		ulong local6 = 0
		System.Int64 local7 = 464
		ProjectM.CollisionDetectionSystem_Server local8 = this._CollisionDetectionSystem

		ProjectM.CollisionDetection local9 = .GetCollisionDetectionAndComplete()
		ProjectM.Terrain.TerrainManager local11 = this._TerrainManager
		ulong local12 = 0

		ProjectM.Terrain.TerrainChunkLookup local13 = .GetChunksAndComplete()
		SingletonAccessor`1<ProjectM.DayNightCycle> local15 = this._DayNightCycleAccessor
		ulong local16 = 0

		ProjectM.TimeOfDay local17 = ProjectM.AiUtility.GetTimeOfDay(local15) //(SingletonAccessor`1 accessor)
		SingletonAccessor`1<ProjectM.ServerTime> local18 = this._ServerTimeAccessor
		ulong local19 = 0

		System.Double local20 = ProjectM.AiUtility.GetServerTime(local18) //(SingletonAccessor`1 accessor)
		ulong local21 = 0

		Unity.Entities.BufferFromEntity`1<ProjectM.AggroBuffer> local22 = .GetBufferFromEntity<ProjectM.AggroBuffer>()
		  = local22.
		ulong local24 = 0

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkLineOfSight> local25 = .GetBufferFromEntity<ProjectM.Terrain.ChunkLineOfSight>()
		  = local25.
		ulong local27 = 0

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights> local28 = .GetBufferFromEntity<ProjectM.Terrain.ChunkGameplayHeights>()
		  = local28.
		ulong local30 = 0

		Unity.Mathematics.Random local31 = ProjectM.RandomHelper.Create()
		ProjectM.SpawnBarrier local32 = this._SpawnBarrier
		ulong local33 = 0

		[instruction error - managed method being called is null]
		Unity.Collections.NativeList`1<Unity.Entities.Entity> local35 = this._CachedTeamsChecked

		.Clear()
		ulong local36 = 0

		ProjectM.TeamChecker local37 = ProjectM.TeamChecker.Create()
		System.Int64 local38 = 2
		System.Int32 local39 = local37._GetUnitTeam.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertAlliesOnDeathSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertAlliesOnDeathSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.DeathEvent>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant26
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AlertAlliesOnDeathSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.AlertAlliesOnDeathSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.AlertAlliesOnDeathSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		System.Int32 constant36 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant36' (constant value of type System.UInt16)}, local16, local17) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertAlliesOnDeathSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.DeathEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertAlliesOnDeathSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_0000004C$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


