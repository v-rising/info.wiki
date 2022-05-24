Type: CreateGameplayEvents


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.CollisionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.CollisionSystem>()
		this._CollisionSystem = orCreateSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = orCreateSystem2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.CreateGameplayEventOnDamageTaken>()
		local7[0] = componentType

		[instruction error - managed method being called is null]
		this._CreateGameplayEventsOnDamageTakenQuery = constant23

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerDebugSettings = constant26

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		this._BalanceSettings = constant29

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor3 = SingletonAccessor`1.Create()
		this._DayNightCycle = constant32

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor4 = SingletonAccessor`1.Create()
		this._ServerTime = constant36
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents
	System.Void OnUpdate()
		System.Int64 local1 = 0x4B50
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0
		System.Int64 local6 = 0xA38
		ulong local7 = 0
		System.Int64 local8 = 832
		ulong local9 = 0
		System.Int64 local10 = 0xA00
		ulong local11 = 0
		System.Int64 local12 = 0x9A0
		ulong local13 = 0
		System.Int64 local14 = 488
		ulong local15 = 0
		System.Int32 104 = 104
		ulong local16 = 0
		System.Int64 local17 = 224
		ulong local18 = 0
		System.Int64 local19 = 0x9B0
		ulong local20 = 0
		System.Int64 local21 = 256
		ulong local22 = 0
		System.Int64 local23 = 216
		ulong local24 = 0
		System.Int64 local25 = 216
		ulong local26 = 0
		System.Int64 local27 = 216
		ulong local28 = 0
		System.Int32 80 = 80
		ulong local29 = 0
		System.Int64 local30 = 0xD88
		ProjectM.PrefabCollectionSystem local31 = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> local32 = local31._PrefabGuidToEntityMap
		ProjectM.CollisionSystem local33 = this._CollisionSystem
		ulong local34 = 0

		Unity.Physics.CollisionWorld local35 = local33.GetCollisionWorldAndComplete()
		Unity.Physics.Broadphase local36 = local35.Broadphase
		  = local35.
		  = local35.
		  = local35.
		  = local35.
		  = local35.
		  = local35.
		Unity.Physics.Broadphase local37 = local35.Broadphase
		  = local35.
		  = local35.
		  = local35.
		  = local35.
		  = local35.
		System.Int32 4 = 4
		System.Int32 3 = 3

		..ctor(4, 3) //(Int32 initialCapacity, Allocator allocator)
		ulong local38 = 0
		System.Int64 local39 = 176
		SingletonAccessor`1<ProjectM.ServerTime> local40 = this._ServerTime
		SingletonAccessor`1<ProjectM.DayNightCycle> local41 = this._DayNightCycle
		SingletonAccessor`1<ProjectM.ServerGameBalanceSettings> local42 = this._BalanceSettings
		SingletonAccessor`1<ProjectM.SyncedServerDebugSettings> local43 = this._ServerDebugSettings

		ProjectM.GameplayConditionChecker local50 = ProjectM.GameplayConditionChecker.Create()
		System.Int64 local51 = 0x8A8
		ulong local52 = 0
		ulong local53 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)
		System.Int64 local54 = 1

		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayCondition> local55 = .GetBufferFromEntity<ProjectM.GameplayCondition>()
		  = local55.
		System.Int64 local57 = 1

		Unity.Entities.BufferFromEntity`1<ProjectM.CreateGameplayEventsOnHit> local58 = .GetBufferFromEntity<ProjectM.CreateGameplayEventsOnHit>()
		  = local58.
		System.Int64 local60 = 1

		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayConditionGroup> local61 = .GetBufferFromEntity<ProjectM.GameplayConditionGroup>()
		  = local61.
		ulong local63 = 0

		System.Boolean local64 = .HasSingleton()

		if (local64 != False)

		    T local65 = .GetSingleton()
		endif
        
		ulong local66 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription local67 = base.Entities
		ulong local68 = 0

		.ScheduleTimeInitialize()
		ulong local69 = 0

		base.CompleteDependency()
		Unity.Entities.EntityQuery local70 = this.<>CreateEventOnHit_entityQuery
		ulong local71 = 0

		System.Boolean local72 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (local72 == False)
            goto INSN_1810EAAC8
        endif
		 += 8

		INSN_1810EAAC8:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate local73 = ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnHit.s_RunWithoutJobSystemDelegateFieldNoBurst
		ulong local74 = 0
		Unity.Profiling.ProfilerMarker local75 = this.<>CreateEventOnHit_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnHit>()
		System.Int64 local77 = 1
		ulong local78 = 0
		ulong local79 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant116 != 0)
            goto INSN_1810EC018
        endif

		if (local77 == 0)
            goto INSN_1810EAB65
        endif
		System.UInt32 local80 = local77 - 1

		INSN_1810EAB65:
		ulong local81 = 0

		.WriteToDisplayClass()
		ulong local82 = 0

		Unity.Entities.EntityManager local83 = .EntityManager
		ulong local85 = 0

		.DestroyEntity()
		ulong local86 = 0

		Unity.Entities.EntityManager local87 = .EntityManager
		ulong local88 = 0

		[instruction error - managed method being called is null]
		ulong local89 = 0

		.Dispose()
		ulong local90 = 0
		ulong local91 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)
		ulong local92 = 0

		Unity.Entities.BufferFromEntity`1<ProjectM.CreateGameplayEventsOnDirectionalShieldTrigger> local93 = .GetBufferFromEntity<ProjectM.CreateGameplayEventsOnDirectionalShieldTrigger>()
		  = local93.
		System.Int64 local97 = 1

		Unity.Entities.BufferFromEntity`1<ProjectM.TriggerDirectionalShieldOnGameplayEvent> local98 = .GetBufferFromEntity<ProjectM.TriggerDirectionalShieldOnGameplayEvent>()
		  = local98.
		ulong local100 = 0

		ProjectM.DirectionalShieldFilterCheck local101 = ProjectM.DirectionalShieldFilterCheck.Create()
		System.Int64 local102 = 2
		  = local101.
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Projectile> local103 = local101.GetProjectile
		Unity.Entities.LookupCache local104 = local101.GetProjectile.m_Cache
		ProjectM.TeamChecker local105 = local101.TeamChecker
		System.Int32 local106 = local101.TeamChecker._GetUnitTeam.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Gameplay.Systems.HitTriggerEvent>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>CreateEventOnHit_entityQuery = constant62
		this._EventQuery = constant63
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnHit.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnHit.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnHit.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant73 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CreateEventOnHit", {'constant73' (constant value of type System.UInt16)}, local16, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CreateEventOnHit_profilerMarker = intPtr
		System.Int64 local20 = 1
		Unity.Entities.EntityQueryDesc[] local21 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local21[0] = entityQueryDesc2
		System.Int64 local24 = 2
		Unity.Entities.ComponentType[] local25 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.GameplayEvent>()
		local25[0] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local25[1] = componentType3
		entityQueryDesc2.All = local25

		[instruction error - managed method being called is null]
		this.<>TriggerDirectionalShieldOnGameplayEvent_entityQuery = constant92
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local31 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local31, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerDirectionalShieldOnGameplayEvent.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerDirectionalShieldOnGameplayEvent.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerDirectionalShieldOnGameplayEvent.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local35 = 0
		ulong local36 = 0
		System.Int32 constant102 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("TriggerDirectionalShieldOnGameplayEvent", {'constant102' (constant value of type System.UInt16)}, local35, local36) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>TriggerDirectionalShieldOnGameplayEvent_profilerMarker = intPtr2
		System.Int64 local38 = 1
		Unity.Entities.EntityQueryDesc[] local39 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local39[0] = entityQueryDesc3
		System.Int64 local42 = 2
		Unity.Entities.ComponentType[] local43 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.GameplayEvent>()
		local43[0] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local43[1] = componentType5
		entityQueryDesc3.All = local43

		[instruction error - managed method being called is null]
		this.<>TriggerCounterOnGameplayEvent_entityQuery = constant121
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local49 = 0

		jobChunkRunWithoutJobSystemDelegate5..ctor(local49, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerCounterOnGameplayEvent.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerCounterOnGameplayEvent.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerCounterOnGameplayEvent.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		ulong local53 = 0
		ulong local54 = 0
		System.Int32 constant131 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("TriggerCounterOnGameplayEvent", {'constant131' (constant value of type System.UInt16)}, local53, local54) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>TriggerCounterOnGameplayEvent_profilerMarker = intPtr3
		System.Int64 local56 = 1
		Unity.Entities.EntityQueryDesc[] local57 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc4 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc4..ctor()
		local57[0] = entityQueryDesc4
		System.Int64 local60 = 2
		Unity.Entities.ComponentType[] local61 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CounterTriggerEvent>()
		local61[0] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local61[1] = componentType7
		entityQueryDesc4.All = local61

		[instruction error - managed method being called is null]
		this.<>CreateEventCounterTrigger_entityQuery = constant150
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate7 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local67 = 0

		jobChunkRunWithoutJobSystemDelegate7..ctor(local67, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventCounterTrigger.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate7
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventCounterTrigger.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate8 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst4) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventCounterTrigger.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate8
		ulong local71 = 0
		ulong local72 = 0
		System.Int32 constant160 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CreateEventCounterTrigger", {'constant160' (constant value of type System.UInt16)}, local71, local72) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CreateEventCounterTrigger_profilerMarker = intPtr4
		System.Int64 local74 = 1
		Unity.Entities.EntityQueryDesc[] local75 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc5 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc5..ctor()
		local75[0] = entityQueryDesc5
		System.Int64 local78 = 2
		Unity.Entities.ComponentType[] local79 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DirectionalShieldTriggerEvent>()
		local79[0] = componentType8

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local79[1] = componentType9
		entityQueryDesc5.All = local79

		[instruction error - managed method being called is null]
		this.<>CreateEventShieldTrigger_entityQuery = constant179
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate9 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local85 = 0

		jobChunkRunWithoutJobSystemDelegate9..ctor(local85, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventShieldTrigger.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate9
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst5 = ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventShieldTrigger.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate10 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst5) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventShieldTrigger.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate10
		ulong local89 = 0
		ulong local90 = 0
		System.Int32 constant189 = 1

		System.IntPtr intPtr5 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CreateEventShieldTrigger", {'constant189' (constant value of type System.UInt16)}, local89, local90) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CreateEventShieldTrigger_profilerMarker = intPtr5
		System.Int64 local92 = 1
		Unity.Entities.EntityQueryDesc[] local93 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc6 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc6..ctor()
		local93[0] = entityQueryDesc6
		System.Int64 local96 = 2
		Unity.Entities.ComponentType[] local97 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CreateGameplayEventOnInventoryChange>()
		local97[0] = componentType10

		Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.ReadOnly<ProjectM.InventoryOwner>()
		local97[1] = componentType11
		entityQueryDesc6.All = local97

		[instruction error - managed method being called is null]
		this.<>CreateGameplayEventOnInventoryChange_entityQuery = constant208
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate11 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local103 = 0

		jobChunkRunWithoutJobSystemDelegate11..ctor(local103, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateGameplayEventOnInventoryChange.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate11
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst6 = ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateGameplayEventOnInventoryChange.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate12 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst6) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateGameplayEventOnInventoryChange.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate12
		ulong local107 = 0
		ulong local108 = 0
		System.Int32 constant218 = 1

		System.IntPtr intPtr6 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CreateGameplayEventOnInventoryChange", {'constant218' (constant value of type System.UInt16)}, local107, local108) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CreateGameplayEventOnInventoryChange_profilerMarker = intPtr6
		System.Int64 local110 = 1
		Unity.Entities.EntityQueryDesc[] local111 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc7 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc7..ctor()
		local111[0] = entityQueryDesc7
		System.Int64 local114 = 1
		Unity.Entities.ComponentType[] local115 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DeathEvent>()
		local115[0] = componentType12
		entityQueryDesc7.All = local115

		[instruction error - managed method being called is null]
		this.<>CreateEventOnDeath_entityQuery = constant234
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate13 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local120 = 0

		jobChunkRunWithoutJobSystemDelegate13..ctor(local120, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnDeath.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate13
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst7 = ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnDeath.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate14 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst7) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnDeath.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate14
		ulong local124 = 0
		ulong local125 = 0
		System.Int32 constant244 = 1

		System.IntPtr intPtr7 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CreateEventOnDeath", {'constant244' (constant value of type System.UInt16)}, local124, local125) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CreateEventOnDeath_profilerMarker = intPtr7
		System.Int64 local127 = 1
		Unity.Entities.EntityQueryDesc[] local128 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc8 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc8..ctor()
		local128[0] = entityQueryDesc8
		System.Int64 local131 = 1
		Unity.Entities.ComponentType[] local132 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType13 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DamageTakenEvent>()
		local132[0] = componentType13
		entityQueryDesc8.All = local132

		[instruction error - managed method being called is null]
		this.<>CreateEventOnDamageTaken_entityQuery = constant260
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate15 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local137 = 0

		jobChunkRunWithoutJobSystemDelegate15..ctor(local137, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnDamageTaken.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate15
		ulong local138 = 0
		ulong local139 = 0
		System.Int32 constant266 = 1

		System.IntPtr intPtr8 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CreateEventOnDamageTaken", {'constant266' (constant value of type System.UInt16)}, local138, local139) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CreateEventOnDamageTaken_profilerMarker = intPtr8
		System.Int64 local141 = 1
		Unity.Entities.EntityQueryDesc[] local142 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc9 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc9..ctor()
		local142[0] = entityQueryDesc9
		System.Int64 local145 = 1
		Unity.Entities.ComponentType[] local146 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType14 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastStartedEvent>()
		local146[0] = componentType14
		entityQueryDesc9.All = local146

		[instruction error - managed method being called is null]
		this.<>CreateEventOnAbilityUse_entityQuery = constant282
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate16 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local151 = 0

		jobChunkRunWithoutJobSystemDelegate16..ctor(local151, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityUse.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate16
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst8 = ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityUse.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate17 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst8) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityUse.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate17
		ulong local155 = 0
		ulong local156 = 0
		System.Int32 constant292 = 1

		System.IntPtr intPtr9 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CreateEventOnAbilityUse", {'constant292' (constant value of type System.UInt16)}, local155, local156) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CreateEventOnAbilityUse_profilerMarker = intPtr9
		System.Int64 local158 = 1
		Unity.Entities.EntityQueryDesc[] local159 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc10 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc10..ctor()
		local159[0] = entityQueryDesc10
		System.Int64 local162 = 1
		Unity.Entities.ComponentType[] local163 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType15 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastFinishedEvent>()
		local163[0] = componentType15
		entityQueryDesc10.All = local163

		[instruction error - managed method being called is null]
		this.<>CreateEventOnAbilityCast_entityQuery = constant308
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate18 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local168 = 0

		jobChunkRunWithoutJobSystemDelegate18..ctor(local168, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityCast.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate18
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst9 = ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityCast.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate19 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst9) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityCast.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate19
		ulong local172 = 0
		ulong local173 = 0
		System.Int32 constant318 = 1

		System.IntPtr intPtr10 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CreateEventOnAbilityCast", {'constant318' (constant value of type System.UInt16)}, local172, local173) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CreateEventOnAbilityCast_profilerMarker = intPtr10
		System.Int64 local175 = 1
		Unity.Entities.EntityQueryDesc[] local176 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc11 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc11..ctor()
		local176[0] = entityQueryDesc11
		System.Int64 local179 = 1
		Unity.Entities.ComponentType[] local180 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType16 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityPostCastFinishedEvent>()
		local180[0] = componentType16
		entityQueryDesc11.All = local180

		[instruction error - managed method being called is null]
		this.<>CreateEventOnAbilityPostCast_entityQuery = constant334
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate20 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local185 = 0

		jobChunkRunWithoutJobSystemDelegate20..ctor(local185, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityPostCast.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate20



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCreateEventOnHit_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Gameplay.Systems.HitTriggerEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForTriggerDirectionalShieldOnGameplayEvent_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.GameplayEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForTriggerCounterOnGameplayEvent_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.GameplayEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCreateEventCounterTrigger_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.CounterTriggerEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCreateEventShieldTrigger_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.DirectionalShieldTriggerEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCreateGameplayEventOnInventoryChange_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.CreateGameplayEventOnInventoryChange>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.InventoryOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCreateEventOnDeath_From(Unity.Entities.ComponentSystemBase componentSystem)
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

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCreateEventOnDamageTaken_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.DamageTakenEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCreateEventOnAbilityUse_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastStartedEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCreateEventOnAbilityCast_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastFinishedEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCreateEventOnAbilityPostCast_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityPostCastFinishedEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCreateEventOnAbilityInterrupt_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityInterruptedEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob12_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.GameplayEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents
	static System.Void Initialize$<>c__DisplayClass_CreateEventOnHit_RunWithoutJobSystem_00001256$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents
	static System.Void Initialize$<>c__DisplayClass_TriggerDirectionalShieldOnGameplayEvent_RunWithoutJobSystem_0000125F$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents
	static System.Void Initialize$<>c__DisplayClass_TriggerCounterOnGameplayEvent_RunWithoutJobSystem_00001268$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents
	static System.Void Initialize$<>c__DisplayClass_CreateEventCounterTrigger_RunWithoutJobSystem_00001271$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents
	static System.Void Initialize$<>c__DisplayClass_CreateEventShieldTrigger_RunWithoutJobSystem_0000127A$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents
	static System.Void Initialize$<>c__DisplayClass_CreateGameplayEventOnInventoryChange_RunWithoutJobSystem_00001283$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents
	static System.Void Initialize$<>c__DisplayClass_CreateEventOnDeath_RunWithoutJobSystem_0000128C$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents
	static System.Void Initialize$<>c__DisplayClass_CreateEventOnAbilityUse_RunWithoutJobSystem_0000129E$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents
	static System.Void Initialize$<>c__DisplayClass_CreateEventOnAbilityCast_RunWithoutJobSystem_000012A7$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents
	static System.Void Initialize$<>c__DisplayClass_CreateEventOnAbilityPostCast_RunWithoutJobSystem_000012B0$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents
	static System.Void Initialize$<>c__DisplayClass_CreateEventOnAbilityInterrupt_RunWithoutJobSystem_000012B9$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob12_RunWithoutJobSystem_000012C2$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


