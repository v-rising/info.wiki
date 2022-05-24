Type: DropInInventoryOnSpawnSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.DropInInventoryOnSpawnSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem
		Unity.Entities.EntityQuery _Query = this._Query

		base.RequireForUpdate(_Query) //(EntityQuery query)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInInventoryOnSpawnSystem
	System.Void OnUpdate()
		ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemDataDropGroup> ItemGroupHashLookupMap = _GameDataSystem.<ItemGroupHashLookupMap>k__BackingField
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.DropTableData> DropTableDataHashLookupMap = _GameDataSystem.<DropTableDataHashLookupMap>k__BackingField
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> ItemHashLookupMap = _GameDataSystem.<ItemHashLookupMap>k__BackingField

		ProjectM.ServerGameBalanceSettings singleton = .GetSingleton<ProjectM.ServerGameBalanceSettings>()

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant23 == 0)

		    .WriteToDisplayClass()
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInInventoryOnSpawnSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInInventoryOnSpawnSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.DropInInventoryOnSpawnSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 constant8 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant7
		this._Query = constant9

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant8' (constant value of type System.UInt16)}, local4, local5) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServerGameBalanceSettings>()
		local7[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ServerGameBalanceSettings_14 = constant17
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInInventoryOnSpawnSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.InventoryOwner>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.DropInInventoryOnSpawn>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DropTableBuffer>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()


