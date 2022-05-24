Type: HandleGameplayEventsSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	System.Void OnCreate()
		ulong local1 = 0

		Unity.Entities.World local2 = base.World

		ProjectM.PostUpdateBarrier local3 = local2.GetOrCreateSystem<ProjectM.PostUpdateBarrier>()
		this._HealthChangeBarrier = local3
		ulong local4 = 0

		Unity.Entities.World local5 = base.World

		ProjectM.SpawnBarrier local6 = local5.GetOrCreateSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrierSystem = local6
		ulong local7 = 0

		Unity.Entities.World local8 = base.World

		ProjectM.PrefabCollectionSystem local9 = local8.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = local9
		ulong local10 = 0

		Unity.Entities.World local11 = base.World

		ProjectM.CollisionSystem local12 = local11.GetOrCreateSystem<ProjectM.CollisionSystem>()
		this._CollisionSystem = local12
		Unity.Entities.ComponentType[] local13 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType local14 = Unity.Entities.ComponentType.ReadOnly<ProjectM.GameplayEvent>()
		ulong local15 = 0
		local13[0] = local14

		[instruction error - managed method being called is null]
		ulong local16 = 0
		this._GameplayEventsQuery = constant45

		Unity.Entities.World local17 = base.World

		ProjectM.Scripting.ServerScriptMapper local18 = local17.GetExistingSystem<ProjectM.Scripting.ServerScriptMapper>()
		this._ScriptMapper = local18
		ulong local19 = 0

		Unity.Entities.World local20 = base.World

		ProjectM.GameDataSystem local21 = local20.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = local21
		ulong local22 = 0

		Unity.Entities.World local23 = base.World

		ProjectM.VBloodSystem local24 = local23.GetOrCreateSystem<ProjectM.VBloodSystem>()
		this._VBloodSystem = local24
		ulong local25 = 0

		..ctor(4, 4) //(Int32 initialCapacity, Allocator allocator)
		ulong local26 = 0
		Unity.Entities.EntityQuery local27 = this._GameplayEventsQuery
		this._CachedTeamsChecked = local25

		base.RequireForUpdate(local27) //(EntityQuery query)
		ulong local28 = 0

		Unity.Entities.EntityManager local29 = base.EntityManager

		SingletonAccessor`1<T> local30 = SingletonAccessor`1.Create()
		ulong local31 = 0
		this._ServerDebugSettings = constant61

		Unity.Entities.EntityManager local32 = base.EntityManager

		SingletonAccessor`1<T> local33 = SingletonAccessor`1.Create()
		ulong local34 = 0
		this._DayNightCycle = constant64

		Unity.Entities.EntityManager local35 = base.EntityManager

		SingletonAccessor`1<T> local36 = SingletonAccessor`1.Create()
		ulong local37 = 0
		this._ServerTime = constant67

		Unity.Entities.EntityManager local38 = base.EntityManager

		SingletonAccessor`1<T> local39 = SingletonAccessor`1.Create()
		ulong local40 = 0
		this._BalanceSettings = constant70

		Unity.Entities.EntityManager local41 = base.EntityManager

		SingletonAccessor`1<T> local42 = SingletonAccessor`1.Create()
		ulong local43 = 0
		this._WorldFrame = constant73

		Unity.Entities.World local44 = base.World

		ProjectM.Terrain.TerrainManager local45 = local44.GetOrCreateSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = local45
		ulong local46 = 0

		ProjectM.Tiles.TileMapCollisionMath/TilePolygons local47 = ProjectM.Tiles.TileCollisionHelper.CreateLinePolygon()
		this._TilePolygons = constant77
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local48 = local47.TriangleTopLeft
		this._TilePolygons.TriangleTopLeft = local48
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local49 = local47.TriangleTopRight
		this._TilePolygons.TriangleTopRight = local49
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local50 = local47.TriangleBottomLeft
		this._TilePolygons.TriangleBottomLeft = local50
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local51 = local47.TriangleBottomRight
		this._TilePolygons.TriangleBottomRight = local51



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	System.Void OnUpdate()
		System.Int64 local1 = 0x15880
		ulong local3 = 0
		System.Int64 local4 = 240
		ulong local5 = 0
		ulong local6 = 0
		System.Int64 local7 = 0x1830
		ulong local8 = 0
		System.Int64 local9 = 0x1848
		ulong local10 = 0
		System.Int64 local11 = 0x1848
		ulong local12 = 0
		System.Int64 local13 = 208
		ulong local16 = 0
		System.Int32 104 = 104
		ulong local17 = 0
		System.Int64 local18 = 288
		ulong local19 = 0
		System.Int64 local20 = 288
		ulong local21 = 0
		System.Int64 local22 = 0x958
		ulong local23 = 0
		System.Int64 local24 = 0x9D8
		ulong local25 = 0
		System.Int64 local26 = 248
		ulong local27 = 0
		System.Int32 88 = 88
		ulong local28 = 0
		System.Int64 local29 = 0xB08
		ulong local30 = 0
		System.Int64 local31 = 0x980
		ulong local32 = 0
		System.Int64 local33 = 0x1010
		ulong local34 = 0
		System.Int64 local35 = 0x9E0
		ulong local36 = 0
		System.Int64 local37 = 0x940
		ulong local38 = 0
		System.Int64 local39 = 0xB18
		ulong local40 = 0
		System.Int64 local41 = 0x9C8
		ulong local42 = 0
		System.Int64 local43 = 0xA50
		ulong local44 = 0
		System.Int64 local45 = 0xB08
		ulong local46 = 0
		System.Int64 local47 = 0xBD8
		ulong local48 = 0
		System.Int64 local49 = 0x9D0
		ulong local50 = 0
		System.Int64 local51 = 0xB38
		ulong local52 = 0
		ulong local53 = 0
		System.Int64 local54 = 0xBF8
		ulong local55 = 0
		System.Int32 96 = 96
		ulong local56 = 0
		System.Int64 local57 = 0x8E0
		ulong local58 = 0
		System.Int64 local59 = 0x908
		ulong local60 = 0
		System.Int64 local61 = 0x8E8
		ulong local62 = 0
		ulong local63 = 0
		ulong local64 = 0
		ulong local65 = 0
		System.Int64 local66 = 0x1818
		SingletonAccessor`1<ProjectM.SyncedServerDebugSettings> local67 = this._ServerDebugSettings
		ulong local68 = 0

		ProjectM.SyncedServerDebugSettings local69 = ProjectM.SyncedServerDebugSettings.GetSmart()
		System.Boolean local71 = local69.AllWaypointsUnlocked
		System.Boolean local72 = local69.EveryoneIsAdmin
		System.Boolean local73 = local69._Initialized

		System.Boolean local74 = base.HasSingleton<ProjectM.LogEntitySpawnDestroy>()

		if (local74 != False)
		    System.Int64 local75 = 0x1820
		    System.Int64 local76 = 0x1820

		    ProjectM.WorldFrame local77 = .GetSingleton()
		    ulong local78 = 0

		    Unity.Entities.World local79 = base.World
		    ulong local80 = 0

		    Unity.Core.TimeData local81 = local79.Time
		    ulong local82 = 0

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription local83 = base.Entities
		    ulong local84 = 0
		    System.Int32 104 = 104
		    ulong local85 = 0

		    .ScheduleTimeInitialize()
		    ulong local86 = 0

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery local87 = this.<>DebugGameplayEvents_entityQuery
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate local88 = ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DebugGameplayEvents.s_RunWithoutJobSystemDelegateFieldNoBurst
		    ulong local89 = 0
		    Unity.Profiling.ProfilerMarker local90 = this.<>DebugGameplayEvents_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DebugGameplayEvents>()
		    System.Int64 local92 = 1
		    ulong local93 = 0

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant171 != 0)
                goto INSN_1808E6398
            endif

		    if (local92 != 0)
		        System.UInt32 local94 = local92 - 1
		    endif
            
		    ulong local95 = 0

		    .WriteToDisplayClass()
		endif
        
		ProjectM.PostUpdateBarrier local96 = this._HealthChangeBarrier
		ulong local97 = 0

		[instruction error - managed method being called is null]
		ProjectM.SpawnBarrier local99 = this._SpawnBarrierSystem
		ulong local100 = 0

		[instruction error - managed method being called is null]
		ProjectM.PrefabCollectionSystem local102 = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> local103 = local102._PrefabGuidToEntityMap
		ProjectM.CollisionSystem local104 = this._CollisionSystem
		ulong local105 = 0

		Unity.Physics.CollisionWorld local106 = local104.GetCollisionWorldAndComplete()
		Unity.Physics.Broadphase local107 = local106.Broadphase
		  = local106.
		  = local106.
		  = local106.
		  = local106.
		  = local106.
		  = local106.
		Unity.Physics.Broadphase local108 = local106.Broadphase
		  = local106.
		  = local106.
		  = local106.
		  = local106.
		  = local106.
		System.Int64 local109 = 4
		System.UInt32 local110 = local109 - 1

		..ctor()
		ulong local111 = 0
		System.Int64 local112 = 176
		SingletonAccessor`1<ProjectM.ServerTime> local113 = this._ServerTime
		SingletonAccessor`1<ProjectM.DayNightCycle> local114 = this._DayNightCycle
		SingletonAccessor`1<ProjectM.ServerGameBalanceSettings> local115 = this._BalanceSettings
		SingletonAccessor`1<ProjectM.SyncedServerDebugSettings> local116 = this._ServerDebugSettings

		ProjectM.GameplayConditionChecker local124 = ProjectM.GameplayConditionChecker.Create()
		System.Int64 local125 = 0x8A8
		ulong local126 = 0

		System.Boolean local127 = .HasSingleton()

		if (local127 == False)
            goto INSN_1808E34FD
        endif

		T local128 = .GetSingleton()

		INSN_1808E34FD:
		ulong local129 = 0
		ulong local130 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)
		System.Int64 local131 = 1

		Unity.Entities.BufferFromEntity`1<ProjectM.ReflectProjectileOnGameplayEvent> local132 = .GetBufferFromEntity<ProjectM.ReflectProjectileOnGameplayEvent>()
		  = local132.
		ulong local135 = 0

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> local136 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache local138 = local136.m_Cache
		ulong local139 = 0

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> local140 = .GetComponentDataFromEntity<ProjectM.Team>()
		Unity.Entities.LookupCache local142 = local140.m_Cache
		ulong local143 = 0

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> local144 = .GetComponentDataFromEntity<ProjectM.EntityOwner>()
		Unity.Entities.LookupCache local146 = local144.m_Cache
		ulong local147 = 0

		ProjectM.BuffUtility/GetBuffComponentsFuncs local148 = ProjectM.BuffUtility/GetBuffComponentsFuncs.Create()
		System.Int64 local149 = 2
		System.Int32 local150 = local148.Buff.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.GameplayEvent>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>DebugGameplayEvents_entityQuery = constant99
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DebugGameplayEvents.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local14 = 0
		ulong local15 = 0
		ulong local16 = 0
		System.Int32 constant105 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("DebugGameplayEvents", {'constant105' (constant value of type System.UInt16)}, local14, local16) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>DebugGameplayEvents_profilerMarker = intPtr
		System.Int64 local18 = 1
		Unity.Entities.EntityQueryDesc[] local19 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local19[0] = entityQueryDesc2
		System.Int64 local22 = 2
		Unity.Entities.ComponentType[] local23 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.GameplayEvent>()
		local23[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local23[1] = componentType4
		entityQueryDesc2.All = local23

		[instruction error - managed method being called is null]
		this.<>ReflectProjectileOnGameplayEvent_entityQuery = constant123
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local29 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local29, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ReflectProjectileOnGameplayEvent.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ReflectProjectileOnGameplayEvent.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ReflectProjectileOnGameplayEvent.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		ulong local33 = 0
		ulong local34 = 0
		System.Int32 constant133 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("ReflectProjectileOnGameplayEvent", {'constant133' (constant value of type System.UInt16)}, local33, local34) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>ReflectProjectileOnGameplayEvent_profilerMarker = intPtr2
		System.Int64 local36 = 1
		Unity.Entities.EntityQueryDesc[] local37 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local37[0] = entityQueryDesc3
		System.Int64 local40 = 2
		Unity.Entities.ComponentType[] local41 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.GameplayEvent>()
		local41[0] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local41[1] = componentType6
		entityQueryDesc3.All = local41

		[instruction error - managed method being called is null]
		this.<>ChangeAbilityOnGameplayEvent_entityQuery = constant151
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local47 = 0

		jobChunkRunWithoutJobSystemDelegate4..ctor(local47, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeAbilityOnGameplayEvent.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeAbilityOnGameplayEvent.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeAbilityOnGameplayEvent.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		ulong local51 = 0
		ulong local52 = 0
		System.Int32 constant161 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("ChangeAbilityOnGameplayEvent", {'constant161' (constant value of type System.UInt16)}, local51, local52) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>ChangeAbilityOnGameplayEvent_profilerMarker = intPtr3
		System.Int64 local54 = 1
		Unity.Entities.EntityQueryDesc[] local55 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc4 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc4..ctor()
		local55[0] = entityQueryDesc4
		System.Int64 local58 = 2
		Unity.Entities.ComponentType[] local59 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.GameplayEvent>()
		local59[0] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local59[1] = componentType8
		entityQueryDesc4.All = local59

		[instruction error - managed method being called is null]
		this.<>ChangeEnergyOnGameplayEvent_entityQuery = constant179
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local65 = 0

		jobChunkRunWithoutJobSystemDelegate6..ctor(local65, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeEnergyOnGameplayEvent.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeEnergyOnGameplayEvent.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate7 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeEnergyOnGameplayEvent.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate7
		ulong local69 = 0
		ulong local70 = 0
		System.Int32 constant189 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("ChangeEnergyOnGameplayEvent", {'constant189' (constant value of type System.UInt16)}, local69, local70) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>ChangeEnergyOnGameplayEvent_profilerMarker = intPtr4
		System.Int64 local72 = 1
		Unity.Entities.EntityQueryDesc[] local73 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc5 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc5..ctor()
		local73[0] = entityQueryDesc5
		System.Int64 local76 = 2
		Unity.Entities.ComponentType[] local77 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<ProjectM.GameplayEvent>()
		local77[0] = componentType9

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local77[1] = componentType10
		entityQueryDesc5.All = local77

		[instruction error - managed method being called is null]
		this.<>DealDamageOnGameplayEvent_entityQuery = constant207
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate8 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local83 = 0

		jobChunkRunWithoutJobSystemDelegate8..ctor(local83, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DealDamageOnGameplayEvent.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate8
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DealDamageOnGameplayEvent.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate9 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst4) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DealDamageOnGameplayEvent.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate9
		ulong local87 = 0
		ulong local88 = 0
		System.Int32 constant217 = 1

		System.IntPtr intPtr5 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("DealDamageOnGameplayEvent", {'constant217' (constant value of type System.UInt16)}, local87, local88) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>DealDamageOnGameplayEvent_profilerMarker = intPtr5
		System.Int64 local90 = 1
		Unity.Entities.EntityQueryDesc[] local91 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc6 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc6..ctor()
		local91[0] = entityQueryDesc6
		System.Int64 local94 = 2
		Unity.Entities.ComponentType[] local95 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.ReadOnly<ProjectM.GameplayEvent>()
		local95[0] = componentType11

		Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local95[1] = componentType12
		entityQueryDesc6.All = local95

		[instruction error - managed method being called is null]
		this.<>ForceCastOnGameplayEvent_entityQuery = constant235
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate10 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local101 = 0

		jobChunkRunWithoutJobSystemDelegate10..ctor(local101, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ForceCastOnGameplayEvent.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate10
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst5 = ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ForceCastOnGameplayEvent.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate11 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst5) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ForceCastOnGameplayEvent.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate11
		ulong local105 = 0
		ulong local106 = 0
		System.Int32 constant245 = 1

		System.IntPtr intPtr6 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("ForceCastOnGameplayEvent", {'constant245' (constant value of type System.UInt16)}, local105, local106) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>ForceCastOnGameplayEvent_profilerMarker = intPtr6
		System.Int64 local108 = 1
		Unity.Entities.EntityQueryDesc[] local109 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc7 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc7..ctor()
		local109[0] = entityQueryDesc7
		System.Int64 local112 = 2
		Unity.Entities.ComponentType[] local113 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType13 = Unity.Entities.ComponentType.ReadOnly<ProjectM.BloodBuffScript_Brute_HealthRegenBonus>()
		local113[0] = componentType13

		Unity.Entities.ComponentType componentType14 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local113[1] = componentType14
		entityQueryDesc7.All = local113

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob6_entityQuery = constant263
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate12 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local119 = 0

		jobChunkRunWithoutJobSystemDelegate12..ctor(local119, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob6.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate12
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst6 = ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob6.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate13 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst6) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob6.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate13
		ulong local123 = 0
		ulong local124 = 0
		System.Int32 constant273 = 1

		System.IntPtr intPtr7 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob6", {'constant273' (constant value of type System.UInt16)}, local123, local124) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob6_profilerMarker = intPtr7
		System.Int64 local126 = 1
		Unity.Entities.EntityQueryDesc[] local127 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc8 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc8..ctor()
		local127[0] = entityQueryDesc8
		System.Int64 local130 = 2
		Unity.Entities.ComponentType[] local131 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType15 = Unity.Entities.ComponentType.ReadOnly<ProjectM.GameplayEvent>()
		local131[0] = componentType15

		Unity.Entities.ComponentType componentType16 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local131[1] = componentType16
		entityQueryDesc8.All = local131

		[instruction error - managed method being called is null]
		this.<>HealOwnerOnGameplayEvent_entityQuery = constant291
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate14 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local137 = 0

		jobChunkRunWithoutJobSystemDelegate14..ctor(local137, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_HealOwnerOnGameplayEvent.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate14
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst7 = ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_HealOwnerOnGameplayEvent.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate15 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst7) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_HealOwnerOnGameplayEvent.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate15
		ulong local141 = 0
		ulong local142 = 0
		System.Int32 constant301 = 1

		System.IntPtr intPtr8 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("HealOwnerOnGameplayEvent", {'constant301' (constant value of type System.UInt16)}, local141, local142) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>HealOwnerOnGameplayEvent_profilerMarker = intPtr8
		System.Int64 local144 = 1
		Unity.Entities.EntityQueryDesc[] local145 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc9 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc9..ctor()
		local145[0] = entityQueryDesc9
		System.Int64 local148 = 2
		Unity.Entities.ComponentType[] local149 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType17 = Unity.Entities.ComponentType.ReadOnly<ProjectM.GameplayEvent>()
		local149[0] = componentType17

		Unity.Entities.ComponentType componentType18 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local149[1] = componentType18
		entityQueryDesc9.All = local149

		[instruction error - managed method being called is null]
		this.<>PlaySequenceOnGameplayEvent_entityQuery = constant319
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate16 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local155 = 0

		jobChunkRunWithoutJobSystemDelegate16..ctor(local155, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlaySequenceOnGameplayEvent.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate16
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst8 = ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlaySequenceOnGameplayEvent.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate17 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst8) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlaySequenceOnGameplayEvent.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate17
		ulong local159 = 0
		ulong local160 = 0
		System.Int32 constant329 = 1

		System.IntPtr intPtr9 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("PlaySequenceOnGameplayEvent", {'constant329' (constant value of type System.UInt16)}, local159, local160) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>PlaySequenceOnGameplayEvent_profilerMarker = intPtr9
		System.Int64 local162 = 1
		Unity.Entities.EntityQueryDesc[] local163 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc10 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc10..ctor()
		local163[0] = entityQueryDesc10



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForDebugGameplayEvents_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.GameplayEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForReflectProjectileOnGameplayEvent_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.GameplayEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForChangeAbilityOnGameplayEvent_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.GameplayEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForChangeEnergyOnGameplayEvent_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.GameplayEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForDealDamageOnGameplayEvent_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.GameplayEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForForceCastOnGameplayEvent_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.GameplayEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob6_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.BloodBuffScript_Brute_HealthRegenBonus>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForHealOwnerOnGameplayEvent_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.GameplayEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForPlaySequenceOnGameplayEvent_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.GameplayEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForDropFromTablesOnGameplayEvent_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.GameplayEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForPlayImpactOnGameplayEvent_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.GameplayEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForPlayBlinkSequenceOnGameplayEvent_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.GameplayEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForApplyBuffOnGameplayEvent_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.GameplayEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForRemoveBuffOnGameplayEvent_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.GameplayEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSpawnPrefabOnGameplayEvent_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.GameplayEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForTransformBuffTargetOnGameplayEvent_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.GameplayEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForApplyKnockbackOnGameplayEvent_From(Unity.Entities.ComponentSystemBase componentSystem)

		if (constant1 == 0)
		endif
        
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.GameplayEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForDestroyOnGameplayEvent_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.GameplayEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForGenerateAggroOnGameplayEvent_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.GameplayEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob19_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.MinionMaster>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSpawnMinionOnGameplayEvent_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.GameplayEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForChangeBloodOnGameplayEvent_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.GameplayEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForConsumeItemOnGameplayEvent_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.GameplayEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForDropItemOnGameplayEvent_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.GameplayEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForRunScriptOnGameplayEvent_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.GameplayEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForRemoveOnHitTrigger_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.HitTrigger>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static System.Void Initialize$<>c__DisplayClass_ReflectProjectileOnGameplayEvent_RunWithoutJobSystem_00001313$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static System.Void Initialize$<>c__DisplayClass_ChangeAbilityOnGameplayEvent_RunWithoutJobSystem_0000131C$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static System.Void Initialize$<>c__DisplayClass_ChangeEnergyOnGameplayEvent_RunWithoutJobSystem_00001325$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static System.Void Initialize$<>c__DisplayClass_DealDamageOnGameplayEvent_RunWithoutJobSystem_0000132E$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static System.Void Initialize$<>c__DisplayClass_ForceCastOnGameplayEvent_RunWithoutJobSystem_00001337$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob6_RunWithoutJobSystem_00001340$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static System.Void Initialize$<>c__DisplayClass_HealOwnerOnGameplayEvent_RunWithoutJobSystem_00001349$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static System.Void Initialize$<>c__DisplayClass_PlaySequenceOnGameplayEvent_RunWithoutJobSystem_00001352$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static System.Void Initialize$<>c__DisplayClass_DropFromTablesOnGameplayEvent_RunWithoutJobSystem_0000135B$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static System.Void Initialize$<>c__DisplayClass_PlayImpactOnGameplayEvent_RunWithoutJobSystem_00001364$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static System.Void Initialize$<>c__DisplayClass_PlayBlinkSequenceOnGameplayEvent_RunWithoutJobSystem_0000136D$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static System.Void Initialize$<>c__DisplayClass_ApplyBuffOnGameplayEvent_RunWithoutJobSystem_00001376$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static System.Void Initialize$<>c__DisplayClass_RemoveBuffOnGameplayEvent_RunWithoutJobSystem_0000137F$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static System.Void Initialize$<>c__DisplayClass_SpawnPrefabOnGameplayEvent_RunWithoutJobSystem_00001388$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static System.Void Initialize$<>c__DisplayClass_ApplyKnockbackOnGameplayEvent_RunWithoutJobSystem_0000139A$BurstDirectCall()

		if (constant1 == 0)
		endif
        
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static System.Void Initialize$<>c__DisplayClass_DestroyOnGameplayEvent_RunWithoutJobSystem_000013A3$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static System.Void Initialize$<>c__DisplayClass_GenerateAggroOnGameplayEvent_RunWithoutJobSystem_000013AC$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob19_RunWithoutJobSystem_000013B3$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static System.Void Initialize$<>c__DisplayClass_SpawnMinionOnGameplayEvent_RunWithoutJobSystem_000013BC$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem
	static System.Void Initialize$<>c__DisplayClass_RemoveOnHitTrigger_RunWithoutJobSystem_000013E7$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


