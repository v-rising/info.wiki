Type: RestoreRepairstationSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RestoreRepairstationSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.SpawnBarrier existingSystem = world.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PostUpdateBarrier orCreateSystem = world2.GetOrCreateSystem<ProjectM.PostUpdateBarrier>()
		this._DestroyBarrierSystem = orCreateSystem

		Unity.Entities.World world3 = base.World

		ProjectM.GameDataSystem existingSystem2 = world3.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem2

		Unity.Entities.World world4 = base.World

		ProjectM.Network.NetworkIdSystem existingSystem3 = world4.GetExistingSystem<ProjectM.Network.NetworkIdSystem>()
		this._NetworkIdSystem = existingSystem3

		Unity.Entities.World world5 = base.World

		ProjectM.PrefabCollectionSystem existingSystem4 = world5.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem4

		Unity.Entities.World world6 = base.World

		ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData systemData = ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData.Create()
		this._PlacementSystemData = constant29
		ProjectM.Terrain.TerrainManager _TerrainManager = systemData._TerrainManager
		this._PlacementSystemData = _TerrainManager
		ProjectM.CastleBuilding.ApplyPlacementHistorySystem _ApplyPlacementHistorySystem = systemData._ApplyPlacementHistorySystem
		this._PlacementSystemData = _ApplyPlacementHistorySystem
		  = systemData.
		this._PlacementSystemData = _TerrainManager
		  = systemData.
		this._PlacementSystemData = _ApplyPlacementHistorySystem
		  = systemData.
		this._PlacementSystemData = _TerrainManager
		  = systemData.
		this._PlacementSystemData = _ApplyPlacementHistorySystem

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerDebugSettings = constant33
		Unity.Entities.ComponentType[] local26 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.RestorStationEvent>()
		local26[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local26[1] = componentType2

		[instruction error - managed method being called is null]
		this._RestoreRepairStationQuery = constant42
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RestoreRepairstationSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RestoreRepairstationSystem
	System.Void OnUpdate()
		ulong local3 = 0
		ulong local4 = 0
		ProjectM.Network.NetworkIdSystem _NetworkIdSystem = this._NetworkIdSystem

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()

		Unity.Jobs.JobHandle dependency = .Dependency

		[instruction error - managed method being called is null]

		base.set_Dependency()
		ProjectM.SpawnBarrier _SpawnBarrier = this._SpawnBarrier

		[instruction error - managed method being called is null]
		ProjectM.PostUpdateBarrier _DestroyBarrierSystem = this._DestroyBarrierSystem

		[instruction error - managed method being called is null]
		ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> ItemHashLookupMap = _GameDataSystem.<ItemHashLookupMap>k__BackingField
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem

		Unity.Entities.Entity scrollingCombatTextEventPrefab = _PrefabCollectionSystem.ScrollingCombatTextEventPrefab
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem2 = this._PrefabCollectionSystem

		Unity.Entities.Entity networkedSequencePrefab = _PrefabCollectionSystem2.NetworkedSequencePrefab
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem2._PrefabGuidToEntityMap

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem3 = this._PrefabCollectionSystem

		Unity.Entities.Entity sCTCollection = _PrefabCollectionSystem3.SCTCollection

		ProjectM.SCTTypeCollection componentData = .GetComponentData<ProjectM.SCTTypeCollection>()
		ProjectM.PrefabGUID healing_Type = componentData.Healing_Type
		SingletonAccessor`1<ProjectM.SyncedServerDebugSettings> _ServerDebugSettings = this._ServerDebugSettings

		ProjectM.SyncedServerDebugSettings smart = ProjectM.SyncedServerDebugSettings.GetSmart()
		System.Boolean allWaypointsUnlocked = smart.AllWaypointsUnlocked
		System.Int32 4 = 4
		System.Int32 3 = 3

		..ctor(4, 3) //(Int32 initialCapacity, Allocator allocator)
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter == False)

		    base.CompleteDependency()
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<ProjectM.Network.RestorStationEvent> nativeArray2 = .ToComponentDataArray<ProjectM.Network.RestorStationEvent>()
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<ProjectM.Network.FromCharacter> nativeArray3 = .ToComponentDataArray<ProjectM.Network.FromCharacter>()

		    if (local4 < )
		        local4 += local4

		        System.Boolean boolean = .TryGetValue()

		        if (boolean != False)

		            Unity.Entities.EntityManager entityManager2 = base.EntityManager

		            System.Boolean boolean2 = .HasComponent<ProjectM.RepairRequirementBuffer>(local4) //(Entity entity)

		            if (boolean2 != False)

		                Unity.Entities.EntityManager entityManager3 = base.EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.RepairRequirementBuffer> buffer = .GetBuffer<ProjectM.RepairRequirementBuffer>()

		                Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                System.Boolean boolean3 = ProjectM.InventoryUtilities.TryGetInventory(entityManager4, local4, local3) //(EntityManager entityManager, Entity entity, NativeArray`1& inventory)

		                if (boolean3 != False)

		                    if ( == 0)

		                        System.Boolean boolean4 = ProjectM.Gameplay.Systems.RestoreRepairstationSystem.RequirementsFulfilled()

		                        if (boolean4 == False)
                                    goto INSN_1824975B5
                                endif
		                    endif
                            

		                    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                    System.Boolean boolean5 = .HasComponent<ProjectM.YieldResourcesOnRepair>(local4) //(Entity entity)

		                    if (boolean5 == False)
                                goto INSN_182496FD7
                            endif

		                    Unity.Entities.EntityManager entityManager6 = base.EntityManager

		                    System.Boolean boolean6 = .HasComponent<ProjectM.InventoryOwner>()

		                    if (boolean6 == False)
                                goto INSN_182496FDF
                            endif

		                    Unity.Entities.EntityManager entityManager7 = .EntityManager

		                    Unity.Entities.DynamicBuffer`1<ProjectM.YieldResourcesOnRepair> buffer2 = .GetBuffer<ProjectM.YieldResourcesOnRepair>()

		                    System.Int32 length = .Length

		                    if (local4 >= length)
                                goto INSN_182496F8D
                            endif

		                    ProjectM.YieldResourcesOnRepair item = .Item

		                    Unity.Entities.EntityManager entityManager8 = .EntityManager
		                    ProjectM.PrefabGUID local87 = item.Resource

		                    System.Boolean boolean7 = ProjectM.InventoryUtilitiesServer.TryAddItem()

		                    if (boolean7 != False)
                                goto INSN_182496EC3
                            endif

		                    Unity.Entities.EntityManager entityManager9 = .EntityManager

		                    System.Boolean boolean8 = EntityManagerExtensions.TryGetComponentData<Unity.Transforms.Translation>()

		                    if (boolean8 == False)
                                goto INSN_182496F7F
                            endif

		                    Unity.Entities.EntityManager entityManager10 = .EntityManager

		                    Unity.Entities.Entity entity = ProjectM.ScrollingCombatTextMessage.Create()
		                    local4 += 1

		                    INSN_182496EC3:

		                    Unity.Entities.EntityManager entityManager11 = entityManager10.EntityManager

		                    System.Boolean boolean9 = EntityManagerExtensions.TryGetComponentData<Unity.Transforms.Translation>()

		                    if (boolean9 == False)
                                goto INSN_182496F7F
                            endif

		                    Unity.Entities.EntityManager entityManager12 = .EntityManager

		                    Unity.Entities.Entity entity2 = ProjectM.ScrollingCombatTextMessage.Create()

		                    INSN_182496F7F:
		                    local4 += 1

		                    INSN_182496F8D:

		                    Unity.Entities.EntityManager entityManager13 = .EntityManager

		                    Unity.Entities.DynamicBuffer`1<ProjectM.YieldResourcesOnRepair> buffer3 = .GetBuffer<ProjectM.YieldResourcesOnRepair>()

		                    INSN_182496FD7:

		                    INSN_182496FDF:

		                    ProjectM.CastleBuilding.Placement.FullPlacementJobData fullPlacementJobData = .CreateFullJobData()

		                    .TrySpawnThing()

		                    Unity.Entities.EntityManager entityManager14 = .EntityManager

		                    ProjectM.Repairstation componentData2 = .GetComponentData<ProjectM.Repairstation>()
		                    ProjectM.SequenceGUID playSequenceOnRepair = componentData2.PlaySequenceOnRepair

		                    [instruction error - managed method being called is null]

		                    if (playSequenceOnRepair != 0)
                                goto INSN_182497320
                            endif

		                    Unity.Entities.Entity entity3 = .Instantiate(networkedSequencePrefab) //(Entity e)
		                    ulong local125 = 0

		                    [instruction error - managed method being called is null]
		                      = local125.

		                    .AssertEntitySpawnedWithinECB(entity3) //(Entity entity)

		                    [instruction error - managed method being called is null]

		                    Unity.Entities.EntityManager entityManager15 = .EntityManager

		                    Unity.Transforms.Translation componentData3 = .GetComponentData<Unity.Transforms.Translation>()
		                      = componentData3.

		                    .AssertEntitySpawnedWithinECB(entity3) //(Entity entity)
		                      = .

		                    [instruction error - managed method being called is null]

		                    Unity.Entities.EntityManager entityManager16 = .EntityManager

		                    Unity.Transforms.Rotation componentData4 = .GetComponentData<Unity.Transforms.Rotation>()

		                    .AssertEntitySpawnedWithinECB(entity3) //(Entity entity)
		                      = .

		                    [instruction error - managed method being called is null]

		                    INSN_182497320:

		                    ProjectM.TeamCheckerMain teamCheckerMain = ProjectM.TeamCheckerMain.Create()
		                    Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = teamCheckerMain._TeamsChecked

		                    if (local3 == 0)
                                goto INSN_1824975AD
                            endif

		                    Unity.Entities.EntityManager entityManager17 = .EntityManager

		                    ProjectM.Team componentData5 = .GetComponentData<ProjectM.Team>()
		                      = componentData5.

		                    Unity.Entities.EntityManager entityManager18 = .EntityManager

		                    Unity.Entities.DynamicBuffer`1<ProjectM.TeamAllies> buffer4 = .GetBuffer<ProjectM.TeamAllies>()

		                    System.Int32 length2 = .Length

		                    Unity.Entities.EntityManager entityManager19 = .EntityManager

		                    T item2 = .Item
		                      = .

		                    .RemoveAllies()

		                    Unity.Entities.EntityManager entityManager20 = .EntityManager

		                    Unity.Entities.DynamicBuffer`1<ProjectM.TeamAllies> buffer5 = .GetBuffer<ProjectM.TeamAllies>()

		                    Unity.Entities.EntityManager entityManager21 = .EntityManager

		                    ProjectM.Team componentData6 = .GetComponentData<ProjectM.Team>()
		                      = componentData6.

		                    .AddAllies()

		                    INSN_1824975AD:
		                endif
                        
		                local4 += 1
		            endwhile
                    
		            goto INSN_1824975DB
                    
		        else
		            local4 += 1
		        endif
                
		        throw new System.MissingMethodException()

		        if (local4 != 0)
                    goto INSN_18249773D
                endif

		        if (local4 == 0)
                    goto INSN_18249762F
                endif
		        System.Int32 -1 = 4294967295

		        if ( != 0x4D1)
                    goto INSN_18249762F
                endif

		        INSN_18249762F:
		        throw new System.MissingMethodException()

		        if (constant223 != 0)
                    goto INSN_182497748
                endif

		        if (local4 == 0)
                    goto INSN_182497676
                endif
		        System.Int32 -1 = 4294967295

		        if ( != 0x4D1)
                    goto INSN_182497676
                endif

		        INSN_182497676:
		        throw new System.MissingMethodException()

		        if (constant230 != 0)
                    goto INSN_182497753
                endif
		    endif
            

		    Unity.Entities.EntityManager entityManager22 = base.EntityManager

		    [instruction error - managed method being called is null]

		    .Dispose()

		    Unity.Entities.EntityManager entityManager23 = base.EntityManager
		    Unity.Entities.EntityQuery _RestoreRepairStationQuery = this._RestoreRepairStationQuery

		    .DestroyEntity(_RestoreRepairStationQuery) //(EntityQuery entityQuery)
		    return
		    throw new System.NullReferenceException()

		    INSN_18249773D:

		    INSN_182497748:

		    INSN_182497753:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RestoreRepairstationSystem
	System.Void TrySpawnThing(ProjectM.CastleBuilding.Placement.FullPlacementJobData placementJobParams, Unity.Entities.Entity stationEntity, Unity.Entities.Entity characterEntity, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap)
		System.Int64 local5 = 0x20D0
		ulong local6 = 0
		ulong local7 = 0
		System.Int64 local8 = 0xD70
		ulong local9 = 0
		System.Int64 local10 = 160
		ulong local11 = 0
		ulong local12 = 0

		Unity.Entities.EntityManager local13 = base.EntityManager
		ulong local14 = 0

		System.Boolean local15 = this.Exists(stationEntity) //(Entity entity)

		if (local15 != False)
		    ulong local16 = 0

		    Unity.Entities.EntityManager local17 = base.EntityManager
		    ulong local18 = 0

		    System.Boolean local19 = this.Exists(characterEntity) //(Entity entity)

		    if (local19 != False)
		        ulong local20 = 0

		        Unity.Entities.EntityManager local21 = base.EntityManager

		        System.Boolean local22 = this.HasComponent<Unity.Transforms.Translation>(stationEntity) //(Entity entity)

		        if (local22 != False)
		            ulong local23 = 0

		            Unity.Entities.EntityManager local24 = base.EntityManager

		            System.Boolean local25 = this.HasComponent<Unity.Transforms.Rotation>(stationEntity) //(Entity entity)

		            if (local25 != False)
		                ulong local26 = 0

		                Unity.Entities.EntityManager local27 = base.EntityManager

		                System.Boolean local28 = this.HasComponent<ProjectM.Repairstation>(stationEntity) //(Entity entity)

		                if (local28 != False)
		                    ulong local29 = 0

		                    Unity.Entities.EntityManager local30 = base.EntityManager

		                    Unity.Transforms.Translation local31 = .GetComponentData<Unity.Transforms.Translation>(local29) //(Entity entity)
		                    ulong local32 = 0
		                      = local31.

		                    Unity.Entities.EntityManager local33 = base.EntityManager

		                    Unity.Transforms.Rotation local34 = this.GetComponentData<Unity.Transforms.Rotation>(local32) //(Entity entity)
		                    ulong local35 = 0

		                    Unity.Entities.EntityManager local36 = base.EntityManager

		                    ProjectM.Repairstation local37 = this.GetComponentData<ProjectM.Repairstation>(local35) //(Entity entity)
		                    ProjectM.SequenceGUID local38 = local37.PlaySequenceOnRepair

		                    System.Boolean local39 = local38.ContainsKey(local35) //(TKey key)

		                    if (local39 != False)

		                        Unity.Entities.Entity local40 = local38.Item
		                        System.Int64 local41 = 1
		                        System.Int64 local42 = 0

		                        ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation local45 = ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation.Create()
		                        ulong local46 = 0
		                        System.Int32 local47 = local45.TileModelPrefab.Version
		                        Unity.Transforms.Rotation local48 = local45.NewRotation
		                        System.Boolean local49 = local45.SkipNetworkedChildren

		                        ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData local50 = .CreateGetPlacementJobData()
		                        System.Int64 local51 = 0xD70
		                        ulong local52 = 0

		                        ProjectM.CastleBuilding.Placement.PlacementResult local53 = ProjectM.CastleBuilding.Placement.GetPlacementResult.GetResult()
		                        ulong local54 = 0
		                        System.Boolean local55 = local53.UserTeam.has_value
		                          = local53.
		                        Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData> local56 = local53.TileModelsToCreate
		                        Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData> local57 = local53.TileModelsToMove
		                        Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.BlockedTileModelData> local58 = local53.TileModelsToBlock
		                        Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.TileModelBlockReasonData> local59 = local53.BlockReasonsPerBlockedTileModel
		                        Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> local60 = local53.TileModelsToDestroy
		                        Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.AttachTileModelData> local61 = local53.TileModelsToAttach
		                        Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> local62 = local53.TileModelsToDetach

		                        Unity.Entities.EntityManager local63 = base.EntityManager

		                        ProjectM.ControlledBy local64 = this.GetComponentData<ProjectM.ControlledBy>(characterEntity) //(Entity entity)
		                        ulong local65 = 0

		                        local65..ctor(local64) //(T value)
		                        ulong local66 = 0

		                        ProjectM.CastleBuilding.Placement.ApplyPlacementResult/JobData local67 = local65.CreateApplyPlacementJobData()
		                        System.Int32 128 = 128
		                          = local67.



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RestoreRepairstationSystem
	static System.Boolean RequirementsFulfilled(Unity.Entities.DynamicBuffer`1<ProjectM.RepairRequirementBuffer> requirements, Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer> inventory)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    ProjectM.RepairRequirementBuffer current = .Current
		    ProjectM.PrefabGUID local10 = current.ItemGuid

		    System.Boolean boolean2 = ProjectM.InventoryUtilities.HasItemInInventory()

		    if (boolean2 == False)
		        ulong local12 = 0
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant18 != 0)
                goto INSN_182497909
            endif

		    if (local3 == 0)
                goto INSN_1824978ED
            endif
		    System.Int32 -1 = 4294967295

		    if ( == 69)
                goto INSN_1824978EF
            endif

		    INSN_1824978ED:

		    INSN_1824978EF:
		    return True

		    INSN_182497909:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RestoreRepairstationSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RestoreRepairstationSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


