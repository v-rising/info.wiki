Type: DiscoverResearchSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.DiscoverResearchSystem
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

		ProjectM.ProgressionDependencySystem existingSystem4 = world4.GetExistingSystem<ProjectM.ProgressionDependencySystem>()
		this._ProgressionDependencySystem = existingSystem4

		Unity.Entities.World world5 = base.World

		ProjectM.SpawnBarrier existingSystem5 = world5.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._InitializeSystem = existingSystem5
		Unity.Entities.ComponentType[] local16 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.DiscoverResearchEvent>()
		local16[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local16[1] = componentType2

		[instruction error - managed method being called is null]
		this._EventQuery = constant35

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DiscoverResearchSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ProjectM.Network.NetworkIdSystem _NetworkIdSystem = this._NetworkIdSystem

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()

		Unity.Jobs.JobHandle dependency = .Dependency

		[instruction error - managed method being called is null]

		base.set_Dependency()
		ProjectM.SpawnBarrier _InitializeSystem = this._InitializeSystem

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Network.DiscoverResearchEvent> nativeArray = .ToComponentDataArray<ProjectM.Network.DiscoverResearchEvent>()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Network.FromCharacter> nativeArray2 = .ToComponentDataArray<ProjectM.Network.FromCharacter>()

		while (local2 < )
		    local2 += local2

		    this.HandleEvent()
		    local2 += 1
		endwhile
        

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.EntityQuery _EventQuery = this._EventQuery

		.DestroyEntity(_EventQuery) //(EntityQuery entityQuery)
		local2 += 1
		throw new System.MissingMethodException()

		if (constant36 != 0)
            goto INSN_1824337A3
        endif

		if (local2 == 0)
            goto INSN_182433768
        endif
		System.Int32 -1 = 4294967295

		if ( != 178)
            goto INSN_182433768
        endif

		INSN_182433768:
		throw new System.MissingMethodException()

		if (constant43 != 0)
            goto INSN_1824337AE
        endif
		return

		INSN_1824337A3:

		INSN_1824337AE:



	Generated Pseudocode:

	Declaring Type: ProjectM.DiscoverResearchSystem
	System.Void HandleEvent(ProjectM.Network.DiscoverResearchEvent unlockResearchEvent, ProjectM.Network.FromCharacter fromCharacter, Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap, EntityCommandBufferSafe commandBuffer)
		ulong local5 = 0
		ulong local6 = 0

		System.UInt32 globalSystemVersion = base.GlobalSystemVersion
		globalSystemVersion += 62
		System.Int64 local10 = globalSystemVersion * 0x27D4EB2D

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		System.Boolean everyoneIsAdmin = syncedServerDebugSettings.EveryoneIsAdmin

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings2 = ProjectM.SyncedServerDebugSettings.Get()
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		System.Boolean boolean = networkIdToEntityMap.TryGetValue()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.EditableTileModel>(local6) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        System.Boolean boolean3 = .HasComponent<ProjectM.ResearchStation>(local6) //(Entity entity)

		        if (boolean3 != False)

		            Unity.Entities.EntityManager entityManager3 = base.EntityManager

		            System.Boolean boolean4 = .HasComponent<ProjectM.ResearchBuffer>(local6) //(Entity entity)

		            if (boolean4 != False)

		                Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                System.Boolean boolean5 = .HasComponent<ProjectM.DiscoverCostBuffer>(local6) //(Entity entity)

		                if (boolean5 != False)

		                    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                    System.Boolean boolean6 = EntityManagerExtensions.TryGetComponentData<ProjectM.ProgressionMapper>()

		                    if (boolean6 != False)

		                        System.Boolean boolean7 = entityManager5.TryGetSyncedEntity()

		                        if (boolean7 != False)

		                            Unity.Entities.EntityManager entityManager6 = base.EntityManager

		                            ProjectM.EditableTileModel componentData = this.GetComponentData<ProjectM.EditableTileModel>()
		                            System.Boolean canRepair = componentData.CanRepair

		                            if (canRepair == False)

		                                Unity.Entities.EntityManager entityManager7 = base.EntityManager

		                                System.Boolean isInteractingWithInventory = ProjectM.ClientEventValidation.IsInteractingWithInventory()

		                                if (isInteractingWithInventory != False)

		                                    ..ctor()

		                                    Unity.Entities.EntityManager entityManager8 = base.EntityManager

		                                    Unity.Entities.DynamicBuffer`1<ProjectM.ResearchBuffer> buffer = this.GetBuffer<ProjectM.ResearchBuffer>()
		                                    ulong local54 = 0

		                                    System.Int32 length = .Length

		                                    if (length > 0)

		                                        ProjectM.ResearchBuffer item = .Item

		                                        if (item == 0)

		                                            .Add(local54) //(T& value)
		                                        endif
                                                
		                                        local54 += 1

		                                        System.Int32 length2 = .Length
		                                    endif
                                            

		                                    System.Int32 length3 = .Length

		                                    if (length3 == 0)
                                                goto INSN_1824332DC
                                            endif

		                                    System.Int32 length4 = .Length
		                                    System.Int32 local61 = length4 - 1
		                                    System.Int32 local62 = local61 * local10

		                                    ProjectM.ResearchBuffer item2 = .Item

		                                    Unity.Entities.EntityManager entityManager9 = base.EntityManager

		                                    Unity.Entities.DynamicBuffer`1<ProjectM.DiscoverCostBuffer> buffer2 = this.GetBuffer<ProjectM.DiscoverCostBuffer>()

		                                    Unity.Collections.NativeArray`1<T> nativeArray = this.ToNativeArray()

		                                    if ( != 0)
                                                goto INSN_18243313F
                                            endif
		                                    ulong local70 = 0

		                                    if (local5 <= 0)
                                                goto INSN_182433091
                                            endif
		                                    ulong local71 = 0
		                                    ulong local73 = 0

		                                    Unity.Entities.EntityManager entityManager10 = base.EntityManager
		                                    Unity.Collections.LowLevel.Unsafe.UnsafeHashMap`2<TKey,TValue> local76 = networkIdToEntityMap.m_HashMapData

		                                    System.Boolean boolean8 = ProjectM.InventoryUtilities.HasItemInInventory2()

		                                    if (boolean8 == False)
                                                goto INSN_1824332B3
                                            endif
		                                    local70 += 1
		                                    local71 += 8

		                                    INSN_182433091:
		                                    ulong local78 = 0

		                                    if (local5 <= 0)
                                                goto INSN_18243313F
                                            endif
		                                    ulong local79 = 0
		                                    ulong local80 = 0

		                                    Unity.Entities.EntityManager entityManager11 = base.EntityManager
		                                    Unity.Collections.LowLevel.Unsafe.UnsafeHashMap`2<TKey,TValue> local84 = networkIdToEntityMap.m_HashMapData

		                                    ProjectM.InventoryUtilitiesServer.RemoveItemGetRemainder()

		                                    Unity.Entities.EntityManager entityManager12 = base.EntityManager
		                                    Unity.Collections.LowLevel.Unsafe.UnsafeHashMap`2<TKey,TValue> local88 = networkIdToEntityMap.m_HashMapData

		                                    ProjectM.InventoryUtilitiesServer.RemoveItemGetRemainder()
		                                    local78 += 1
		                                    local79 += 8

		                                    INSN_18243313F:

		                                    if (local71 != 0)
                                                goto INSN_182433196
                                            endif

		                                    Unity.Entities.EntityManager entityManager13 = base.EntityManager
		                                    ProjectM.PrefabGUID local94 = item2.ResearchGuid

		                                    System.Boolean boolean9 = ProjectM.ProgressionUtility.HasUnlockedProgression()

		                                    INSN_182433196:
		                                    System.Int64 local97 = 1

		                                    Unity.Entities.EntityManager entityManager14 = base.EntityManager

		                                    Unity.Entities.DynamicBuffer`1<ProjectM.ResearchBuffer> buffer3 = this.GetBuffer<ProjectM.ResearchBuffer>()
		                                    ulong local101 = 0

		                                    System.Int32 length5 = .Length

		                                    if (length5 <= 0)
                                                goto INSN_182433237
                                            endif

		                                    ProjectM.ResearchBuffer item3 = .Item
		                                    ulong local105 = 0
		                                    ProjectM.PrefabGUID local106 = item2.ResearchGuid
		                                    ProjectM.PrefabGUID local107 = item3.ResearchGuid

		                                    [instruction error - managed method being called is null]

		                                    if (item3 != 0)
                                                goto INSN_182433221
                                            endif
		                                    local101 += 1

		                                    System.Int32 length6 = .Length

		                                    INSN_182433221:

		                                    .set_Item(local101, local105) //(Int32 index, T value)

		                                    INSN_182433237:

		                                    if (local97 != 0)
                                                goto INSN_182433292
                                            endif

		                                    this.UnlockProgression()

		                                    INSN_182433292:

		                                    this.Dispose()
		                                    throw new System.MissingMethodException()
		                                endif
                                        
		                                return

		                                INSN_1824332DC:

		                                networkIdToEntityMap.Dispose()
		                                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DiscoverResearchSystem
	System.Void UnlockProgression(ProjectM.ResearchBuffer randomResearch, ProjectM.Network.FromCharacter fromCharacter, EntityCommandBufferSafe commandBuffer, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMapping, Unity.Entities.Entity targetResearchStation, Unity.Entities.Entity progressionEntity)
		ulong local7 = 0
		ulong local10 = 0
		ulong local13 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedProgressionElement> buffer = .GetBuffer<ProjectM.UnlockedProgressionElement>(local13) //(Entity entity)
		ProjectM.PrefabGUID local16 = randomResearch.ResearchGuid

		System.Int32 int32 = .Add(local16) //(T elem)

		ProjectM.Network.User component = .GetComponent<ProjectM.Network.User>()
		ProjectM.PrefabGUID local21 = randomResearch.ResearchGuid
		  = component.
		  = component.

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.UnlockProgressionServerEvent>()
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem

		Unity.Entities.Entity networkedSequencePrefab = _PrefabCollectionSystem.NetworkedSequencePrefab

		Unity.Entities.Entity entity2 = commandBuffer.Instantiate(networkedSequencePrefab) //(Entity e)
		ulong local34 = 0

		[instruction error - managed method being called is null]
		  = local34.

		ProjectM.ResearchStation component2 = .GetComponent<ProjectM.ResearchStation>()
		ProjectM.SequenceGUID researchCompletedGuid = component2.ResearchCompletedGuid

		commandBuffer.AssertEntitySpawnedWithinECB(entity2) //(Entity entity)

		[instruction error - managed method being called is null]
		ulong local42 = 0

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>(local42) //(Entity entity)
		  = componentData.

		commandBuffer.AssertEntitySpawnedWithinECB(entity2) //(Entity entity)

		[instruction error - managed method being called is null]
		ulong local48 = 0

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		Unity.Transforms.Rotation componentData2 = .GetComponentData<Unity.Transforms.Rotation>(local48) //(Entity entity)

		commandBuffer.AssertEntitySpawnedWithinECB(entity2) //(Entity entity)

		[instruction error - managed method being called is null]

		commandBuffer.SetComponent<Unity.Transforms.Translation>()
		System.Int64 local55 = 5
		commandBuffer. = constant55
		  = componentData2.
		commandBuffer. = local34
		  = componentData2.
		commandBuffer. = constant55
		  = componentData2.
		commandBuffer. = local34
		  = componentData2.
		commandBuffer. = constant55
		  = componentData2.
		commandBuffer. = local34
		  = componentData2.
		commandBuffer. = constant55
		  = componentData2.
		commandBuffer. = local34
		commandBuffer.Unsafe = constant56
		  = componentData2.
		commandBuffer. = local34
		  = componentData2.
		commandBuffer. = constant56

		ProjectM.ProgressionUtility.UpdateUnlockedBuffers()
		ProjectM.PrefabGUID local57 = randomResearch.ResearchGuid

		System.Boolean boolean = local10.TryGetValue()

		if (boolean != False)

		    Unity.Entities.Entity entity3 = commandBuffer.CreateEntity()

		    commandBuffer.AssertEntitySpawnedWithinECB(entity3) //(Entity entity)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DiscoverResearchSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DiscoverResearchSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


