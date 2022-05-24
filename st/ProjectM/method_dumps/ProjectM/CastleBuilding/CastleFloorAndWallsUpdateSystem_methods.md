Type: CastleFloorAndWallsUpdateSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		System.Boolean isServerWorld = ProjectM.WorldUtility.IsServerWorld(world) //(World world)
		this._IsServer = isServerWorld

		Unity.Entities.World world2 = base.World

		ProjectM.Tiles.TileModelSpatialLookupMap existingSystem = world2.GetExistingSystem<ProjectM.Tiles.TileModelSpatialLookupMap>()
		this._TileModelSpatialLookupMap = existingSystem
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()
		local8[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityAddUpdateRemoveEventSystem`2/AddedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()
		local8[1] = componentType2

		[instruction error - managed method being called is null]
		this._AddedFloorsQuery = constant25
		Unity.Entities.ComponentType[] local12 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()
		local12[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()
		local12[1] = componentType4

		[instruction error - managed method being called is null]
		this._MovedFloorsQuery = constant34
		Unity.Entities.ComponentType[] local16 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()
		local16[0] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()
		local16[1] = componentType6

		[instruction error - managed method being called is null]
		this._RemovedFloorsQuery = constant43
		Unity.Entities.ComponentType[] local20 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>>()
		local20[0] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityAddUpdateRemoveEventSystem`2/AddedEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>>()
		local20[1] = componentType8

		[instruction error - managed method being called is null]
		this._AddedWallsQuery = constant52
		Unity.Entities.ComponentType[] local24 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>>()
		local24[0] = componentType9

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>>()
		local24[1] = componentType10

		[instruction error - managed method being called is null]
		this._MovedWallsQuery = constant61
		Unity.Entities.ComponentType[] local28 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>>()
		local28[0] = componentType11

		Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>>()
		local28[1] = componentType12

		[instruction error - managed method being called is null]
		this._RemovedWallsQuery = constant70
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem
	System.Void OnUpdate()
		ProjectM.Tiles.TileModelSpatialLookupMap _TileModelSpatialLookupMap = this._TileModelSpatialLookupMap
		ulong local2 = 0

		ProjectM.Tiles.SpatialLookupParams lookupParamsAndComplete = .GetLookupParamsAndComplete(_TileModelSpatialLookupMap) //(ComponentSystemBase system)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleFloor>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleWall> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleWall>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.TilePosition>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.TileData>()
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)

		Unity.Entities.EntityTypeHandle entityTypeHandle = base.GetEntityTypeHandle()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> componentTypeHandle = .GetComponentTypeHandle<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> componentTypeHandle2 = .GetComponentTypeHandle<ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()
		Unity.Entities.EntityQuery _RemovedFloorsQuery = this._RemovedFloorsQuery

		Unity.Jobs.JobHandle dependency = .Dependency

		Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem/HandleRemovedFloorEventsJob>()

		base.set_Dependency()

		Unity.Entities.EntityTypeHandle entityTypeHandle2 = base.GetEntityTypeHandle()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> componentTypeHandle3 = .GetComponentTypeHandle<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> componentTypeHandle4 = .GetComponentTypeHandle<ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()
		Unity.Entities.EntityQuery _MovedFloorsQuery = this._MovedFloorsQuery

		Unity.Jobs.JobHandle dependency2 = .Dependency
		  = dependency2.
		  = dependency2.
		  = dependency2.
		  = dependency2.
		  = dependency2.
		  = dependency2.
		  = dependency2.

		if (_TileModelSpatialLookupMap == 0)

		    Unity.Jobs.JobHandle jobHandle2 = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem/HandleMovedFloorEventsJob>()

		    base.set_Dependency()

		    Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> componentTypeHandle5 = .GetComponentTypeHandle<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()

		    Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/AddedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> componentTypeHandle6 = .GetComponentTypeHandle<ProjectM.EntityAddUpdateRemoveEventSystem`2/AddedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()
		    Unity.Entities.EntityQuery _AddedFloorsQuery = this._AddedFloorsQuery

		    Unity.Jobs.JobHandle dependency3 = .Dependency
		      = dependency3.
		      = dependency3.
		      = dependency3.
		      = dependency3.
		      = dependency3.
		      = dependency3.
		      = dependency3.
		      = dependency3.
		      = dependency3.
		      = dependency3.
		      = dependency3.
		      = dependency3.
		      = dependency3.
		      = dependency3.

		    Unity.Jobs.JobHandle jobHandle3 = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem/HandleAddedFloorEventsJob>()

		    base.set_Dependency()

		    Unity.Entities.EntityTypeHandle entityTypeHandle3 = base.GetEntityTypeHandle()

		    Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>> componentTypeHandle7 = .GetComponentTypeHandle<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>>()

		    Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>> componentTypeHandle8 = .GetComponentTypeHandle<ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>>()
		    Unity.Entities.EntityQuery _RemovedWallsQuery = this._RemovedWallsQuery

		    Unity.Jobs.JobHandle dependency4 = .Dependency

		    Unity.Jobs.JobHandle jobHandle4 = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem/HandleRemovedWallEventsJob>()

		    base.set_Dependency()

		    Unity.Entities.EntityTypeHandle entityTypeHandle4 = base.GetEntityTypeHandle()

		    Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>> componentTypeHandle9 = .GetComponentTypeHandle<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>>()

		    Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>> componentTypeHandle10 = .GetComponentTypeHandle<ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>>()
		    Unity.Entities.EntityQuery _MovedWallsQuery = this._MovedWallsQuery

		    Unity.Jobs.JobHandle dependency5 = .Dependency
		      = dependency5.
		    this._IsServer = constant107
		      = dependency5.
		    this._IsServer = 
		      = dependency5.
		    this._IsServer = constant107
		      = dependency5.
		    this._IsServer = 
		      = dependency5.
		    this._IsServer = constant107
		      = dependency5.
		    this._IsServer = 
		      = dependency5.
		    this._IsServer = constant107
		    this._IsServer = 

		    if (_TileModelSpatialLookupMap != 0)
                goto INSN_1849A9920
            endif
		    this._IsServer = constant108

		    Unity.Jobs.JobHandle jobHandle5 = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem/HandleMovedWallEventsJob>()

		    base.set_Dependency()

		    Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>> componentTypeHandle11 = .GetComponentTypeHandle<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>>()

		    Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/AddedEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>> componentTypeHandle12 = .GetComponentTypeHandle<ProjectM.EntityAddUpdateRemoveEventSystem`2/AddedEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>>()
		    Unity.Entities.EntityQuery _AddedWallsQuery = this._AddedWallsQuery

		    Unity.Jobs.JobHandle dependency6 = .Dependency
		      = dependency6.
		      = dependency6.
		      = dependency6.
		      = dependency6.
		      = dependency6.
		      = dependency6.
		      = dependency6.
		      = dependency6.
		      = dependency6.
		      = dependency6.
		      = dependency6.
		      = dependency6.
		      = dependency6.
		      = dependency6.

		    Unity.Jobs.JobHandle jobHandle6 = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem/HandleAddedWallEventsJob>()

		    base.set_Dependency()

		    Unity.Jobs.JobHandle dependency7 = .Dependency

		    .Complete()

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    [instruction error - managed method being called is null]

		    .Dispose()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem
	static ProjectM.BoundsMinMax GetBoundsForWalls(ProjectM.TilePosition floorTile, ProjectM.TilePivotSettings floorPivotSettings)
		System.Single single = floorPivotSettings.CustomPivotPoint.y

		Unity.Mathematics.int2 sourceTileRespectPivotRotation = ProjectM.Tiles.TileUtility.GetSourceTileRespectPivotRotation()
		ulong local5 = 0
		local7 += 1
		ulong local10 = 0
		floorTile.Tile = local10
		floorTile.TileRotation = local10

		[instruction error - managed method being called is null]
		return floorTile



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem
	static System.Boolean TryGetWall(ProjectM.TilePosition floorTilePosition, ProjectM.TilePivotSettings floorTilePivot, Unity.Entities.Entity potentialWall, Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleWall> getCastleWall, Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> getTilePosition, Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> getTileData, ProjectM.CastleBuilding.CardinalDirection& cardinalDirection)
		ulong local7 = 0

		System.Boolean boolean = getCastleWall.HasComponent(potentialWall) //(Entity entity)

		if (boolean != False)

		    Unity.Mathematics.int2 sourceTileRespectPivotRotation = ProjectM.Tiles.TileUtility.GetSourceTileRespectPivotRotation()

		    ProjectM.CastleBuilding.CastleWall item = getCastleWall.Item

		    ProjectM.TileData item2 = getCastleWall.Item

		    ProjectM.TileBlob value = getCastleWall.Value

		    Unity.Mathematics.int2 sourceTileRespectPivotRotation2 = ProjectM.Tiles.TileUtility.GetSourceTileRespectPivotRotation()
		    System.Int32 local20 = sourceTileRespectPivotRotation.x
		    local20 -= sourceTileRespectPivotRotation2
		    sourceTileRespectPivotRotation -= sourceTileRespectPivotRotation2

		    if (local20 == 5)

		        if (sourceTileRespectPivotRotation2 == getCastleWall)
		        else

		            if (local20 == -5)

		                if (sourceTileRespectPivotRotation2 == getCastleWall)
		                else

		                    if (local20 == 0)

		                        if (sourceTileRespectPivotRotation2 == getCastleWall)
		                            sourceTileRespectPivotRotation2.x = local7
		                        else

		                            if (local20 == 0)

		                                if (sourceTileRespectPivotRotation2 == getCastleWall)
		                                else
		                                    boolean.m_value = local7
		                                    ulong local25 = 0
		                                endif
                                        
		                                return local25



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem
	static System.Boolean TryGetFloorForWall(ProjectM.TilePosition wallTilePosition, ProjectM.TilePivotSettings wallPivotSettings, Unity.Entities.Entity potentialFloor, Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> getCastleFloor, Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> getTilePosition, Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> getTileData, ProjectM.CastleBuilding.CardinalDirection& cardinalDirection)
		ulong local7 = 0

		System.Boolean boolean = getCastleFloor.HasComponent(potentialFloor) //(Entity entity)

		if (boolean != False)

		    ProjectM.CastleBuilding.CastleFloor item = getCastleFloor.Item

		    ProjectM.TileData item2 = getCastleFloor.Item

		    ProjectM.TileBlob value = getCastleFloor.Value

		    Unity.Mathematics.int2 sourceTileRespectPivotRotation = ProjectM.Tiles.TileUtility.GetSourceTileRespectPivotRotation()

		    Unity.Mathematics.int2 sourceTileRespectPivotRotation2 = ProjectM.Tiles.TileUtility.GetSourceTileRespectPivotRotation()
		    System.Int32 local20 = sourceTileRespectPivotRotation2.x
		    local20 -= sourceTileRespectPivotRotation
		    sourceTileRespectPivotRotation2 -= sourceTileRespectPivotRotation

		    if (local20 == 5)

		        if (sourceTileRespectPivotRotation2 == getCastleFloor)
		            ProjectM.Tiles.TileRotation tileRotation = wallTilePosition.TileRotation

		            if (tileRotation != constant13)

		                if (tileRotation != constant14)
                            goto INSN_1849A9E82
                        endif
		            endif
                    
		        else

		            if (local20 == -5)

		                if (sourceTileRespectPivotRotation2 == getCastleFloor)
		                    ProjectM.Tiles.TileRotation tileRotation2 = wallTilePosition.TileRotation

		                    if (tileRotation2 != constant16)

		                        if (tileRotation2 != constant17)
                                    goto INSN_1849A9E82
                                endif
		                    endif
                            
		                else

		                    if (local20 == 0)

		                        if (sourceTileRespectPivotRotation2 == getCastleFloor)
		                            ProjectM.Tiles.TileRotation tileRotation3 = wallTilePosition.TileRotation

		                            if (tileRotation3 != local7)

		                                if (tileRotation3 != constant19)
                                            goto INSN_1849A9E82
                                        endif
		                            endif
                                    
		                        else

		                            if (local20 == 0)

		                                if (sourceTileRespectPivotRotation2 == getCastleFloor)
		                                    ProjectM.Tiles.TileRotation tileRotation4 = wallTilePosition.TileRotation

		                                    if (tileRotation4 != local7)

		                                        if (tileRotation4 != constant21)
                                                    goto INSN_1849A9E82
                                                endif
		                                    endif
                                            
		                                    tileRotation4.value__ = local7
		                                else
		                                    boolean.m_value = local7
		                                    ulong local29 = 0
		                                endif
                                        
		                                return local29



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem
	static System.Void UpdateNeighbourFloors(Unity.Entities.Entity floor, ProjectM.TilePosition tile, Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> getCastleFloor, Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> getTilePosition, Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> getTileData, ProjectM.Tiles.SpatialLookupParams spatialLookupParams, System.Boolean clearFloorEntities)
		ulong local7 = 0
		ulong local8 = 0

		T local9 = .Item
		  = .
		  = .
		  = .

		ProjectM.TileData local10 = .Item

		ProjectM.TileBlob local11 = .Value
		System.Single local12 = local11.PivotSettings.CustomPivotPoint.y
		ulong local13 = 0

		.ClearFloors()
		ulong local14 = 0

		.ClearWalls()
		ulong local16 = 0
		ProjectM.TilePivotSettings local17 = local11.PivotSettings
		System.Nullable`1<ProjectM.HeightPlacementConfig> local18 = local11.HeightPlacementConfig
		  = local11.
		  = local11.
		ProjectM.Tiles.TileRotation local19 = tile.TileRotation
		Unity.Entities.LookupCache local20 = getTilePosition.m_Cache
		Unity.Entities.LookupCache local21 = getCastleFloor.m_Cache

		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.RoomUtility/NeighbourFloorsResult> local22 = ProjectM.CastleBuilding.RoomUtility.GetNeighbourFloors()

		System.Int32 local24 = .Length

		if (local24 > 0)

		    T local25 = .Item

		    T local26 = .Item
		      = .



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem
	static System.Void UpdateFloorWallsForFloor(Unity.Entities.Entity floor, ProjectM.TilePosition floorTilePosition, Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleWall> getCastleWall, Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> getCastleFloor, Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> getTilePosition, Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> getTileData, ProjectM.Tiles.SpatialLookupParams spatialLookupParams, System.Boolean clearFloorEntities)
		ulong local9 = 0

		ProjectM.TileData item = .Item

		ProjectM.TileBlob value = .Value
		System.Single single = value.PivotSettings.CustomPivotPoint.y
		ProjectM.Tiles.TileRotation tileRotation = floorTilePosition.TileRotation

		Unity.Mathematics.int2 sourceTileRespectPivotRotation = ProjectM.Tiles.TileUtility.GetSourceTileRespectPivotRotation()
		local17 += 1
		ulong local20 = 0

		[instruction error - managed method being called is null]

		Unity.Collections.NativeList`1<Unity.Entities.Entity> entities = ProjectM.Tiles.TileModelSpatialLookupShared.GetEntities()

		T item2 = .Item
		  = .
		  = .
		  = .

		if ( != local9)

		    .ClearFloors()

		    .ClearWalls()
		endif
        

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_1849AA6F6
        endif

		Unity.Entities.Entity item3 = .Item
		  = item3.
		ProjectM.Tiles.TileRotation tileRotation2 = floorTilePosition.TileRotation

		System.Boolean boolean = ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem.TryGetWall()

		if (boolean == False)
            goto INSN_1849AA6D3
        endif

		.SetWall()

		T item4 = .Item
		  = .

		ProjectM.CastleBuilding.CardinalDirection cardinalDirection = ProjectM.CastleBuilding.CardinalDirectionExtensions.Mirror()

		if (cardinalDirection == 0)
            goto INSN_1849AA4C3
        endif

		if (cardinalDirection == 0)
            goto INSN_1849AA4BD
        endif

		if (cardinalDirection == 0)
            goto INSN_1849AA4B7
        endif

		if (cardinalDirection == 1)
            goto INSN_1849AA4B1
        endif
		ulong local37 = 0

		[instruction error - managed method being called is null]

		INSN_1849AA4B1:

		INSN_1849AA4B7:

		INSN_1849AA4BD:

		INSN_1849AA4C3:
		ulong local38 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (cardinalDirection == 0)
            goto INSN_1849AA665
        endif

		[instruction error - managed method being called is null]

		if (cardinalDirection == 0)
            goto INSN_1849AA665
        endif
		System.Int64 local41 = 4
		System.Object[] local42 = new System.Object[4]
		local42[0] = local43
		local42[1] = floor
		local42[2] = floor
		local42[3] = floor
		ulong local44 = 0

		System.String string = System.String.Format("CastleFloor missmatch! CastleWall's floor of a new/moved floor {0},{1} was already set to another floor {2},{3} in UpdateFloorWalls!", local42) //(String format, Object[] args)

		UnityEngine.Debug.LogWarning(string) //(Object message)

		INSN_1849AA665:

		ProjectM.CastleBuilding.CardinalDirection cardinalDirection2 = ProjectM.CastleBuilding.CardinalDirectionExtensions.Mirror()

		if (cardinalDirection2 == 0)
            goto INSN_1849AA694
        endif

		if (cardinalDirection2 == 0)
            goto INSN_1849AA68E
        endif

		if (cardinalDirection2 == 0)
            goto INSN_1849AA688
        endif

		if (cardinalDirection2 != 1)
            goto INSN_1849AA698
        endif

		INSN_1849AA688:

		INSN_1849AA68E:

		INSN_1849AA694:

		INSN_1849AA698:

		local42.set_Item(item3, local44) //(Entity entity, T value)

		INSN_1849AA6D3:
		local9 += 1

		System.Int32 length2 = local42.Length

		INSN_1849AA6F6:

		item3.set_Item(floor, local44) //(Entity entity, T value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem
	static System.Void UpdateFloorWallsForWall(Unity.Entities.Entity wall, ProjectM.TilePosition wallTilePosition, ProjectM.TilePivotSettings wallPivotSettings, Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleWall> getCastleWall, Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> getCastleFloor, Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> getTilePosition, Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> getTileData, ProjectM.Tiles.SpatialLookupParams spatialLookupParams)
		System.Single single = wallPivotSettings.CustomPivotPoint.y
		ProjectM.Tiles.TileRotation tileRotation = wallTilePosition.TileRotation

		Unity.Mathematics.int2 sourceTileRespectPivotRotation = ProjectM.Tiles.TileUtility.GetSourceTileRespectPivotRotation()
		local15 += 1
		ulong local19 = 0

		[instruction error - managed method being called is null]

		Unity.Collections.NativeList`1<Unity.Entities.Entity> entities = ProjectM.Tiles.TileModelSpatialLookupShared.GetEntities()

		T item = .Item
		ulong local25 = 0

		[instruction error - managed method being called is null]
		ulong local26 = 0

		[instruction error - managed method being called is null]
		ulong local27 = 0

		[instruction error - managed method being called is null]
		ulong local28 = 0

		[instruction error - managed method being called is null]
		ulong local29 = 0

		System.Int32 length = local28.Length

		if (length > 0)

		    Unity.Entities.Entity item2 = local28.Item
		      = item2.
		      = item2.
		    ProjectM.Tiles.TileRotation tileRotation2 = wallTilePosition.TileRotation

		    System.Boolean boolean = ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem.TryGetFloorForWall()

		    if (boolean != False)

		        T item3 = .Item
		          = .
		          = .
		          = .

		        Unity.Entities.Entity wall = .GetWall(local29) //(CardinalDirection direction)
		        ulong local39 = 0

		        [instruction error - managed method being called is null]
		        ulong local40 = 0

		        [instruction error - managed method being called is null]

		        if (wall != 0)

		            [instruction error - managed method being called is null]

		            if (wall != 0)
		                System.Int64 local42 = 4
		                System.Object[] local43 = new System.Object[4]
		                local43[0] = local43
		                local43[1] = wall
		                local43[2] = wall
		                local43[3] = wall

		                System.String string = System.String.Format("CastleWall.Floor missmatch! Floors's wall of a new/moved wall {0},{1} was already set to another wall {2},{3} in UpdateFloorWallsForWall!", local43) //(String format, Object[] args)

		                UnityEngine.Debug.LogWarning(string) //(Object message)
		            endif
                    

		            wall.SetWall(wall, local40) //(Entity tileModel, CardinalDirection direction)

		            wall.set_Item(item2, local40) //(Entity entity, T value)

		            ProjectM.CastleBuilding.CardinalDirection cardinalDirection = ProjectM.CastleBuilding.CardinalDirectionExtensions.Mirror()

		            if (cardinalDirection == 0)
                        goto INSN_1849AAD49
                    endif

		            if (cardinalDirection == 0)
                        goto INSN_1849AAD43
                    endif

		            if (cardinalDirection == 0)
                        goto INSN_1849AAD3D
                    endif

		            if (cardinalDirection != 1)
                        goto INSN_1849AAD4D
                    endif

		            INSN_1849AAD3D:

		            INSN_1849AAD43:

		            INSN_1849AAD49:
		        endif
                
		        local29 += 1

		        System.Int32 length2 = .Length
		    endif
            

		    getCastleWall.set_Item()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem
	static System.Void CleanupNeighbourFloorsForFloor(Unity.Entities.Entity floor, Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> getCastleFloor)
		ulong local2 = 0

		System.Boolean boolean = getCastleFloor.HasComponent(floor) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		    ulong local5 = 0
		      = .
		      = .
		      = .

		    Unity.Entities.Entity neighbourFloor = .GetNeighbourFloor(local5) //(CardinalDirection direction)

		    System.Boolean boolean2 = getCastleFloor.HasComponent(neighbourFloor) //(Entity entity)

		    if (boolean2 != False)

		        ProjectM.CastleBuilding.CastleFloor item2 = getCastleFloor.Item
		        Unity.Entities.Entity neighbourFloorEast = item2.NeighbourFloorEast
		        Unity.Entities.Entity neighbourFloorWest = item2.NeighbourFloorWest
		        Unity.Entities.Entity wallEast = item2.WallEast

		        ProjectM.CastleBuilding.CardinalDirection cardinalDirection = ProjectM.CastleBuilding.CardinalDirectionExtensions.Mirror(local5) //(CardinalDirection direction)
		        System.Int32 local17 = cardinalDirection.value__
		        System.Int32 local18 = cardinalDirection.value__

		        Unity.Entities.Entity neighbourFloor2 = .GetNeighbourFloor()

		        [instruction error - managed method being called is null]

		        if (neighbourFloor2 == 0)
		            ulong local21 = 0

		            [instruction error - managed method being called is null]

		            .SetNeighbourFloor()

		            getCastleFloor.set_Item()
		        else

		            UnityEngine.Debug.LogWarning("CastleFloor missmatch! ActualFloor of it's neighbour was not equal to this floor in RemoveFloorFromItsNeighbours!") //(Object message)
		        endif
                
		        local5 += 1
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem
	static System.Void CleanupWallsForFloor(Unity.Entities.Entity floor, Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> getCastleFloor, Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleWall> getCastleWall)

		System.Boolean boolean = getCastleFloor.HasComponent(floor) //(Entity entity)

		if (boolean != False)

		    ProjectM.CastleBuilding.CastleFloor item = getCastleFloor.Item
		    ulong local5 = 0
		    Unity.Entities.Entity neighbourFloorEast = item.NeighbourFloorEast

		    Unity.Entities.Entity wall = .GetWall(local5) //(CardinalDirection direction)

		    System.Boolean boolean2 = getCastleWall.HasComponent(wall) //(Entity entity)

		    if (boolean2 != False)

		        ProjectM.CastleBuilding.CastleWall item2 = getCastleWall.Item
		        Unity.Entities.Entity floorSouth = item2.FloorSouth

		        ProjectM.CastleBuilding.CardinalDirection cardinalDirection = ProjectM.CastleBuilding.CardinalDirectionExtensions.Mirror(local5) //(CardinalDirection direction)

		        if (cardinalDirection != 0)

		            if (cardinalDirection != 0)

		                if (cardinalDirection != 0)

		                    if (cardinalDirection != 1)
		                        ulong local18 = 0

		                        [instruction error - managed method being called is null]
		                    else
		                    else
		                    else
		                    else
		                    endif
                            

		                    [instruction error - managed method being called is null]

		                    if (local16 != 0)
                                goto INSN_1849A8AB4
                            endif
		                    ulong local20 = 0

		                    [instruction error - managed method being called is null]

		                    ProjectM.CastleBuilding.CardinalDirection cardinalDirection2 = ProjectM.CastleBuilding.CardinalDirectionExtensions.Mirror(local5) //(CardinalDirection direction)

		                    if (cardinalDirection2 == 0)
                                goto INSN_1849A8A82
                            endif

		                    if (cardinalDirection2 == 0)
                                goto INSN_1849A8A7B
                            endif

		                    if (cardinalDirection2 == 0)
                                goto INSN_1849A8A74
                            endif

		                    if (cardinalDirection2 != 1)
                                goto INSN_1849A8A87
                            endif

		                    INSN_1849A8A74:

		                    INSN_1849A8A7B:

		                    INSN_1849A8A82:

		                    INSN_1849A8A87:

		                    getCastleWall.set_Item()

		                    INSN_1849A8AB4:

		                    UnityEngine.Debug.LogWarning("CastleFloor missmatch! ActualFloor of wall was not equal to this floor in RemoveFloorFromItsWalls!") //(Object message)
		                endif
                        
		                local5 += 1
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem
	static System.Void CleanupFloorsForWall(Unity.Entities.Entity wall, Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> getCastleFloor, Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleWall> getCastleWall)
		ulong local3 = 0

		System.Boolean boolean = getCastleWall.HasComponent(wall) //(Entity entity)

		if (boolean != False)

		    ProjectM.CastleBuilding.CastleWall item = getCastleWall.Item
		    ulong local6 = 0

		    if (local6 != 0)

		        if (local6 != 0)

		            if (local6 != 0)

		                if (local6 != 1)
		                    ulong local9 = 0

		                    [instruction error - managed method being called is null]
		                else
		                else
		                else
		                else
		                endif
                        

		                System.Boolean boolean2 = getCastleWall.HasComponent()

		                if (boolean2 == False)
                            goto INSN_1849A85F4
                        endif

		                ProjectM.CastleBuilding.CastleWall item2 = getCastleWall.Item
		                Unity.Entities.Entity floorSouth = item2.FloorSouth
		                  = item2.
		                  = item2.

		                ProjectM.CastleBuilding.CardinalDirection cardinalDirection = ProjectM.CastleBuilding.CardinalDirectionExtensions.Mirror(local6) //(CardinalDirection direction)
		                System.Int32 local18 = cardinalDirection.value__

		                Unity.Entities.Entity wall = .GetWall()

		                [instruction error - managed method being called is null]

		                if (wall != 0)
                            goto INSN_1849A85F4
                        endif
		                ulong local21 = 0

		                [instruction error - managed method being called is null]

		                ProjectM.CastleBuilding.CardinalDirection cardinalDirection2 = ProjectM.CastleBuilding.CardinalDirectionExtensions.Mirror(local21) //(CardinalDirection direction)
		                System.Int32 local25 = cardinalDirection2.value__

		                .SetWall()

		                .set_Item()

		                INSN_1849A85F4:
		                wall += 1
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


