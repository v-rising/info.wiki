Type: SpawnRegionSpawnSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionSpawnSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = orCreateSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionSpawnSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local5 = 0

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>SpawnSpawnRegionEntities_entityQuery = this.<>SpawnSpawnRegionEntities_entityQuery
		Unity.Profiling.ProfilerMarker <>SpawnSpawnRegionEntities_profilerMarker = this.<>SpawnSpawnRegionEntities_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>SpawnSpawnRegionEntities_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant5 == 0)

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    .DestroyEntity(local5) //(EntityQuery entityQuery)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionSpawnSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionSpawnSystem
	System.Void <OnUpdate>b__4_0(ProjectM.SpawnRegionSpawnSystem/SpawnEvent& spawnEvent)
		ulong local2 = 0
		ulong local3 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = this.HasComponent<ProjectM.SpawnRegion_ActiveEntities>()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean2 = this.HasComponent<ProjectM.SpawnRegion>()

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        System.Boolean boolean3 = this.HasComponent<Unity.Entities.DestroyTag>()

		        if (boolean3 == False)
		            ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		            Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap
		            ProjectM.PrefabGUID targetPrefab = spawnEvent.TargetPrefab

		            System.Boolean boolean4 = .TryGetValue(targetPrefab, local2) //(TKey key, TValue& item)

		            if (boolean4 != False)

		                Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                Unity.Entities.Entity entity = this.Instantiate(local2) //(Entity srcEntity)

		                Unity.Entities.EntityManager entityManager5 = base.EntityManager
		                System.Single single = spawnEvent.Translation.z

		                this.SetComponentData<Unity.Transforms.Translation>()

		                Unity.Entities.EntityManager entityManager6 = base.EntityManager

		                System.Boolean boolean5 = this.HasComponent<ProjectM.LastTranslation>(local2) //(Entity entity)

		                if (boolean5 != False)

		                    Unity.Entities.EntityManager entityManager7 = base.EntityManager
		                    System.Single single2 = spawnEvent.Translation.z

		                    this.SetComponentData<ProjectM.LastTranslation>()
		                endif
                        

		                Unity.Entities.EntityManager entityManager8 = base.EntityManager
		                Unity.Mathematics.quaternion rotation = spawnEvent.Rotation

		                this.SetComponentData<Unity.Transforms.Rotation>()

		                Unity.Entities.EntityManager entityManager9 = base.EntityManager

		                System.Boolean boolean6 = this.HasComponent<ProjectM.EntityInput>(entity) //(Entity entity)

		                if (boolean6 == False)
                            goto INSN_1847E9D89
                        endif
		                System.Single single3 = spawnEvent.Translation.z
		                ulong local40 = 0
		                Unity.Mathematics.quaternion rotation2 = spawnEvent.Rotation

		                Unity.Entities.EntityManager entityManager10 = base.EntityManager

		                ProjectM.EntityInput componentData = this.GetComponentData<ProjectM.EntityInput>(local40) //(Entity entity)
		                ulong local49 = 0
		                ProjectM.InputState state = componentData.State

		                .SetAllAimPositions()

		                Unity.Entities.EntityManager entityManager11 = base.EntityManager
		                this. = state
		                this.m_StatePtr = rotation2
		                this._DestroyQuery = state
		                this.<>SpawnSpawnRegionEntities_entityQuery = rotation2
		                this.<>SpawnSpawnRegionEntities_profilerMarker = state
		                this. = rotation2
		                this. = state
		                this. = rotation2
		                this. = state
		                this.m_StatePtr = rotation2
		                this._DestroyQuery = state
		                this.<>SpawnSpawnRegionEntities_entityQuery = rotation2
		                this.<>SpawnSpawnRegionEntities_profilerMarker = state
		                this. = rotation2

		                this.SetComponentData<ProjectM.EntityInput>(entity, local49) //(Entity entity, T componentData)

		                INSN_1847E9D89:

		                Unity.Entities.EntityManager entityManager12 = base.EntityManager

		                System.Boolean boolean7 = EntityManagerExtensions.TryGetComponentData<ProjectM.SpawnChainData/SpawnChainInstance>(entityManager12, entity, local49) //(EntityManager entityManager, Entity entity, T& component)

		                if (boolean7 == False)
                            goto INSN_1847E9E0D
                        endif

		                Unity.Entities.EntityManager entityManager13 = base.EntityManager

		                this.SetComponentData<ProjectM.SpawnChainData/SpawnChainInstance>(entity, local49) //(Entity entity, T componentData)

		                Unity.Entities.EntityManager entityManager14 = base.EntityManager

		                System.Boolean boolean8 = this.RemoveComponent<ProjectM.DisableWhenNoPlayersInRange>(entity) //(Entity entity)

		                INSN_1847E9E0D:
		                ulong local67 = 0

		                Unity.Entities.EntityManager entityManager15 = base.EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.SpawnRegion_ActiveEntities> buffer = .GetBuffer<ProjectM.SpawnRegion_ActiveEntities>(local67) //(Entity entity)
		                System.Int32 spawnSlotIndex = spawnEvent.SpawnSlotIndex

		                System.Int32 int32 = .Add()
		            endif
                    
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionSpawnSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpawnRegionSpawnSystem/SpawnEvent>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 constant26 = 1
		this.<>SpawnSpawnRegionEntities_entityQuery = constant25
		this._DestroyQuery = constant27

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SpawnSpawnRegionEntities", {'constant26' (constant value of type System.UInt16)}, local8, local9) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>SpawnSpawnRegionEntities_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionSpawnSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSpawnSpawnRegionEntities_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpawnRegionSpawnSystem/SpawnEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


