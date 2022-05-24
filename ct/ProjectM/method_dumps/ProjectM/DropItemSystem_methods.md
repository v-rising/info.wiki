Type: DropItemSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.DropItemImpairedBuff>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[1] = componentType2

		[instruction error - managed method being called is null]
		this._DropItemImpairedBuffsQuery = constant19
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemSystem
	System.Void OnUpdate()
		ulong local2 = 0
		System.Int32 88 = 88
		ulong local4 = 0
		ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> ItemHashLookupMap = _GameDataSystem.<ItemHashLookupMap>k__BackingField
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Buff> nativeArray = .ToComponentDataArray<ProjectM.Buff>()

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 88 = 88

		[instruction error - managed method being called is null]

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>DropItemsJob_entityQuery = this.<>DropItemsJob_entityQuery
		Unity.Profiling.ProfilerMarker <>DropItemsJob_profilerMarker = this.<>DropItemsJob_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>DropItemsJob_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant22 == 0)

		    if (local21 != 0)
		        System.UInt32 local23 = local21 - 1
		    endif
            

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    ulong local26 = 0

		    [instruction error - managed method being called is null]

		    .CompleteDependency()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    .Execute()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local26) //(IntPtr markerPtr)

		    if (constant33 != 0)
                goto INSN_18243989D
            endif

		    [instruction error - managed method being called is null]
		    throw new System.MissingMethodException()

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    .DestroyEntity()

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    .DestroyEntity()
		    return
		    throw new System.NullReferenceException()
		endif
        

		INSN_18243989D:



	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.DropItemAtSlotEvent>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local5[1] = componentType2
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		ulong local9 = 0
		ulong local10 = 0
		System.Int32 constant30 = 1
		this.<>DropItemsJob_entityQuery = constant29
		this._EventQuery = constant31

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("DropItemsJob", {'constant30' (constant value of type System.UInt16)}, local9, local10) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>DropItemsJob_profilerMarker = intPtr
		Unity.Entities.EntityQueryDesc[] local12 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local12[0] = entityQueryDesc2
		Unity.Entities.ComponentType[] local15 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.DropEquippedItemEvent>()
		local15[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local15[1] = componentType4
		entityQueryDesc2.All = local15

		[instruction error - managed method being called is null]
		ulong local19 = 0
		ulong local20 = 0
		System.Int32 constant57 = 1
		this.<>DropEquippedItemJob_entityQuery = constant56
		this._EventQuery2 = constant58

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("DropEquippedItemJob", {'constant57' (constant value of type System.UInt16)}, local19, local20) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>DropEquippedItemJob_profilerMarker = intPtr2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForDropItemsJob_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.DropItemAtSlotEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForDropEquippedItemJob_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.DropEquippedItemEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()


