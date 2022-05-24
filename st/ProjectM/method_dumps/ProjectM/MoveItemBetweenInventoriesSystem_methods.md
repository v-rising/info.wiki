Type: MoveItemBetweenInventoriesSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.MoveItemBetweenInventoriesSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.PostUpdateBarrier existingSystem = world.GetExistingSystem<ProjectM.PostUpdateBarrier>()
		this._Barrier = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.Network.NetworkIdSystem existingSystem2 = world2.GetExistingSystem<ProjectM.Network.NetworkIdSystem>()
		this._NetworkIdSystem = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.GameDataSystem existingSystem3 = world3.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveItemBetweenInventoriesSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 88 = 88
		ProjectM.Network.NetworkIdSystem _NetworkIdSystem = this._NetworkIdSystem

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()

		Unity.Jobs.JobHandle dependency = .Dependency

		[instruction error - managed method being called is null]

		base.set_Dependency()
		ProjectM.PostUpdateBarrier _Barrier = this._Barrier

		[instruction error - managed method being called is null]
		ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> ItemHashLookupMap = _GameDataSystem.<ItemHashLookupMap>k__BackingField

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 88 = 88

		[instruction error - managed method being called is null]

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>MoveItemsJob_entityQuery = this.<>MoveItemsJob_entityQuery
		Unity.Profiling.ProfilerMarker <>MoveItemsJob_profilerMarker = this.<>MoveItemsJob_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>MoveItemsJob_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant24 == 0)

		    [instruction error - managed method being called is null]

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    .DestroyEntity()
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveItemBetweenInventoriesSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveItemBetweenInventoriesSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.MoveItemBetweenInventoriesEvent>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local5[1] = componentType2
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		ulong local9 = 0
		ulong local10 = 0
		System.Int32 constant29 = 1
		this.<>MoveItemsJob_entityQuery = constant28
		this._MoveItemBetweenInventoriesEventQuery = constant30

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("MoveItemsJob", {'constant29' (constant value of type System.UInt16)}, local9, local10) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>MoveItemsJob_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveItemBetweenInventoriesSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForMoveItemsJob_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.MoveItemBetweenInventoriesEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()


