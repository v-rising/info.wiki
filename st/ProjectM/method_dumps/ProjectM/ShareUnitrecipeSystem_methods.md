Type: ShareUnitrecipeSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ShareUnitrecipeSystem
	System.Void OnCreate()
		ulong local1 = 0

		..ctor(4, 4) //(Int32 initialCapacity, Allocator allocator)
		this._CachedTeamsChecked = local1

		Unity.Entities.World world = base.World

		ProjectM.Network.NetworkIdSystem existingSystem = world.GetExistingSystem<ProjectM.Network.NetworkIdSystem>()
		this._NetworkIdSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.GameDataSystem existingSystem2 = world2.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShareUnitrecipeSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShareUnitrecipeSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Int32 104 = 104
		ulong local4 = 0
		ulong local5 = 0
		ProjectM.Network.NetworkIdSystem _NetworkIdSystem = this._NetworkIdSystem

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()

		Unity.Jobs.JobHandle dependency = .Dependency

		[instruction error - managed method being called is null]

		base.set_Dependency()

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		System.Boolean allWaypointsUnlocked = syncedServerDebugSettings.AllWaypointsUnlocked
		System.Boolean everyoneIsAdmin = syncedServerDebugSettings.EveryoneIsAdmin
		System.Boolean _Initialized = syncedServerDebugSettings._Initialized
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _CachedTeamsChecked = this._CachedTeamsChecked

		ProjectM.TeamCheckerMain teamCheckerMain = ProjectM.TeamCheckerMain.Create()
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = teamCheckerMain._TeamsChecked

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 104 = 104

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>ShareUnitrecipeJob_entityQuery = this.<>ShareUnitrecipeJob_entityQuery
		Unity.Profiling.ProfilerMarker <>ShareUnitrecipeJob_profilerMarker = this.<>ShareUnitrecipeJob_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>ShareUnitrecipeJob_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant26 == 0)

		    .WriteToDisplayClass()

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    .DestroyEntity()
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.ShareUnitrecipeSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShareUnitrecipeSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ShareUnitspawnerRecipesEvent>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local5[1] = componentType2
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		ulong local9 = 0
		ulong local10 = 0
		System.Int32 constant29 = 1
		this.<>ShareUnitrecipeJob_entityQuery = constant28
		this._EventQuery = constant30

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("ShareUnitrecipeJob", {'constant29' (constant value of type System.UInt16)}, local9, local10) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>ShareUnitrecipeJob_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShareUnitrecipeSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForShareUnitrecipeJob_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ShareUnitspawnerRecipesEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()


