Type: RepairItemSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.RepairItemSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Network.NetworkIdSystem existingSystem = world.GetExistingSystem<ProjectM.Network.NetworkIdSystem>()
		this._NetworkIdSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.GameDataSystem existingSystem2 = world2.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.PrefabCollectionSystem existingSystem3 = world3.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem3

		Unity.Entities.World world4 = base.World

		ProjectM.SpawnBarrier existingSystem4 = world4.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RepairItemSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		ProjectM.Network.NetworkIdSystem _NetworkIdSystem = this._NetworkIdSystem

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()

		Unity.Jobs.JobHandle dependency = .Dependency

		[instruction error - managed method being called is null]

		base.set_Dependency()

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings2 = ProjectM.SyncedServerDebugSettings.Get()
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem

		Unity.Entities.Entity networkedSequencePrefab = _PrefabCollectionSystem.NetworkedSequencePrefab
		ProjectM.SpawnBarrier _SpawnBarrier = this._SpawnBarrier

		[instruction error - managed method being called is null]

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity sCTCollection = existingSystem.SCTCollection

		ProjectM.SCTTypeCollection componentData = .GetComponentData<ProjectM.SCTTypeCollection>()
		ProjectM.PrefabGUID needExplosives_Type = componentData.NeedExplosives_Type
		ProjectM.PrefabGUID healing_Type = componentData.Healing_Type
		ProjectM.PrefabGUID generic_Type = componentData.Generic_Type
		ProjectM.PrefabGUID castFailResult_Type = componentData.CastFailResult_Type
		ProjectM.PrefabGUID pvPProtectedIN_Type = componentData.PvPProtectedIN_Type
		  = componentData.
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = existingSystem._PrefabGuidToEntityMap

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>RepairItemJob_entityQuery = this.<>RepairItemJob_entityQuery
		Unity.Profiling.ProfilerMarker <>RepairItemJob_profilerMarker = this.<>RepairItemJob_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>RepairItemJob_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant48 == 0)

		    if (local54 != 0)
		        System.UInt32 local56 = local54 - 1
		    endif
            

		    .WriteToDisplayClass()

		    [instruction error - managed method being called is null]

		    .ScheduleTimeInitialize()

		    .CompleteDependency()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    .Execute()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant61 != 0)
                goto INSN_1825C13AB
            endif

		    .WriteToDisplayClass()

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    .DestroyEntity()

		    Unity.Entities.EntityManager entityManager3 = .EntityManager

		    .DestroyEntity()
		    return
		    throw new System.NullReferenceException()
		endif
        

		INSN_1825C13AB:



	Generated Pseudocode:

	Declaring Type: ProjectM.RepairItemSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RepairItemSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.RepairItemEvent>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local5[1] = componentType2
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		ulong local9 = 0
		ulong local10 = 0
		System.Int32 constant30 = 1
		this.<>RepairItemJob_entityQuery = constant29
		this._RepairItemEventQuery = constant31

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("RepairItemJob", {'constant30' (constant value of type System.UInt16)}, local9, local10) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>RepairItemJob_profilerMarker = intPtr
		Unity.Entities.EntityQueryDesc[] local12 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local12[0] = entityQueryDesc2
		Unity.Entities.ComponentType[] local15 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.RepairEquippedItemEvent>()
		local15[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local15[1] = componentType4
		entityQueryDesc2.All = local15

		[instruction error - managed method being called is null]
		ulong local19 = 0
		ulong local20 = 0
		System.Int32 constant57 = 1
		this.<>RepairEquippedItemJob_entityQuery = constant56
		this._RepairEquippedItemEventQuery = constant58

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("RepairEquippedItemJob", {'constant57' (constant value of type System.UInt16)}, local19, local20) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>RepairEquippedItemJob_profilerMarker = intPtr2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RepairItemSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForRepairItemJob_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.RepairItemEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RepairItemSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForRepairEquippedItemJob_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.RepairEquippedItemEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()


