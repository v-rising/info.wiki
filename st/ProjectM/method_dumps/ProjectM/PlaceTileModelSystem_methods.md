Type: PlaceTileModelSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	System.Void OnCreate()

		if (constant1 == 0)
		endif
        

		Unity.Entities.World world = base.World

		ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData systemData = ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData.Create()
		this._PlacementSystemData = constant23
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

		Unity.Entities.World world2 = base.World

		ProjectM.Network.NetworkIdSystem existingSystem = world2.GetExistingSystem<ProjectM.Network.NetworkIdSystem>()
		this._NetworkIdSystem = existingSystem

		Unity.Entities.World world3 = base.World

		ProjectM.CollisionSystem existingSystem2 = world3.GetExistingSystem<ProjectM.CollisionSystem>()
		this._CollisionSystem = existingSystem2

		Unity.Entities.World world4 = base.World

		ProjectM.GameDataSystem existingSystem3 = world4.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem3

		Unity.Entities.World world5 = base.World

		ProjectM.PrefabCollectionSystem existingSystem4 = world5.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem4

		Unity.Entities.World world6 = base.World

		ProjectM.ProgressionDependencySystem existingSystem5 = world6.GetExistingSystem<ProjectM.ProgressionDependencySystem>()
		this._ProgressionDependencySystem = existingSystem5

		Unity.Entities.World world7 = base.World

		ProjectM.Terrain.TerrainManager existingSystem6 = world7.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem6

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerDebugSettings = constant45
		Unity.Entities.ComponentType[] local29 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.BuildTileModelEvent>()
		local29[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local29[1] = componentType2

		[instruction error - managed method being called is null]
		this._BuildTileQuery = constant54
		Unity.Entities.ComponentType[] local33 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.StartEditTileModelEvent>()
		local33[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local33[1] = componentType4

		[instruction error - managed method being called is null]
		this._StartEditQuery = constant63
		Unity.Entities.ComponentType[] local37 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CancelEditTileModelEvent>()
		local37[0] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local37[1] = componentType6

		[instruction error - managed method being called is null]
		this._CancelEditQuery = constant72
		Unity.Entities.ComponentType[] local41 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.MoveTileModelEvent>()
		local41[0] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local41[1] = componentType8

		[instruction error - managed method being called is null]
		this._MoveTileQuery = constant81
		Unity.Entities.ComponentType[] local45 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DismantleTileModelEvent>()
		local45[0] = componentType9

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local45[1] = componentType10

		[instruction error - managed method being called is null]
		this._DismantleTileQuery = constant90
		Unity.Entities.ComponentType[] local49 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.ReadOnly<ProjectM.RepairTileModelEvent>()
		local49[0] = componentType11

		Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local49[1] = componentType12

		[instruction error - managed method being called is null]
		this._RepairTileQuery = constant99
		Unity.Entities.ComponentType[] local53 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType13 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastFinishedEvent>()
		local53[0] = componentType13

		[instruction error - managed method being called is null]
		this._AbilityCastFinishedQuery = constant106
		Unity.Entities.ComponentType[] local56 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType14 = Unity.Entities.ComponentType.ReadOnly<ProjectM.BuildWallpaperEvent>()
		local56[0] = componentType14

		Unity.Entities.ComponentType componentType15 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local56[1] = componentType15

		[instruction error - managed method being called is null]
		this._BuildWallpaperQuery = constant115
		Unity.Entities.ComponentType[] local60 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType16 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UserConnectionChangedEvent>()
		local60[0] = componentType16

		[instruction error - managed method being called is null]
		this._ConnectionChangedQuery = constant122
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	System.Void OnUpdate()

		base.CompleteDependency()
		ProjectM.CollisionSystem _CollisionSystem = this._CollisionSystem

		Unity.Physics.CollisionWorld collisionWorldAndComplete = _CollisionSystem.GetCollisionWorldAndComplete()
		ProjectM.Network.NetworkIdSystem _NetworkIdSystem = this._NetworkIdSystem
		Unity.Physics.Broadphase broadphase = collisionWorldAndComplete.Broadphase
		_CollisionSystem. = constant3
		  = collisionWorldAndComplete.
		_CollisionSystem. = broadphase
		  = collisionWorldAndComplete.
		_CollisionSystem. = constant3
		  = collisionWorldAndComplete.
		_CollisionSystem. = broadphase
		  = collisionWorldAndComplete.
		_CollisionSystem. = constant3
		  = collisionWorldAndComplete.
		_CollisionSystem. = broadphase
		_CollisionSystem. = constant3
		  = collisionWorldAndComplete.
		_CollisionSystem. = constant3
		Unity.Physics.Broadphase broadphase2 = collisionWorldAndComplete.Broadphase
		_CollisionSystem. = constant4
		  = collisionWorldAndComplete.
		_CollisionSystem.m_StatePtr = broadphase2
		  = collisionWorldAndComplete.
		_CollisionSystem._StaticBodyWorld = constant4
		  = collisionWorldAndComplete.
		_CollisionSystem._IsServer = broadphase2
		  = collisionWorldAndComplete.
		_CollisionSystem. = constant4
		  = collisionWorldAndComplete.
		_CollisionSystem. = broadphase2
		_CollisionSystem. = constant4

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAndComplete = .GetNetworkIdMapAndComplete()
		ProjectM.Terrain.TerrainManager _TerrainManager = this._TerrainManager

		ProjectM.Terrain.TerrainChunkLookup chunksAndComplete = .GetChunksAndComplete()

		ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData/PrepareJobData prepareJobData = .Prepare()
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.
		Unity.Collections.Allocator m_DeprecatedAllocator = prepareJobData._CachedTeamsChecked.m_DeprecatedAllocator
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.
		  = m_DeprecatedAllocator.
		  = m_DeprecatedAllocator.
		  = m_DeprecatedAllocator.
		  = m_DeprecatedAllocator.
		  = m_DeprecatedAllocator.
		  = m_DeprecatedAllocator.
		  = m_DeprecatedAllocator.
		  = m_DeprecatedAllocator.
		  = m_DeprecatedAllocator.
		  = m_DeprecatedAllocator.
		  = m_DeprecatedAllocator.
		  = m_DeprecatedAllocator.
		  = m_DeprecatedAllocator.

		this.HandleBuildTileModelEvents()

		this.HandlePlaceTileModelAbilityCastFinishedEvents()

		this.HandleStartEditTileModelEvents()

		this.HandleCancelEditTileModelEvents()

		this.HandleConnectionChangedEvents()

		this.HandleMoveTileModelEvents()

		this.HandleDismantleTileModelEvents()

		this.HandleRepairTileModelEvents()

		this.HandleBuildWallpaperEvents()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	System.Boolean TryDoStuff(ProjectM.PlaceTileModelSystem/BuildTileModelData data, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap, Unity.Physics.CollisionWorld collisionWorld, ProjectM.Terrain.TerrainChunkLookup terrainChunks, ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData/PrepareJobData prepareJobData, EntityCommandBufferSafe spawnCommandBuffer, EntityCommandBufferSafe destroyCommandBuffer, System.Double serverTime, ProjectM.CastleBuilding.Placement.PlacementResult& placementResult, ProjectM.CastleBuilding.Placement.PlacementResourcesResult& resourcesResult, ProjectM.CastleBuilding.Placement.FullPlacementJobData& placementJobParams, ProjectM.PrefabGUID& placementAbility)
		ulong local15 = 0
		ulong local24 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager
		  = data.

		System.Boolean boolean = .HasComponent<ProjectM.CastleBuilding.CanBuildTileModels>(local24) //(Entity entity)

		if (boolean != False)
		    ulong local29 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager
		      = data.

		    ProjectM.CastleBuilding.CurrentTileModelEditing componentData = .GetComponentData<ProjectM.CastleBuilding.CurrentTileModelEditing>(local29) //(Entity entity)
		    ulong local34 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (componentData == 0)
		          = data.

		        System.Boolean boolean2 = prefabMap.TryGetValue()

		        if (boolean2 != False)

		            Unity.Entities.EntityManager entityManager3 = base.EntityManager

		            System.Boolean boolean3 = this.HasComponent<ProjectM.Tiles.TileModel>(local15) //(Entity entity)

		            if (boolean3 != False)

		                Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                System.Boolean boolean4 = this.HasComponent<ProjectM.BlueprintData>(local15) //(Entity entity)

		                if (boolean4 != False)
		                    ulong local46 = 0
		                      = data.

		                    System.Boolean boolean5 = this.HasUnlockedBlueprint()

		                    if (boolean5 != False)
		                        System.Int32 version = data.User.Version
		                        ulong local50 = 0
		                          = data.

		                        [instruction error - managed method being called is null]

		                        [instruction error - managed method being called is null]

		                        if (version != 0)
		                              = data.

		                            System.Boolean boolean6 = this.ValidateTransformableInto()

		                            if (boolean6 == False)
		                                  = data.
		                                  = data.

		                                System.String string = System.String.Format()

		                                UnityEngine.Debug.LogWarning(string) //(Object message)
		                            else
		                                  = data.

		                                System.Single eulerRotationFromTileRotation = ProjectM.Tiles.TileUtility.GetEulerRotationFromTileRotation()
		                                System.Single local63 = eulerRotationFromTileRotation * 0.017453292
		                                  = data.

		                                ProjectM.SyncedServerDebugSettings smart = ProjectM.SyncedServerDebugSettings.GetSmart()
		                                System.Boolean everyoneIsAdmin = smart.EveryoneIsAdmin
		                                System.Boolean _Initialized = smart._Initialized

		                                if (_Initialized == False)

		                                    Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> componentDataFromEntity = everyoneIsAdmin.GetComponentDataFromEntity<ProjectM.TileData>()
		                                      = data.
		                                    System.Int32 version2 = data.User.Version
		                                    Unity.Physics.Broadphase broadphase = collisionWorld.Broadphase
		                                    version2.m_value = constant81
		                                      = collisionWorld.
		                                    version2. = broadphase
		                                      = collisionWorld.
		                                    version2. = constant81
		                                      = collisionWorld.
		                                    version2. = broadphase
		                                      = collisionWorld.
		                                    version2. = constant81
		                                      = collisionWorld.
		                                    version2. = broadphase
		                                      = collisionWorld.
		                                    version2. = constant81
		                                    version2. = broadphase
		                                    Unity.Physics.Broadphase broadphase2 = collisionWorld.Broadphase
		                                    version2.m_value = constant82
		                                      = collisionWorld.
		                                    version2. = broadphase2
		                                      = collisionWorld.
		                                    version2. = constant82
		                                      = collisionWorld.
		                                    version2. = broadphase2
		                                      = collisionWorld.
		                                    version2. = constant82
		                                      = collisionWorld.
		                                    ulong local81 = 0
		                                    version2. = broadphase2
		                                    version2. = constant82

		                                    Unity.Mathematics.float3 snappedPosition = ProjectM.Tiles.TileUtility.GetSnappedPosition()
		                                endif
                                        

		                                Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                                System.Boolean boolean7 = this.HasComponent<ProjectM.EditableTileModel>(local15) //(Entity entity)

		                                if (boolean7 == False)
                                            goto INSN_184A50EB7
                                        endif
		                                ulong local89 = 0

		                                Unity.Entities.EntityManager entityManager6 = base.EntityManager

		                                ProjectM.EditableTileModel componentData2 = .GetComponentData<ProjectM.EditableTileModel>(local89) //(Entity entity)

		                                if (componentData2 != 0)
                                            goto INSN_184A50EAB
                                        endif
		                                ulong local94 = 0

		                                Unity.Entities.EntityManager entityManager7 = base.EntityManager

		                                Unity.Transforms.Rotation componentData3 = this.GetComponentData<Unity.Transforms.Rotation>(local94) //(Entity entity)

		                                INSN_184A50EAB:

		                                INSN_184A50EB7:
		                                System.Int32 version3 = data.User.Version
		                                  = data.

		                                System.Boolean boolean8 = this.VerifyPathfinding()

		                                if (boolean8 == False)
                                            goto INSN_184A5134A
                                        endif

		                                ProjectM.CastleBuilding.Placement.FullPlacementJobData fullPlacementJobData = this.CreateFullJobData()
		                                System.Int32 version4 = data.User.Version
		                                ulong local104 = 0
		                                  = data.

		                                [instruction error - managed method being called is null]

		                                [instruction error - managed method being called is null]

		                                if (version4 != 0)
                                            goto INSN_184A50FD7
                                        endif
		                                ulong local107 = 0

		                                [instruction error - managed method being called is null]

		                                INSN_184A50FD7:
		                                  = data.

		                                ProjectM.SyncedServerDebugSettings smart2 = ProjectM.SyncedServerDebugSettings.GetSmart(local107) //(SingletonAccessor`1 serverDebugSettings)
		                                System.Boolean _Initialized2 = smart2._Initialized

		                                if (_Initialized2 != False)
                                            goto INSN_184A5108B
                                        endif

		                                System.Boolean boolean9 = collisionWorld.HasLocalBuildingDebuggingSingleton()

		                                INSN_184A5108B:
		                                System.Int64 local119 = 1
		                                System.Int32 version5 = data.User.Version
		                                ulong local121 = 0
		                                  = data.

		                                ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation operation = ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation.Create()

		                                ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData jobData = .CreateGetPlacementJobData()

		                                ProjectM.CastleBuilding.Placement.PlacementResult result = ProjectM.CastleBuilding.Placement.GetPlacementResult.GetResult()
		                                  = result.
		                                System.Boolean has_value = result.UserTeam.has_value
		                                version4.m_value = constant115
		                                  = result.
		                                version4. = has_value
		                                Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData> tileModelsToCreate = result.TileModelsToCreate
		                                version4. = constant115
		                                Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData> tileModelsToMove = result.TileModelsToMove
		                                ulong local144 = 0
		                                version4. = tileModelsToCreate
		                                Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.BlockedTileModelData> tileModelsToBlock = result.TileModelsToBlock
		                                version4. = tileModelsToMove
		                                Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.TileModelBlockReasonData> blockReasonsPerBlockedTileModel = result.BlockReasonsPerBlockedTileModel
		                                version4. = tileModelsToBlock
		                                Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> tileModelsToDestroy = result.TileModelsToDestroy
		                                version4. = blockReasonsPerBlockedTileModel
		                                Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.AttachTileModelData> tileModelsToAttach = result.TileModelsToAttach
		                                version4. = tileModelsToDestroy
		                                Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> tileModelsToDetach = result.TileModelsToDetach
		                                version4. = tileModelsToAttach
		                                version4. = tileModelsToDetach

		                                Unity.Entities.EntityManager entityManager8 = base.EntityManager
		                                  = version4.
		                                local144.m_value = constant116
		                                  = version4.
		                                local144. = tileModelsToDetach
		                                  = version4.
		                                local144. = constant116
		                                  = version4.
		                                local144. = tileModelsToDetach
		                                  = version4.
		                                local144. = constant116
		                                  = version4.
		                                local144. = tileModelsToDetach
		                                  = version4.
		                                local144. = constant116
		                                  = version4.
		                                local144. = tileModelsToDetach
		                                  = version4.
		                                local144. = constant116
		                                local144. = tileModelsToDetach

		                                ProjectM.CastleBuilding.Placement.PlacementResourcesResult result2 = ProjectM.CastleBuilding.Placement.GetPlacementResourcesResult.GetResult()

		                                Unity.Entities.EntityManager entityManager9 = base.EntityManager
		                                  = data.

		                                System.Boolean boolean10 = ProjectM.CastleBuilding.Placement.GetPlacementResourcesResult.HasEnoughResources()

		                                if (boolean10 == False)
                                            goto INSN_184A51336
                                        endif

		                                INSN_184A51336:

		                                version4.Dispose()

		                                version4.Dispose()
		                            endif
                                    
		                            ulong local161 = 0
		                            return local161



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	System.Boolean ValidateTransformableInto(ProjectM.PrefabGUID prefabGuid, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap, Unity.Entities.Entity transformedTileModel)
		System.Int32 local4 = prefabGuid.GuidHash
		ulong local5 = 0

		System.Boolean boolean = prefabMap.TryGetValue()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.UpgradeableFromTileModel>(local5) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        System.Boolean boolean3 = .HasComponent<ProjectM.PrefabGUID>(transformedTileModel) //(Entity entity)

		        if (boolean3 != False)

		            Unity.Entities.EntityManager entityManager3 = base.EntityManager

		            ProjectM.PrefabGUID componentData = .GetComponentData<ProjectM.PrefabGUID>(transformedTileModel) //(Entity entity)
		            System.Int32 local17 = componentData.GuidHash

		            Unity.Entities.EntityManager entityManager4 = base.EntityManager

		            ProjectM.UpgradeableFromTileModel componentData2 = .GetComponentData<ProjectM.UpgradeableFromTileModel>(local5) //(Entity entity)

		            ProjectM.UpgradeableFromTileModelData value = .Value

		            ProjectM.UpgradeableFromTileModelData value2 = .Value

		            ProjectM.PrefabGUID item = .Item

		            [instruction error - managed method being called is null]

		            if (item != 0)
                        goto INSN_184A5173C
                    endif
		            local5 += 1

		            ProjectM.UpgradeableFromTileModelData value3 = .Value
		        endif
                
		        ulong local25 = 0
		        return local25

		        INSN_184A5173C:



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	System.Void HandleBuildTileModelEvents(Unity.Physics.CollisionWorld collisionWorld, Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap, ProjectM.Terrain.TerrainChunkLookup terrainChunks, ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData/PrepareJobData prepareJobData)
		System.Int64 local5 = 0x1CE0
		ulong local7 = 0
		ulong local8 = 0
		ulong local9 = 0
		System.Int64 local10 = 160
		ulong local11 = 0
		ulong local12 = 0
		System.Int64 local13 = 0xE40
		ulong local14 = 0
		ulong local15 = 0

		System.Boolean local16 = .IsEmptyIgnoreFilter

		if (local16 == False)
		    ProjectM.PrefabCollectionSystem local17 = this._PrefabCollectionSystem
		    ProjectM.GameDataSystem local18 = this._GameDataSystem
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> local19 = local17._PrefabGuidToEntityMap

		    ProjectM.ServerTime local20 = .GetSingleton<ProjectM.ServerTime>()
		    ulong local22 = 0
		    System.Int32 3 = 3

		    ..ctor(3) //(Allocator label)
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<ProjectM.BuildTileModelEvent> local23 = .ToComponentDataArray<ProjectM.BuildTileModelEvent>()
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<ProjectM.Network.FromCharacter> local25 = .ToComponentDataArray<ProjectM.Network.FromCharacter>()

		    while (local8 < )
		        System.Int64 local27 = local8 * 28
		        local8 += local8
		        ulong local30 = 0

		        [instruction error - managed method being called is null]
		        ulong local31 = 0
		        ProjectM.Network.NetworkId local32 = ProjectM.Network.NetworkId.Empty

		        [instruction error - managed method being called is null]

		        if (local26 != 0)

		            System.Boolean local33 = networkIdToEntityMap.TryGetValue()
		        endif
                

		        System.Boolean local46 = this.TryDoStuff()

		        if (local46 == False)
                    goto INSN_184A4AF54
                endif
		        ulong local47 = 0

		        [instruction error - managed method being called is null]
		        ulong local48 = 0

		        [instruction error - managed method being called is null]
		        ulong local49 = 0

		        if (local46 != False)
                    goto INSN_184A4AF5C
                endif

		        Unity.Entities.EntityManager local50 = base.EntityManager

		        ProjectM.ControlledBy local51 = .GetComponentData<ProjectM.ControlledBy>()
		        ulong local52 = 0

		        ..ctor(local51) //(T value)
		        ulong local53 = 0

		        ProjectM.CastleBuilding.Placement.ApplyPlacementResult/JobData local54 = .CreateApplyPlacementJobData()
		        System.Int64 local55 = 7
		          = local54.
		          = local54.
		        System.Int32 local56 = local54.GetUserOwner.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	System.Void HandlePlaceTileModelAbilityCastFinishedEvents(Unity.Physics.CollisionWorld collisionWorld, ProjectM.Terrain.TerrainChunkLookup terrainChunks, ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData/PrepareJobData prepareJobData)
		System.Int64 local4 = 0x1B20
		ulong local6 = 0
		ulong local7 = 0
		System.Int64 local8 = 160
		ulong local9 = 0
		ulong local10 = 0
		System.Int64 local11 = 0xE40
		ulong local12 = 0
		ulong local13 = 0
		ulong local14 = 0

		System.Boolean local15 = .IsEmptyIgnoreFilter

		if (local15 == False)
		    ProjectM.PrefabCollectionSystem local16 = this._PrefabCollectionSystem
		    ProjectM.GameDataSystem local17 = this._GameDataSystem
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> local18 = local16._PrefabGuidToEntityMap

		    ProjectM.ServerTime local19 = .GetSingleton<ProjectM.ServerTime>()
		    ulong local21 = 0
		    System.Int32 3 = 3

		    ..ctor(3) //(Allocator label)
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<ProjectM.AbilityCastFinishedEvent> local22 = .ToComponentDataArray<ProjectM.AbilityCastFinishedEvent>()
		    ulong local24 = 0

		    if (local13 < )
		        System.Int32 0 = 0

		        Unity.Entities.EntityManager local26 = base.EntityManager

		        System.Boolean local27 = .HasComponent<ProjectM.PlaceTilemodelAbility>()

		        if (local27 != False)
		            ulong local28 = 0

		            Unity.Entities.EntityManager local29 = base.EntityManager

		            ProjectM.PlaceTilemodelAbility local30 = .GetComponentData<ProjectM.PlaceTilemodelAbility>()
		            ProjectM.Tiles.TileRotation local32 = local30.SpawnTileRotation
		            ulong local33 = 0

		            Unity.Entities.EntityManager local34 = base.EntityManager

		            ProjectM.ControlledBy local35 = .GetComponentData<ProjectM.ControlledBy>()
		              = prepareJobData.
		              = prepareJobData.
		              = prepareJobData.
		              = prepareJobData.
		              = prepareJobData.
		              = prepareJobData.
		              = prepareJobData.
		              = prepareJobData.
		              = prepareJobData.
		            Unity.Collections.Allocator local38 = prepareJobData._ApplyPlacementHistoryTileModelsToCreate.m_DeprecatedAllocator
		            Unity.Collections.Allocator local39 = prepareJobData._ApplyPlacementHistoryTileModelsToMove.m_DeprecatedAllocator
		            Unity.Collections.Allocator local40 = prepareJobData._CachedTeamsChecked.m_DeprecatedAllocator

		            System.Boolean local50 = this.TryDoStuff()

		            if (local50 != False)
		                ulong local51 = 0

		                Unity.Entities.EntityManager local52 = base.EntityManager

		                ProjectM.ControlledBy local53 = .GetComponentData<ProjectM.ControlledBy>()
		                ulong local54 = 0

		                ..ctor(local53) //(T value)
		                ulong local55 = 0

		                ProjectM.CastleBuilding.Placement.ApplyPlacementResult/JobData local56 = .CreateApplyPlacementJobData()
		                System.Int64 local57 = 7
		                  = local56.
		                  = local56.
		                System.Int32 local58 = local56.GetUserOwner.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	System.Boolean VerifyPathfinding(Unity.Entities.Entity tileModelPrefab, Unity.Entities.Entity character, Unity.Mathematics.float3 targetPosition, ProjectM.Terrain.TerrainChunkLookup terrainChunks)
		ulong local5 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.BlueprintData componentData = this.GetComponentData<ProjectM.BlueprintData>()
		System.Boolean requiresSuccessfullPathfinding = componentData.RequiresSuccessfullPathfinding

		if (requiresSuccessfullPathfinding != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    Unity.Transforms.Translation componentData2 = .GetComponentData<Unity.Transforms.Translation>()
		      = componentData2.

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    ProjectM.MapCollision componentData3 = this.GetComponentData<ProjectM.MapCollision>()

		    Unity.Mathematics.int2 int2 = ProjectM.Pathfinding.PathfindingUtility.WorldToPathfindingTile()
		    ulong local20 = 0

		    .Set({'1' (constant value of type System.Byte)}, {'1' (constant value of type System.Byte)}) //(TerrainType terrainType, Byte value)
		    ulong local24 = 0

		    .Set(local24, {'1' (constant value of type System.Byte)}) //(TerrainType terrainType, Byte value)

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager
		    Unity.Entities.ComponentType[] local27 = new Unity.Entities.ComponentType[6]

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		    local27[0] = componentType

		    Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.MapCollision>()
		    local27[1] = componentType2

		    Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Pathfinding.Pathfinder>()
		    local27[2] = componentType3

		    Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Pathfinding.PathBuffer>()
		    local27[3] = componentType4

		    Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Pathfinding.PathRequestFilledSegmentBuffer>()
		    local27[4] = componentType5

		    Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Pathfinding.PathRequest>()
		    local27[5] = componentType6

		    Unity.Entities.Entity entity = .CreateEntity(local27) //(ComponentType[] types)

		    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		    .SetComponentData<Unity.Transforms.Translation>()

		    Unity.Entities.EntityManager entityManager6 = base.EntityManager

		    .SetComponentData<ProjectM.MapCollision>()

		    Unity.Entities.EntityManager entityManager7 = base.EntityManager

		    .SetComponentData<ProjectM.Pathfinding.Pathfinder>(entity, local20) //(Entity entity, T componentData)
		    ulong local43 = 0

		    ProjectM.Pathfinding.PathfindingSolver pathfindingSolver = ProjectM.Pathfinding.PathfindingSolver.Approach(local20) //(int2 target)

		    ProjectM.Pathfinding.PathRequest pathRequest = ProjectM.Pathfinding.PathRequest.Create()
		      = pathRequest.

		    Unity.Entities.EntityManager entityManager8 = base.EntityManager

		    .SetComponentData<ProjectM.Pathfinding.PathRequest>(entity, local43) //(Entity entity, T componentData)

		    System.Boolean boolean = ProjectM.Pathfinding.PathfindingSystem.ExecutePathRequestSynchronously()

		    System.String string = System.String.Format("PlaceTileModelSystem.VerifyPathfinding - pathFound: {0}", boolean) //(String format, Object arg0)

		    UnityEngine.Debug.Log(string) //(Object message)
		    return boolean
		endif
        
		return True
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	System.Void HandleStartEditTileModelEvents(Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter == False)
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<ProjectM.StartEditTileModelEvent> nativeArray = .ToComponentDataArray<ProjectM.StartEditTileModelEvent>()
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<ProjectM.Network.FromCharacter> nativeArray2 = .ToComponentDataArray<ProjectM.Network.FromCharacter>()

		    while (local3 < )
		        local3 += local3

		        System.Boolean boolean = ProjectM.PlaceTileModelSystem.VerifyAndGetTarget()

		        if (boolean != False)

		            System.Boolean boolean2 = ProjectM.PlaceTileModelSystem.VerifySharedCanStartEditOrDismantle()

		            if (boolean2 != False)

		                Unity.Entities.EntityManager entityManager = base.EntityManager

		                System.Boolean boolean3 = ProjectM.PlaceTileModelSystem.VerifyIfCanMoveOrRotateAfterBuilt(entityManager, local3) //(EntityManager entityManager, Entity tileModelEntity)

		                if (boolean3 != False)

		                    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		                    ProjectM.EditableTileModel componentData = .GetComponentData<ProjectM.EditableTileModel>()
		                    ProjectM.PrefabGUID dismantleAbility = componentData.DismantleAbility
		                    System.Boolean canRepair = componentData.CanRepair

		                    [instruction error - managed method being called is null]
		                      = componentData.

		                    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		                    .SetComponentData<ProjectM.EditableTileModel>()

		                    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                    System.Boolean boolean4 = .AddComponent<ProjectM.IsEditingTileModel>(local3) //(Entity entity)

		                    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                    ProjectM.CastleBuilding.CurrentTileModelEditing componentData2 = .GetComponentData<ProjectM.CastleBuilding.CurrentTileModelEditing>()

		                    Unity.Entities.EntityManager entityManager6 = base.EntityManager

		                    .SetComponentData<ProjectM.CastleBuilding.CurrentTileModelEditing>()
		                endif
                        
		                local3 += 1
		            endwhile
                    

		            Unity.Entities.EntityManager entityManager7 = base.EntityManager
		            Unity.Entities.EntityQuery _StartEditQuery = this._StartEditQuery

		            .DestroyEntity(_StartEditQuery) //(EntityQuery entityQuery)
		            local3 += 1
		            throw new System.MissingMethodException()

		            if (local7 != 0)
                        goto INSN_184A4F491
                    endif

		            if (local3 == 0)
                        goto INSN_184A4F457
                    endif
		            System.Int32 -1 = 4294967295

		            if ( != 331)
                        goto INSN_184A4F457
                    endif

		            INSN_184A4F457:
		            throw new System.MissingMethodException()

		            if (local7 != 0)
                        goto INSN_184A4F49C
                    endif
		        endif
                
		        return

		        INSN_184A4F491:

		        INSN_184A4F49C:



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	System.Void HandleCancelEditTileModelEvents(Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter == False)
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<ProjectM.CancelEditTileModelEvent> nativeArray = .ToComponentDataArray<ProjectM.CancelEditTileModelEvent>()
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<ProjectM.Network.FromCharacter> nativeArray2 = .ToComponentDataArray<ProjectM.Network.FromCharacter>()

		    while (local3 < )
		        local3 += local3

		        System.Boolean boolean = ProjectM.PlaceTileModelSystem.VerifyAndGetTarget()

		        if (boolean != False)

		            Unity.Entities.EntityManager entityManager = base.EntityManager

		            System.Boolean boolean2 = ProjectM.PlaceTileModelSystem.VerifyEditableTileModel(entityManager, local3) //(EntityManager entityManager, Entity tileModelEntity)

		            if (boolean2 != False)

		                Unity.Entities.EntityManager entityManager2 = base.EntityManager

		                System.Boolean boolean3 = ProjectM.PlaceTileModelSystem.VerifyIfIsCurrentlyEditing()

		                if (boolean3 != False)

		                    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		                    ProjectM.PlaceTileModelSystem.ClearEditing()
		                endif
                        
		                local3 += 1
		            endwhile
                    

		            Unity.Entities.EntityManager entityManager4 = base.EntityManager
		            Unity.Entities.EntityQuery _CancelEditQuery = this._CancelEditQuery

		            .DestroyEntity(_CancelEditQuery) //(EntityQuery entityQuery)
		            local3 += 1
		            throw new System.MissingMethodException()

		            if (local7 != 0)
                        goto INSN_184A4C284
                    endif

		            if (local3 == 0)
                        goto INSN_184A4C24A
                    endif
		            System.Int32 -1 = 4294967295

		            if ( != 201)
                        goto INSN_184A4C24A
                    endif

		            INSN_184A4C24A:
		            throw new System.MissingMethodException()

		            if (local7 != 0)
                        goto INSN_184A4C28F
                    endif
		        endif
                
		        return

		        INSN_184A4C284:

		        INSN_184A4C28F:



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	System.Void HandleConnectionChangedEvents()
		ulong local2 = 0
		ulong local3 = 0

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter == False)
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<ProjectM.UserConnectionChangedEvent> nativeArray = .ToComponentDataArray<ProjectM.UserConnectionChangedEvent>()

		    while (local3 < )
		        System.Int32 0 = 0

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Controller>()

		        if (boolean != False)

		            Unity.Entities.EntityManager entityManager2 = base.EntityManager

		            System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.CastleBuilding.CurrentTileModelEditing>()

		            if (boolean2 != False)

		                Unity.Entities.EntityManager entityManager3 = base.EntityManager

		                System.Boolean boolean3 = ProjectM.PlaceTileModelSystem.VerifyEditableTileModel(entityManager3, local3) //(EntityManager entityManager, Entity tileModelEntity)

		                if (boolean3 != False)

		                    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                    System.Boolean boolean4 = ProjectM.PlaceTileModelSystem.VerifyIfIsCurrentlyEditing()

		                    if (boolean4 != False)

		                        Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                        ProjectM.PlaceTileModelSystem.ClearEditing()
		                    endif
                            
		                    ulong local25 = 0

		                    Unity.Entities.EntityManager entityManager6 = base.EntityManager

		                    .SetComponentData<ProjectM.CastleBuilding.CurrentTileModelEditing>()
		                endif
                        
		                local3 += 1
		            endwhile
                    
		            throw new System.MissingMethodException()

		            if (local28 != 0)
                        goto INSN_184A4C562
                    endif
		        endif
                
		        return

		        INSN_184A4C562:



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	System.Void HandleMoveTileModelEvents(Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap, Unity.Physics.CollisionWorld collisionWorld, ProjectM.Terrain.TerrainChunkLookup terrainChunks, ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData/PrepareJobData prepareJobData)
		System.Int64 local5 = 0x3390
		ulong local7 = 0
		ulong local8 = 0
		ulong local9 = 0
		System.Int64 local10 = 0xE40
		ulong local11 = 0
		System.Int64 local12 = 0xD70
		ulong local13 = 0
		System.Int64 local14 = 160
		ulong local15 = 0
		ulong local16 = 0

		System.Boolean local17 = .IsEmptyIgnoreFilter

		if (local17 == False)
		    ProjectM.PrefabCollectionSystem local18 = this._PrefabCollectionSystem
		    ProjectM.GameDataSystem local19 = this._GameDataSystem
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> local20 = local18._PrefabGuidToEntityMap

		    ProjectM.ServerTime local21 = .GetSingleton<ProjectM.ServerTime>()
		    ulong local23 = 0
		    System.Int32 3 = 3

		    ..ctor(3) //(Allocator label)
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<ProjectM.MoveTileModelEvent> local24 = .ToComponentDataArray<ProjectM.MoveTileModelEvent>()
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<ProjectM.Network.FromCharacter> local26 = .ToComponentDataArray<ProjectM.Network.FromCharacter>()

		    while (local8 < )
		        System.Int32 0 = 0
		        local8 += local8
		        ulong local30 = 0

		        System.Boolean local31 = ProjectM.PlaceTileModelSystem.VerifyAndGetTarget()

		        if (local31 != False)
		            ulong local32 = 0

		            Unity.Entities.EntityManager local33 = base.EntityManager
		            ulong local34 = 0

		            System.Boolean local35 = ProjectM.PlaceTileModelSystem.VerifyEditableTileModel(local33, local8) //(EntityManager entityManager, Entity tileModelEntity)

		            if (local35 != False)
		                ulong local36 = 0

		                Unity.Entities.EntityManager local37 = base.EntityManager
		                ulong local38 = 0

		                System.Boolean local39 = ProjectM.PlaceTileModelSystem.VerifyIfIsCurrentlyEditing()

		                if (local39 != False)
		                    ulong local40 = 0

		                    Unity.Entities.EntityManager local41 = base.EntityManager
		                    ulong local42 = 0

		                    ProjectM.PlaceTileModelSystem.ClearEditing()
		                    ulong local43 = 0

		                    Unity.Entities.EntityManager local44 = base.EntityManager

		                    ProjectM.PrefabGUID local45 = .GetComponentData<ProjectM.PrefabGUID>(local8) //(Entity entity)
		                    System.Int32 local46 = local45.GuidHash

		                    Unity.Entities.Entity local47 = .Item
		                    ulong local48 = 0

		                    System.Single local49 = ProjectM.Tiles.TileUtility.GetEulerRotationFromTileRotation()
		                    ulong local51 = 0
		                    ulong local52 = 0
		                    System.Int64 local53 = 1

		                    Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> local54 = .GetComponentDataFromEntity<ProjectM.TileData>()
		                    Unity.Physics.Broadphase local55 = collisionWorld.Broadphase
		                      = collisionWorld.
		                      = collisionWorld.
		                      = collisionWorld.
		                      = collisionWorld.
		                      = collisionWorld.
		                      = collisionWorld.
		                    Unity.Entities.LookupCache local58 = local54.m_Cache

		                    Unity.Mathematics.float3 local61 = ProjectM.Tiles.TileUtility.GetSnappedPosition()
		                    System.Single local62 = local61.z
		                    ulong local63 = 0

		                    Unity.Entities.EntityManager local64 = base.EntityManager

		                    ProjectM.EditableTileModel local65 = .GetComponentData<ProjectM.EditableTileModel>()
		                    ProjectM.PrefabGUID local67 = local65.DismantleAbility
		                    System.Boolean local68 = local65.CanRepair

		                    if (local65 == 0)
		                        ulong local69 = 0

		                        Unity.Entities.EntityManager local70 = base.EntityManager

		                        Unity.Transforms.Translation local71 = .GetComponentData<Unity.Transforms.Translation>()
		                          = local71.
		                    endif
                            

		                    if (constant102 != 0)
                                goto INSN_184A4D703
                            endif
		                    ulong local72 = 0

		                    Unity.Entities.EntityManager local73 = base.EntityManager

		                    Unity.Transforms.Rotation local74 = .GetComponentData<Unity.Transforms.Rotation>()

		                    INSN_184A4D703:

		                    System.Boolean local77 = this.VerifyPathfinding()

		                    if (local77 == False)
                                goto INSN_184A4DC49
                            endif
		                    SingletonAccessor`1<ProjectM.SyncedServerDebugSettings> local78 = this._ServerDebugSettings
		                    ulong local79 = 0

		                    ProjectM.SyncedServerDebugSettings local80 = ProjectM.SyncedServerDebugSettings.GetSmart()
		                    System.Boolean local81 = local80.AllWaypointsUnlocked
		                    System.Boolean local82 = local80.EveryoneIsAdmin
		                    System.Boolean local83 = local80._Initialized

		                    if (local83 != False)
                                goto INSN_184A4D800
                            endif
		                    ulong local84 = 0

		                    System.Boolean local85 = .HasLocalBuildingDebuggingSingleton()

		                    INSN_184A4D800:
		                    System.Int64 local86 = 1
		                    System.Int64 local94 = 1

		                    ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation local95 = ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation.Create()
		                    System.Int32 local97 = local95.TileModelPrefab.Version
		                    Unity.Transforms.Rotation local98 = local95.NewRotation
		                    System.Boolean local99 = local95.SkipNetworkedChildren

		                    ProjectM.CastleBuilding.Placement.FullPlacementJobData local101 = .CreateFullJobData()
		                    System.Int64 local102 = 0xE40
		                    ulong local103 = 0

		                    ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData local104 = .CreateGetPlacementJobData()
		                    System.Int64 local105 = 0xD70
		                    ulong local106 = 0

		                    ProjectM.CastleBuilding.Placement.PlacementResult local107 = ProjectM.CastleBuilding.Placement.GetPlacementResult.GetResult()
		                    System.Boolean local108 = local107.UserTeam.has_value
		                      = local107.
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData> local109 = local107.TileModelsToCreate
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData> local110 = local107.TileModelsToMove
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.BlockedTileModelData> local111 = local107.TileModelsToBlock
		                    Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.TileModelBlockReasonData> local112 = local107.BlockReasonsPerBlockedTileModel
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> local113 = local107.TileModelsToDestroy
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.AttachTileModelData> local114 = local107.TileModelsToAttach
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> local115 = local107.TileModelsToDetach
		                    ulong local116 = 0

		                    Unity.Entities.EntityManager local117 = base.EntityManager

		                    ProjectM.ControlledBy local118 = .GetComponentData<ProjectM.ControlledBy>()
		                    ulong local119 = 0

		                    ..ctor(local118) //(T value)
		                    ulong local120 = 0

		                    ProjectM.CastleBuilding.Placement.ApplyPlacementResult/JobData local121 = .CreateApplyPlacementJobData()
		                    System.Int64 local122 = 7
		                      = local121.
		                      = local121.
		                    System.Int32 local123 = local121.GetUserOwner.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	System.Void HandleDismantleTileModelEvents(Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap)
		ulong local3 = 0
		ulong local4 = 0

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter == False)
		    ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<ProjectM.DismantleTileModelEvent> nativeArray = .ToComponentDataArray<ProjectM.DismantleTileModelEvent>()
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<ProjectM.Network.FromCharacter> nativeArray2 = .ToComponentDataArray<ProjectM.Network.FromCharacter>()

		    while (local4 < )
		        local4 += local4

		        System.Boolean boolean = ProjectM.PlaceTileModelSystem.VerifyAndGetTarget()

		        if (boolean != False)

		            System.Boolean boolean2 = ProjectM.PlaceTileModelSystem.VerifySharedCanStartEditOrDismantle()

		            if (boolean2 != False)

		                Unity.Entities.EntityManager entityManager = base.EntityManager

		                System.Boolean boolean3 = ProjectM.PlaceTileModelSystem.VerifyCanDismantle(entityManager, local4) //(EntityManager entityManager, Entity tileModelEntity)

		                if (boolean3 != False)

		                    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		                    ProjectM.EditableTileModel componentData = .GetComponentData<ProjectM.EditableTileModel>()
		                    ProjectM.PrefabGUID dismantleAbility = componentData.DismantleAbility
		                    System.Boolean canRepair = componentData.CanRepair

		                    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		                    System.Boolean boolean4 = .HasComponent<ProjectM.AbilityBar_Shared>()

		                    if (boolean4 != False)

		                        Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                        System.Boolean boolean5 = .HasComponent<ProjectM.AbilityGroupSlotBuffer>()

		                        if (boolean5 != False)

		                            Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                            ProjectM.AbilityBar_Shared componentData2 = .GetComponentData<ProjectM.AbilityBar_Shared>()
		                            System.UInt16 _Identifier = componentData2.SpellCooldownModifier._Identifier
		                            ulong local47 = 0

		                            [instruction error - managed method being called is null]

		                            [instruction error - managed method being called is null]

		                            if (_Identifier == constant78)

		                                Unity.Entities.EntityManager entityManager6 = base.EntityManager
		                                Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap
		                                System.Int32 local53 = dismantleAbility.GuidHash

		                                System.Boolean boolean6 = ProjectM.AbilityUtilitiesServer.ValidateAbilityExists()

		                                if (boolean6 != False)

		                                    Unity.Entities.EntityManager entityManager7 = base.EntityManager

		                                    .SetComponentData<ProjectM.AbilityBar_Shared>()

		                                    Unity.Entities.EntityManager entityManager8 = base.EntityManager

		                                    System.Boolean boolean7 = .HasComponent<ProjectM.DismantleAbility>(local4) //(Entity entity)

		                                    if (boolean7 != False)

		                                        Unity.Entities.EntityManager entityManager9 = base.EntityManager

		                                        ProjectM.DismantleAbility componentData3 = .GetComponentData<ProjectM.DismantleAbility>(local4) //(Entity entity)

		                                        Unity.Entities.EntityManager entityManager10 = base.EntityManager

		                                        .SetComponentData<ProjectM.DismantleAbility>(local4, local4) //(Entity entity, T componentData)
		                                    endif
                                            

		                                    Unity.Entities.EntityManager entityManager11 = base.EntityManager

		                                    System.Boolean boolean8 = .HasComponent<ProjectM.AbilityStateBuffer>(local4) //(Entity entity)

		                                    if (boolean8 == False)
                                                goto INSN_184A4CDCC
                                            endif

		                                    Unity.Entities.EntityManager entityManager12 = base.EntityManager

		                                    Unity.Entities.DynamicBuffer`1<ProjectM.AbilityStateBuffer> buffer = .GetBuffer<ProjectM.AbilityStateBuffer>()

		                                    Unity.Collections.NativeArray`1<T> nativeArray3 = .ToNativeArray()

		                                    while (local4 < )
		                                        System.Int32 0 = 0

		                                        Unity.Entities.EntityManager entityManager13 = base.EntityManager

		                                        System.Boolean boolean9 = .HasComponent<ProjectM.AbilityTarget>()

		                                        if (boolean9 != False)

		                                            Unity.Entities.EntityManager entityManager14 = base.EntityManager

		                                            ProjectM.AbilityTarget componentData4 = .GetComponentData<ProjectM.AbilityTarget>()

		                                            [instruction error - managed method being called is null]
		                                              = componentData4.

		                                            Unity.Entities.EntityManager entityManager15 = base.EntityManager

		                                            .SetComponentData<ProjectM.AbilityTarget>()
		                                        endif
                                                
		                                        local4 += 1
		                                    endwhile
                                            
		                                    throw new System.MissingMethodException()

		                                    INSN_184A4CDCC:

		                                    [instruction error - managed method being called is null]
		                                      = local85.

		                                    Unity.Entities.EntityManager entityManager16 = base.EntityManager

		                                    .SetComponentData<ProjectM.EditableTileModel>()
		                                endif
                                        
		                            endif
                                    
		                            local4 += 1
		                        endwhile
                                

		                        Unity.Entities.EntityManager entityManager17 = base.EntityManager
		                        Unity.Entities.EntityQuery _DismantleTileQuery = this._DismantleTileQuery

		                        .DestroyEntity(_DismantleTileQuery) //(EntityQuery entityQuery)
		                        local4 += 1
		                        throw new System.MissingMethodException()

		                        if (constant138 != 0)
                                    goto INSN_184A4CF42
                                endif

		                        if (local4 == 0)
                                    goto INSN_184A4CF06
                                endif
		                        System.Int32 -1 = 4294967295

		                        if ( != 666)
                                    goto INSN_184A4CF06
                                endif

		                        INSN_184A4CF06:
		                        throw new System.MissingMethodException()

		                        if (constant145 != 0)
                                    goto INSN_184A4CF4D
                                endif
		                    endif
                            
		                    return
		                    throw new System.NullReferenceException()

		                    INSN_184A4CF42:

		                    INSN_184A4CF4D:



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	System.Void HandleRepairTileModelEvents(Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap)
		ulong local3 = 0
		ulong local4 = 0

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter == False)
		    ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<ProjectM.RepairTileModelEvent> nativeArray = .ToComponentDataArray<ProjectM.RepairTileModelEvent>()
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<ProjectM.Network.FromCharacter> nativeArray2 = .ToComponentDataArray<ProjectM.Network.FromCharacter>()

		    while (local4 < )
		        local4 += local4

		        System.Boolean boolean = ProjectM.PlaceTileModelSystem.VerifyAndGetTarget()

		        if (boolean != False)

		            Unity.Entities.EntityManager entityManager = base.EntityManager

		            System.Boolean boolean2 = ProjectM.PlaceTileModelSystem.VerifyEditableTileModel(entityManager, local4) //(EntityManager entityManager, Entity tileModelEntity)

		            if (boolean2 != False)

		                Unity.Entities.EntityManager entityManager2 = base.EntityManager

		                System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.EditableTileModel>(entityManager2, local4, local3) //(EntityManager entityManager, Entity entity, T& component)

		                if (boolean3 != False)

		                    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		                    System.Boolean boolean4 = .HasComponent<ProjectM.AbilityBar_Shared>()

		                    if (boolean4 != False)

		                        Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                        System.Boolean boolean5 = .HasComponent<ProjectM.AbilityGroupSlotBuffer>()

		                        if (boolean5 != False)

		                            Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                            ProjectM.AbilityBar_Shared componentData = .GetComponentData<ProjectM.AbilityBar_Shared>()
		                            System.UInt16 _Identifier = componentData.SpellCooldownModifier._Identifier
		                            ulong local42 = 0

		                            [instruction error - managed method being called is null]

		                            [instruction error - managed method being called is null]

		                            if (_Identifier == constant71)

		                                Unity.Entities.EntityManager entityManager6 = base.EntityManager
		                                Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		                                System.Boolean boolean6 = ProjectM.AbilityUtilitiesServer.ValidateAbilityExists()

		                                if (boolean6 != False)

		                                    Unity.Entities.EntityManager entityManager7 = base.EntityManager

		                                    .SetComponentData<ProjectM.AbilityBar_Shared>()

		                                    Unity.Entities.EntityManager entityManager8 = base.EntityManager

		                                    System.Boolean boolean7 = .HasComponent<ProjectM.RepairAbility>(local4) //(Entity entity)

		                                    if (boolean7 != False)

		                                        Unity.Entities.EntityManager entityManager9 = base.EntityManager

		                                        ProjectM.RepairAbility componentData2 = .GetComponentData<ProjectM.RepairAbility>(local4) //(Entity entity)

		                                        Unity.Entities.EntityManager entityManager10 = base.EntityManager

		                                        .SetComponentData<ProjectM.RepairAbility>(local4, local4) //(Entity entity, T componentData)
		                                    endif
                                            

		                                    Unity.Entities.EntityManager entityManager11 = base.EntityManager

		                                    System.Boolean boolean8 = .HasComponent<ProjectM.AbilityStateBuffer>(local4) //(Entity entity)

		                                    if (boolean8 == False)
                                                goto INSN_184A4EE3F
                                            endif

		                                    Unity.Entities.EntityManager entityManager12 = base.EntityManager

		                                    Unity.Entities.DynamicBuffer`1<ProjectM.AbilityStateBuffer> buffer = .GetBuffer<ProjectM.AbilityStateBuffer>()

		                                    Unity.Collections.NativeArray`1<T> nativeArray3 = .ToNativeArray()

		                                    while (local4 < )
		                                        System.Int32 0 = 0

		                                        Unity.Entities.EntityManager entityManager13 = base.EntityManager

		                                        System.Boolean boolean9 = .HasComponent<ProjectM.AbilityTarget>()

		                                        if (boolean9 != False)

		                                            Unity.Entities.EntityManager entityManager14 = base.EntityManager

		                                            ProjectM.AbilityTarget componentData3 = .GetComponentData<ProjectM.AbilityTarget>()

		                                            [instruction error - managed method being called is null]
		                                              = componentData3.

		                                            Unity.Entities.EntityManager entityManager15 = base.EntityManager

		                                            .SetComponentData<ProjectM.AbilityTarget>()
		                                        endif
                                                
		                                        local4 += 1
		                                    endwhile
                                            
		                                    throw new System.MissingMethodException()

		                                    INSN_184A4EE3F:

		                                    [instruction error - managed method being called is null]
		                                      = local79.

		                                    Unity.Entities.EntityManager entityManager16 = base.EntityManager

		                                    .SetComponentData<ProjectM.EditableTileModel>(local4, local3) //(Entity entity, T componentData)
		                                endif
                                        
		                            endif
                                    
		                            local4 += 1
		                        endwhile
                                

		                        Unity.Entities.EntityManager entityManager17 = base.EntityManager
		                        Unity.Entities.EntityQuery _RepairTileQuery = this._RepairTileQuery

		                        .DestroyEntity(_RepairTileQuery) //(EntityQuery entityQuery)
		                        local4 += 1
		                        throw new System.MissingMethodException()

		                        if (local9 != 0)
                                    goto INSN_184A4EFBC
                                endif

		                        if (local4 == 0)
                                    goto INSN_184A4EF83
                                endif
		                        System.Int32 -1 = 4294967295

		                        if ( != 647)
                                    goto INSN_184A4EF83
                                endif

		                        INSN_184A4EF83:
		                        throw new System.MissingMethodException()

		                        if (local9 != 0)
                                    goto INSN_184A4EFC7
                                endif
		                    endif
                            
		                    return
		                    throw new System.NullReferenceException()

		                    INSN_184A4EFBC:

		                    INSN_184A4EFC7:



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	System.Void HandleBuildWallpaperEvents(Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter == False)
		    ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		    ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<ProjectM.BuildWallpaperEvent> nativeArray = .ToComponentDataArray<ProjectM.BuildWallpaperEvent>()
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<ProjectM.Network.FromCharacter> nativeArray2 = .ToComponentDataArray<ProjectM.Network.FromCharacter>()

		    if (local3 < )
		        local3 += local3

		        System.Boolean boolean = ProjectM.PlaceTileModelSystem.VerifyAndGetTarget()

		        if (boolean != False)

		            System.Boolean boolean2 = .TryGetValue()

		            if (boolean2 != False)

		                System.Boolean boolean3 = this.HasUnlockedBlueprint()

		                if (boolean3 != False)

		                    System.Boolean boolean4 = ProjectM.PlaceTileModelSystem.VerifySharedCanStartEditOrDismantle()

		                    if (boolean4 != False)

		                        Unity.Entities.EntityManager entityManager = base.EntityManager

		                        System.Boolean boolean5 = ProjectM.PlaceTileModelSystem.VerifyBuildableWallpaperTargetWithOrientation()

		                        if (boolean5 != False)

		                            System.Boolean boolean6 = .TryGetValue(local2, local3) //(TKey key, TValue& item)
		                            ulong local28 = 0

		                            if (boolean6 == False)
                                        goto INSN_184A4BC80
                                    endif

		                            System.Boolean boolean7 = this.HasUnlockedBlueprint()

		                            if (boolean7 == False)
                                        goto INSN_184A4BC80
                                    endif
		                            ulong local30 = 0
		                            System.Int32 10 = 10
		                            System.Int32 3 = 3

		                            ..ctor(10, 3) //(Int32 capacity, Allocator allocator)
		                            ulong local31 = 0
		                            System.Int32 10 = 10
		                            System.Int32 3 = 3

		                            ..ctor(10, 3) //(Int32 capacity, Allocator allocator)

		                            Unity.Entities.EntityManager entityManager2 = base.EntityManager

		                            ProjectM.CastleBuilding.Placement.GetPlacementResourcesResult.GetResourceRequirements(entityManager2, local2, _GameDataSystem, local31) //(EntityManager entityManager, PrefabGUID prefabGuid, GameDataSystem gameDataSystem, NativeHashMap`2 result)

		                            Unity.Entities.EntityManager entityManager3 = base.EntityManager
		                            SingletonAccessor`1<ProjectM.SyncedServerDebugSettings> _ServerDebugSettings = this._ServerDebugSettings

		                            System.Boolean boolean8 = ProjectM.CastleBuilding.Placement.GetPlacementResourcesResult.HasEnoughResources()

		                            if (boolean8 != False)

		                                Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                                ProjectM.CastleBuilding.Placement.ApplyPlacementResourcesResult.Execute()

		                                Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                                System.Boolean boolean9 = .HasComponent<ProjectM.Wallpaper_FourSplits>(local3) //(Entity entity)

		                                if (boolean9 == False)

		                                    Unity.Entities.EntityManager entityManager6 = base.EntityManager

		                                    System.Boolean boolean10 = .HasComponent<ProjectM.Wallpaper_TwoSplits>(local3) //(Entity entity)

		                                    if (boolean10 == False)

		                                        Unity.Entities.EntityManager entityManager7 = base.EntityManager

		                                        System.Boolean boolean11 = .HasComponent<ProjectM.Wallpaper_NotSplit>(local3) //(Entity entity)

		                                        if (boolean11 == False)
                                                    goto INSN_184A4BC38
                                                endif

		                                        Unity.Entities.EntityManager entityManager8 = base.EntityManager

		                                        ProjectM.Wallpaper_NotSplit componentData = .GetComponentData<ProjectM.Wallpaper_NotSplit>(local3) //(Entity entity)

		                                        if ( != 1)
                                                    goto INSN_184A4BD64
                                                endif

		                                        Unity.Entities.EntityManager entityManager9 = base.EntityManager

		                                        .SetComponentData<ProjectM.Wallpaper_NotSplit>(local3, local2) //(Entity entity, T componentData)
		                                    else

		                                        Unity.Entities.EntityManager entityManager10 = base.EntityManager

		                                        ProjectM.Wallpaper_TwoSplits componentData2 = .GetComponentData<ProjectM.Wallpaper_TwoSplits>()
		                                        System.Byte activeOverride = componentData2.ActiveOverride

		                                        if ( == 1)
		                                        else

		                                            if ( == 3)
		                                            endif
                                                    

		                                            Unity.Entities.EntityManager entityManager11 = base.EntityManager

		                                            .SetComponentData<ProjectM.Wallpaper_TwoSplits>()
		                                        else

		                                            Unity.Entities.EntityManager entityManager12 = base.EntityManager

		                                            ProjectM.Wallpaper_FourSplits componentData3 = .GetComponentData<ProjectM.Wallpaper_FourSplits>()
		                                            System.Byte activeOverride2 = componentData3.ActiveOverride

		                                            if ( != 3)

		                                                if ( != 3)

		                                                    if ( != 3)

		                                                        if (constant107 == 1)
		                                                        else
		                                                        else
		                                                        else
		                                                        endif
                                                                

		                                                        Unity.Entities.EntityManager entityManager13 = base.EntityManager

		                                                        .SetComponentData<ProjectM.Wallpaper_FourSplits>()
		                                                    endif
                                                            

		                                                    .Dispose()
		                                                    local3 += 1
		                                                endif
                                                        

		                                                .Dispose()
		                                                local3 += 1
		                                            else
		                                            endif
                                                    
		                                        endif
                                                
		                                        local3 += 1
		                                    endif
                                            

		                                    Unity.Entities.EntityManager entityManager14 = base.EntityManager
		                                    Unity.Entities.EntityQuery _BuildWallpaperQuery = this._BuildWallpaperQuery

		                                    .DestroyEntity(_BuildWallpaperQuery) //(EntityQuery entityQuery)
		                                    local3 += 1
		                                endif
                                        
		                                throw new System.MissingMethodException()

		                                if (local2 != 0)
                                            goto INSN_184A4BF15
                                        endif

		                                if (local3 == 0)
                                            goto INSN_184A4BD17
                                        endif
		                                System.Int32 -1 = 4294967295

		                                if ( != 894)
                                            goto INSN_184A4BD17
                                        endif

		                                INSN_184A4BD17:
		                                throw new System.MissingMethodException()

		                                if (local2 != 0)
                                            goto INSN_184A4BF20
                                        endif
		                            endif
                                    
		                            return

		                            INSN_184A4BD64:

		                            System.String string = System.String.Format()
		                            System.ArgumentException argumentException = new System.ArgumentException()

		                            argumentException..ctor(string) //(String message)
		                        endif
                                

		                        System.String string2 = System.String.Format()
		                        System.ArgumentException argumentException2 = new System.ArgumentException()

		                        argumentException2..ctor(string2) //(String message)
		                    endif
                            

		                    System.String string3 = System.String.Format()
		                    System.ArgumentException argumentException3 = new System.ArgumentException()

		                    argumentException3..ctor(string3) //(String message)

		                    INSN_184A4BF15:

		                    INSN_184A4BF20:



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	System.Boolean HasUnlockedBlueprint(Unity.Entities.Entity user, ProjectM.PrefabGUID prefabGuid, Unity.Entities.Entity prefab)
		System.Int32 local4 = prefabGuid.GuidHash
		ulong local6 = 0
		ulong local7 = 0

		ProjectM.SyncedServerDebugSettings smart = ProjectM.SyncedServerDebugSettings.GetSmart()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.BlueprintData>(entityManager, prefab, local6) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean != False)
		    ProjectM.ProgressionDependencySystem _ProgressionDependencySystem = this._ProgressionDependencySystem
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.PrefabGUID> _Dependencies = _ProgressionDependencySystem._Dependencies

		    System.Boolean boolean2 = .TryGetValue(local4, local6) //(TKey key, TValue& item)

		    if (boolean2 != False)
		        ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		        Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		        Unity.Entities.Entity item = .Item
		        ulong local22 = 0

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        ProjectM.BlueprintData componentData = this.GetComponentData<ProjectM.BlueprintData>(local22) //(Entity entity)
		    endif
            

		    if (_PrefabCollectionSystem != 0)
                goto INSN_184A4F809
            endif

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    System.Boolean boolean3 = ProjectM.ProgressionUtility.TryGetProgressionEntity(entityManager3, user, local7) //(EntityManager entityManager, Entity user, Entity& progressionEntity)

		    if (boolean3 == False)
                goto INSN_184A4F7E2
            endif
		    ulong local30 = 0

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		    ProjectM.Network.User componentData2 = this.GetComponentData<ProjectM.Network.User>(local30) //(Entity entity)
		    ulong local33 = 0

		    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedBlueprintElement> buffer = this.GetBuffer<ProjectM.UnlockedBlueprintElement>(local33) //(Entity entity)

		    System.Int32 length = .Length

		    if (length <= 0)
                goto INSN_184A4F7E2
            endif

		    ProjectM.UnlockedBlueprintElement item2 = .Item
		    ProjectM.PrefabGUID local40 = item2.UnlockedBlueprint

		    [instruction error - managed method being called is null]

		    if (item2 != 0)
                goto INSN_184A4F800
            endif
		    local7 += 1

		    System.Int32 length2 = .Length
		endif
        
		ulong local42 = 0
		return local42

		INSN_184A4F800:

		INSN_184A4F809:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	static System.Boolean VerifyAndGetTarget(Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap, ProjectM.Network.INetworkEventWithTarget eventData, Unity.Entities.Entity& entity)
		ulong local3 = 0

		if (local3 < local4)
		    local3 += local3
		    local3 += 1
		endif
        
		  = local3.

		System.Boolean boolean = networkIdToEntityMap.TryGetValue()
		return boolean
		local3 += local3
		boolean += constant6
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	static System.Boolean VerifySharedCanStartEditOrDismantle(Unity.Entities.ComponentSystemBase systemBase, Unity.Entities.Entity tileModelEntity, Unity.Entities.Entity character)

		Unity.Entities.EntityManager entityManager = systemBase.EntityManager

		System.Boolean boolean = .Exists(tileModelEntity) //(Entity entity)

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent<ProjectM.DestroyAfterDurationCounter>(tileModelEntity) //(Entity entity)

		    if (boolean2 == False)

		        System.Boolean boolean3 = ProjectM.PlaceTileModelSystem.VerifyEditableTileModel(entityManager, tileModelEntity) //(EntityManager entityManager, Entity tileModelEntity)

		        if (boolean3 != False)

		            System.Boolean boolean4 = .HasComponent<ProjectM.CastleBuilding.CanBuildTileModels>(character) //(Entity entity)

		            if (boolean4 != False)

		                System.Boolean boolean5 = ProjectM.PlaceTileModelSystem.VerifyCorrectOwnership(entityManager, tileModelEntity, character) //(EntityManager entityManager, Entity tileModelEntity, Entity character)

		                if (boolean5 != False)

		                    ProjectM.EditableTileModel componentData = .GetComponentData<ProjectM.EditableTileModel>(tileModelEntity) //(Entity entity)

		                    System.Boolean boolean6 = .TryGetSyncedEntity(tileModelEntity) //(Entity& entity)

		                    if (boolean6 != False)
		                        ulong local19 = 0

		                        [instruction error - managed method being called is null]

		                        [instruction error - managed method being called is null]

		                        if (boolean6 == False)

		                            System.Boolean boolean7 = ProjectM.PlaceTileModelSystem.VerifyIfNotCurrentlyEditing(entityManager, character) //(EntityManager entityManager, Entity character)

		                            if (boolean7 != False)

		                                ProjectM.EditableTileModel componentData2 = .GetComponentData<ProjectM.EditableTileModel>(character) //(Entity entity)

		                                if (componentData2 == 0)
		                                    return True
		                                endif
                                        
		                                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	static System.Boolean VerifyTileModelNotBeingDissolved(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity tileModelEntity)

		System.Boolean boolean = .Exists(tileModelEntity) //(Entity entity)

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent<ProjectM.DestroyAfterDurationCounter>(tileModelEntity) //(Entity entity)

		    if (boolean2 == False)
		        return True
		    endif
            
		    ulong local5 = 0
		    return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	static System.Boolean VerifyEditableTileModel(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity tileModelEntity)

		System.Boolean boolean = .Exists(tileModelEntity) //(Entity entity)

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent<ProjectM.EditableTileModel>(tileModelEntity) //(Entity entity)

		    if (boolean2 != False)

		        System.Boolean boolean3 = .HasComponent<ProjectM.Tiles.TileModel>(tileModelEntity) //(Entity entity)

		        if (boolean3 != False)
		            return True
		        endif
                
		        ulong local6 = 0
		        return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	static System.Boolean VerifyBuildableWallpaperTargetWithOrientation(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity tileModelEntity, ProjectM.WallpaperOrientation targetOrientation, ProjectM.PrefabGUID parentBlueprintGUID, ProjectM.ObjectSplits& objectSplits, ProjectM.WallpaperStyleData& targetStyleData)
		System.Int32 local6 = parentBlueprintGUID.GuidHash
		ulong local7 = 0
		. = 255

		System.Boolean boolean = .Exists(tileModelEntity) //(Entity entity)

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent<ProjectM.WallpaperStyles>(tileModelEntity) //(Entity entity)

		    if (boolean2 != False)

		        ProjectM.WallpaperStyles componentData = .GetComponentData<ProjectM.WallpaperStyles>()
		        ulong local12 = 0

		        ProjectM.WallpaperStyleBlob value = .Value

		        if ( > local12)

		            ProjectM.WallpaperStyleBlob value2 = .Value

		            ProjectM.WallpaperStyleData item = value2.Item

		            [instruction error - managed method being called is null]
		            local12 += 1

		            ProjectM.WallpaperStyleBlob value3 = .Value
		        endif
                
		        ulong local19 = 0
		        return local19

		        T value4 = .Value

		        ProjectM.WallpaperStyleData item2 = value4.Item

		        if (local7 == 1)
                    goto INSN_184A51B1B
                endif

		        if (local7 == 2)
                    goto INSN_184A51AF0
                endif

		        if (local7 == 4)
                    goto INSN_184A51AC4
                endif

		        System.String string = System.String.Format("Non-expected IndexesPerStyle count: {0}", local23) //(String format, Object arg0)

		        UnityEngine.Debug.LogWarning(string) //(Object message)

		        INSN_184A51AC4:

		        System.Boolean boolean3 = .HasComponent<ProjectM.Wallpaper_FourSplits>()

		        if (boolean3 != False)

		            if (boolean3 <= True)
                        goto INSN_184A51B49
                    endif

		            INSN_184A51AF0:

		            System.Boolean boolean4 = .HasComponent<ProjectM.Wallpaper_TwoSplits>()

		            if (boolean4 != False)

		                if (targetOrientation != constant67)

		                    INSN_184A51B1B:

		                    System.Boolean boolean5 = .HasComponent<ProjectM.Wallpaper_NotSplit>()

		                    if (boolean5 != False)
		                        System.Boolean local30 = targetOrientation == constant72

		                        if (local30 != False)
		                        endif
                                

		                        System.Byte currentMeshVariationIndex = ProjectM.WallpaperUtility.GetCurrentMeshVariationIndex()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	static System.Boolean ValidateCorrectWallpaperTypeAndOrientation(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity tileModelEntity, ProjectM.WallpaperOrientation targetOrientation, ProjectM.ObjectSplits splitsPerStyle)

		if (splitsPerStyle != constant9)

		    if (splitsPerStyle != constant10)

		        if (splitsPerStyle != constant11)

		            System.String string = System.String.Format("Non-expected IndexesPerStyle count: {0}", "Non-expected IndexesPerStyle count: {0}") //(String format, Object arg0)

		            UnityEngine.Debug.LogWarning(string) //(Object message)
		            ulong local7 = 0
		            return local7
		        endif
                

		        System.Boolean boolean = .HasComponent<ProjectM.Wallpaper_FourSplits>(tileModelEntity) //(Entity entity)

		        if (boolean != False)

		            if (boolean <= True)
                        goto INSN_184A514DA
                    endif
		            System.Boolean local9 = targetOrientation == constant26
		            return local9
		        endif
                

		        System.Boolean boolean2 = .HasComponent<ProjectM.Wallpaper_TwoSplits>(tileModelEntity) //(Entity entity)

		        if (boolean2 != False)

		            if (targetOrientation == constant32)

		                INSN_184A514DA:
		                return True
		            endif
                    
		            System.Boolean local11 = targetOrientation == constant36
		            return local11
		        endif
                

		        System.Boolean boolean3 = .HasComponent<ProjectM.Wallpaper_NotSplit>(tileModelEntity) //(Entity entity)

		        if (boolean3 != False)
		            System.Boolean local13 = targetOrientation == constant43
		            return local13



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	static System.Boolean VerifyCanBuildTileModels(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity character)

		System.Boolean boolean = .HasComponent<ProjectM.CastleBuilding.CanBuildTileModels>(character) //(Entity entity)
		System.Boolean local3 = boolean != False
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	static System.Boolean VerifyCorrectOwnership(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity tileModelEntity, Unity.Entities.Entity character)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 4 = 4
		System.Int32 3 = 3

		..ctor(4, 3) //(Int32 initialCapacity, Allocator allocator)

		ProjectM.TeamCheckerMain teamCheckerMain = ProjectM.TeamCheckerMain.Create()
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = teamCheckerMain._TeamsChecked

		System.Boolean boolean = .HasComponent<ProjectM.Team>(tileModelEntity) //(Entity entity)

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent<ProjectM.Team>(character) //(Entity entity)

		    if (boolean2 != False)

		        ProjectM.Team componentData = .GetComponentData<ProjectM.Team>()
		          = componentData.

		        ProjectM.Team componentData2 = .GetComponentData<ProjectM.Team>()
		          = componentData2.

		        System.Boolean isEnemies = .IsEnemies()

		        if (isEnemies == False)
                    goto INSN_184A51F27
                endif
		    endif
            
		    ulong local17 = 0
		else

		    System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.ControlledBy>(entityManager, character, local4) //(EntityManager entityManager, Entity entity, T& component)

		    if (boolean3 != False)

		        System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.CastleBuilding.CastleHeartConnection>(entityManager, tileModelEntity, local3) //(EntityManager entityManager, Entity entity, T& component)

		        if (boolean4 != False)

		            Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		            System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.UserOwner>(entityManager, syncedEntityOrNull, local3) //(EntityManager entityManager, Entity entity, T& component)

		            if (boolean5 != False)

		                [instruction error - managed method being called is null]

		                if (boolean5 != False)

		                    System.Boolean boolean6 = EntityManagerExtensions.TryGetBuffer<ProjectM.AllyPermission>()

		                    if (boolean6 != False)

		                        System.Int32 length = .Length

		                        if (local4 < length)

		                            T item = .Item

		                            Unity.Entities.Entity syncedEntityOrNull2 = .GetSyncedEntityOrNull()

		                            [instruction error - managed method being called is null]

		                            if (syncedEntityOrNull2 == 0)
		                                local4 += 1
		                            endif
                                    

		                            if (local3 != 2)
                                        goto INSN_184A52050
                                    endif
		                        endif
                                
		                        ulong local31 = 0
		                    else
		                    else
		                        ulong local35 = 0
		                    endif
                            

		                    .Dispose()

		                    if (entityManager != 0)
                                goto INSN_184A520BD
                            endif
		                    return local35

		                    INSN_184A520BD:



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	static System.Boolean VerifyCorrectTeam(Unity.Entities.EntityManager entityManager, ProjectM.TeamCheckerMain teamChecker, Unity.Entities.Entity tileModelEntity, Unity.Entities.Entity character)

		System.Boolean boolean = .HasComponent<ProjectM.Team>(tileModelEntity) //(Entity entity)

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent<ProjectM.Team>(character) //(Entity entity)

		    if (boolean2 != False)

		        ProjectM.Team componentData = .GetComponentData<ProjectM.Team>()
		          = componentData.

		        ProjectM.Team componentData2 = .GetComponentData<ProjectM.Team>()
		          = componentData2.

		        System.Boolean isEnemies = teamChecker.IsEnemies()

		        if (isEnemies == False)
                    goto INSN_184A521FB
                endif
		    endif
            
		else
		endif
        
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	static System.Boolean VerifyIfNoOneIsEditing(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity tileModelEntity)
		ulong local2 = 0

		ProjectM.EditableTileModel componentData = .GetComponentData<ProjectM.EditableTileModel>()
		ProjectM.PrefabGUID dismantleAbility = componentData.DismantleAbility
		System.Boolean canRepair = componentData.CanRepair

		System.Boolean boolean = .TryGetSyncedEntity(local2) //(Entity& entity)

		if (boolean != False)
		    ulong local9 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean == False)
		        return True
		    endif
            
		    ulong local11 = 0
		    return local11



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	static System.Boolean VerifyIfNotCurrentlyEditing(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity character)

		ProjectM.CastleBuilding.CurrentTileModelEditing componentData = .GetComponentData<ProjectM.CastleBuilding.CurrentTileModelEditing>(character) //(Entity entity)
		ulong local3 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		System.Boolean local5 = componentData == 0
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	static System.Boolean VerifyIfNotBeingDismantled(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity tileModelEntity)

		ProjectM.EditableTileModel componentData = .GetComponentData<ProjectM.EditableTileModel>()
		System.Boolean local3 = componentData == 0
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	static System.Boolean VerifyIfCanMoveOrRotateAfterBuilt(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity tileModelEntity)

		ProjectM.EditableTileModel componentData = .GetComponentData<ProjectM.EditableTileModel>()

		if (constant6 == 0)

		    if (componentData == 0)
		        return componentData
		    endif
            
		    return True



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	static System.Boolean VerifyCanDismantle(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity tileModelEntity)

		ProjectM.EditableTileModel componentData = .GetComponentData<ProjectM.EditableTileModel>()
		System.Boolean local4 = componentData != 0
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	static System.Boolean VerifyCanRepair(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity tileModelEntity)

		ProjectM.EditableTileModel componentData = .GetComponentData<ProjectM.EditableTileModel>()
		System.Boolean canRepair = componentData.CanRepair
		System.Boolean local4 = canRepair != False
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	static System.Boolean VerifyIfIsCurrentlyEditing(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity tileModelEntity, Unity.Entities.Entity character)
		ulong local3 = 0

		ProjectM.EditableTileModel componentData = .GetComponentData<ProjectM.EditableTileModel>()
		ProjectM.PrefabGUID dismantleAbility = componentData.DismantleAbility
		System.Boolean canRepair = componentData.CanRepair

		System.Boolean boolean = .TryGetSyncedEntity(local3) //(Entity& entity)

		if (boolean != False)

		    [instruction error - managed method being called is null]

		    if (boolean == False)

		        ProjectM.CastleBuilding.CurrentTileModelEditing componentData2 = .GetComponentData<ProjectM.CastleBuilding.CurrentTileModelEditing>(character) //(Entity entity)

		        [instruction error - managed method being called is null]

		        if (componentData2 == 0)
		            return True
		        endif
                
		        ulong local13 = 0
		        return local13



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	static System.Boolean VerifyIfIsCurrentlyEditor(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity tileModelEntity, Unity.Entities.Entity character)
		ulong local3 = 0

		ProjectM.EditableTileModel componentData = .GetComponentData<ProjectM.EditableTileModel>()
		ProjectM.PrefabGUID dismantleAbility = componentData.DismantleAbility
		System.Boolean canRepair = componentData.CanRepair

		System.Boolean boolean = .TryGetSyncedEntity(local3) //(Entity& entity)

		if (boolean != False)

		    [instruction error - managed method being called is null]

		    if (boolean == False)
		        return True
		    endif
            
		    ulong local11 = 0
		    return local11



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	static System.Void ClearEditing(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity tileModelEntity, Unity.Entities.Entity character)

		ProjectM.EditableTileModel componentData = .GetComponentData<ProjectM.EditableTileModel>()
		ulong local4 = 0
		System.Boolean canRepair = componentData.CanRepair
		ProjectM.PrefabGUID dismantleAbility = componentData.DismantleAbility

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		  = componentData.

		.SetComponentData<ProjectM.EditableTileModel>()

		System.Boolean boolean = .RemoveComponent<ProjectM.IsEditingTileModel>(tileModelEntity) //(Entity entity)

		ProjectM.CastleBuilding.CurrentTileModelEditing componentData2 = .GetComponentData<ProjectM.CastleBuilding.CurrentTileModelEditing>(character) //(Entity entity)
		ulong local12 = 0

		[instruction error - managed method being called is null]

		.SetComponentData<ProjectM.CastleBuilding.CurrentTileModelEditing>(character, componentData2) //(Entity entity, T componentData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	static Unity.Transforms.Translation GetSnappedTranslation(Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> getTileData, Unity.Physics.CollisionWorld collisionWorld, Unity.Entities.Entity tileModelPrefab, Unity.Transforms.Translation translation, System.Single rotation)
		Unity.Physics.Broadphase broadphase = collisionWorld.Broadphase

		Unity.Mathematics.float3 snappedPosition = ProjectM.Tiles.TileUtility.GetSnappedPosition()
		System.Single single = snappedPosition.z
		getTileData.m_TypeIndex = single
		return getTileData



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	static System.Void .cctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTileModelSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServerTime>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ServerTime_20 = constant12
		return
		throw new System.NullReferenceException()


