Type: StartCraftingSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.StartCraftingSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Network.NetworkIdSystem existingSystem = world.GetExistingSystem<ProjectM.Network.NetworkIdSystem>()
		this._NetworkIdSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.GameDataSystem existingSystem2 = world2.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.ProgressionDependencySystem existingSystem3 = world3.GetExistingSystem<ProjectM.ProgressionDependencySystem>()
		this._ProgressionDependencySystem = existingSystem3

		Unity.Entities.World world4 = base.World

		ProjectM.PrefabCollectionSystem existingSystem4 = world4.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StartCraftingSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Int32 120 = 120
		ulong local4 = 0
		ulong local5 = 0
		ProjectM.Network.NetworkIdSystem _NetworkIdSystem = this._NetworkIdSystem

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()

		Unity.Jobs.JobHandle dependency = .Dependency

		[instruction error - managed method being called is null]

		base.set_Dependency()
		ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.RecipeData> RecipeHashLookupMap = _GameDataSystem.<RecipeHashLookupMap>k__BackingField
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.StationBonusData> StationBonusLookupMap = _GameDataSystem.<StationBonusLookupMap>k__BackingField

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings2 = ProjectM.SyncedServerDebugSettings.Get()
		ProjectM.GameDataSystem _GameDataSystem2 = this._GameDataSystem

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 120 = 120

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>StartCraftingJob_entityQuery = this.<>StartCraftingJob_entityQuery
		Unity.Profiling.ProfilerMarker <>StartCraftingJob_profilerMarker = this.<>StartCraftingJob_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>StartCraftingJob_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant27 == 0)

		    .WriteToDisplayClass()

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    .DestroyEntity()
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.StartCraftingSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StartCraftingSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.StartCraftItemEvent>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local5[1] = componentType2
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		ulong local9 = 0
		ulong local10 = 0
		System.Int32 constant29 = 1
		this.<>StartCraftingJob_entityQuery = constant28
		this._StartCraftItemEventQuery = constant30

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("StartCraftingJob", {'constant29' (constant value of type System.UInt16)}, local9, local10) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>StartCraftingJob_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StartCraftingSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForStartCraftingJob_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.StartCraftItemEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()


