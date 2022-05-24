Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PlayCommandsSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.InputCommandDataProxy& inputCommandDataProxy, Unity.Entities.DynamicBuffer`1<ProjectM.Network.InputCommandBufferElement>& inputCommandBuffer, ProjectM.Controller& controller)
		ulong local5 = 0
		ulong local6 = 0
		ulong local7 = 0
		System.Int64 local8 = 304
		ulong local9 = 0
		System.Int32 96 = 96
		ulong local10 = 0
		System.Int32 108 = 108
		ulong local11 = 0
		ulong local12 = 0

		System.Boolean local13 = .TryGetSyncedEntity(local6) //(Entity& entity)

		if (local13 != False)

		    System.Boolean local14 = .HasComponent(local6) //(Entity entity)

		    if (local14 != False)

		        ProjectM.IsSpellControlled local15 = .Item
		        ulong local16 = 0
		        ProjectM.ModifiableBool local17 = local15.Value

		        System.Boolean local18 = ProjectM.ModifiableBool.op_Implicit(local17) //(ModifiableBool e)

		        if (local18 != False)
                    goto INSN_1848BFBCD
                endif
		    endif
            
		    ulong local19 = 0

		    System.Boolean local20 = inputCommandDataProxy.TryGetSyncedEntity(local6) //(Entity& entity)

		    if (local20 == False)
                goto INSN_1848BFBCD
            endif

		    T local21 = inputCommandDataProxy.Item
		      = .
		      = .

		    T local22 = inputCommandDataProxy.Item
		      = .
		      = .
		      = .
		      = .
		      = .

		    ProjectM.Network.ClientNetworkSnapshotState local23 = .Item
		    System.Int32 local24 = local23.LastFrameReceived

		    System.Boolean local26 = .HasComponent(local6) //(Entity entity)

		    System.Boolean local27 = .HasComponent(local6) //(Entity entity)

		    System.Boolean local28 = .HasComponent(local6) //(Entity entity)

		    System.Boolean local29 = .HasComponent(local6) //(Entity entity)

		    System.Boolean local30 = .HasComponent(local6) //(Entity entity)

		    System.Boolean local31 = .HasComponent(local6) //(Entity entity)

		    System.Boolean local32 = .HasComponent(local6) //(Entity entity)
		    ulong local33 = 0
		    System.Int32 100 = 100

		    System.Boolean local34 = .HasComponent(local6) //(Entity entity)

		    if (local34 != False)
                goto INSN_1848BEDEE
            endif

		    INSN_1848BEDEE:

		    ProjectM.IsSpellControlled local35 = .Item
		    ulong local36 = 0
		    ProjectM.ModifiableBool local37 = local35.Value

		    System.Boolean local38 = ProjectM.ModifiableBool.op_Implicit(local37) //(ModifiableBool e)
		    System.Boolean local39 = local24 == constant74

		    if (local39 == False)
                goto INSN_1848BEEBC
            endif

		    if (local38 != False)
                goto INSN_1848BEEBC
            endif

		    if ( == local6)
                goto INSN_1848BEF9C
            endif

		    T local40 = local37.Item
		      = .
		      = .

		    INSN_1848BEEBC:

		    if ( == local6)
                goto INSN_1848BEEF1
            endif

		    T local41 = .Item
		      = .

		    INSN_1848BEEF1:

		    if ( == local6)
                goto INSN_1848BEF28
            endif

		    T local42 = .Item
		      = .

		    INSN_1848BEF28:

		    if ( == local6)
                goto INSN_1848BEF61
            endif

		    T local43 = .Item
		      = .

		    INSN_1848BEF61:

		    if ( == local6)
                goto INSN_1848BEE6A
            endif

		    T local44 = .Item

		    INSN_1848BEF9C:
		    Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights> local45 = this.getGameplayHeights
		      = this.
		    Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local46 = this.getTileCollision
		      = this.
		    ProjectM.Terrain.TerrainChunkLookup local47 = this.terrainChunks
		    ProjectM.Tiles.TileMapCollisionMath/TilePolygons local48 = this.tilePolygons
		    Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local49 = this.tilePolygons.TriangleTopLeft
		    Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local50 = this.tilePolygons.TriangleTopRight
		    Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local51 = this.tilePolygons.TriangleBottomLeft
		    Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local52 = this.tilePolygons.TriangleBottomRight

		    ProjectM.Tiles.TileMapCollisionMath/MapData local53 = ProjectM.Tiles.TileCollisionHelper.CreateMapData()
		    Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local54 = local53._GetTileCollision
		      = local53.



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PlayCommandsSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Network.PlayCommandsSystem_Client/<>c__DisplayClass11_0& displayClass)
		ProjectM.Tiles.TileMapCollisionMath/TilePolygons tilePolygons = displayClass.tilePolygons
		System.Int32 currentFrame = displayClass.currentFrame
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleTopLeft = displayClass.tilePolygons.TriangleTopLeft
		this.currentFrame = currentFrame
		this.tilePolygons = tilePolygons
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleTopRight = displayClass.tilePolygons.TriangleTopRight
		this.tilePolygons.TriangleTopLeft = triangleTopLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleBottomLeft = displayClass.tilePolygons.TriangleBottomLeft
		this.tilePolygons.TriangleTopRight = triangleTopRight
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleBottomRight = displayClass.tilePolygons.TriangleBottomRight
		this.tilePolygons.TriangleBottomLeft = triangleBottomLeft
		  = displayClass.
		this.tilePolygons.TriangleBottomRight = triangleBottomRight
		ProjectM.Terrain.TerrainChunkLookup terrainChunks = displayClass.terrainChunks
		this.terrainChunks = terrainChunks
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> getTileCollision = displayClass.getTileCollision
		this.getTileCollision = getTileCollision
		this. = triangleBottomLeft
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights> getGameplayHeights = displayClass.getGameplayHeights
		this.getGameplayHeights = getGameplayHeights
		this. = triangleBottomLeft
		Unity.Entities.LookupCache m_Cache = displayClass.getMapCollision.m_Cache
		ProjectM.CollisionDetection collisionDetection = displayClass.collisionDetection
		this.collisionDetection = collisionDetection
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.MapCollision> getMapCollision = displayClass.getMapCollision
		this.getMapCollision = getMapCollision
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CollisionRadius> getCollisionRadius = displayClass.getCollisionRadius
		this.getMapCollision.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.getCollisionRadius.m_Cache
		this.getCollisionRadius = getCollisionRadius
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.DynamicCollision> getDynamicCollision = displayClass.getDynamicCollision
		this.getCollisionRadius.m_Cache = m_Cache2
		Unity.Entities.LookupCache m_Cache3 = displayClass.getDynamicCollision.m_Cache
		this.getDynamicCollision = getDynamicCollision
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Immaterial> getImmaterial = displayClass.getImmaterial
		this.getDynamicCollision.m_Cache = m_Cache3
		Unity.Entities.LookupCache m_Cache4 = displayClass.getImmaterial.m_Cache
		this.getImmaterial = getImmaterial
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslation = displayClass.getTranslation
		this.getImmaterial.m_Cache = m_Cache4
		Unity.Entities.LookupCache m_Cache5 = displayClass.getTranslation.m_Cache
		this.getTranslation = getTranslation
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> getDead = displayClass.getDead
		this.getTranslation.m_Cache = m_Cache5
		Unity.Entities.LookupCache m_Cache6 = displayClass.getDead.m_Cache
		this.getDead = getDead
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.MoveStopTrigger> getMoveStopTrigger = displayClass.getMoveStopTrigger
		this.getDead.m_Cache = m_Cache6
		Unity.Entities.LookupCache m_Cache7 = displayClass.getMoveStopTrigger.m_Cache
		this.getMoveStopTrigger = getMoveStopTrigger
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityCategory> getEntityCategory = displayClass.getEntityCategory
		this.getMoveStopTrigger.m_Cache = m_Cache7
		Unity.Entities.LookupCache m_Cache8 = displayClass.getEntityCategory.m_Cache
		this.getEntityCategory = getEntityCategory
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PlayerCharacter> getPlayerCharacter = displayClass.getPlayerCharacter
		this.getEntityCategory.m_Cache = m_Cache8
		Unity.Entities.LookupCache m_Cache9 = displayClass.getPlayerCharacter.m_Cache
		this.getPlayerCharacter = getPlayerCharacter
		Unity.Entities.BufferFromEntity`1<ProjectM.Network.TileCollisionHistoryElement> getTileCollisionHistoryBuffer = displayClass.getTileCollisionHistoryBuffer
		this.getPlayerCharacter.m_Cache = m_Cache9
		  = displayClass.
		this.getTileCollisionHistoryBuffer = getTileCollisionHistoryBuffer
		this. = m_Cache9
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.Network.TileGameplayHeightsHistoryElement> getTileGameplayHeightsHistoryBuffer = displayClass.getTileGameplayHeightsHistoryBuffer
		this.getTileGameplayHeightsHistoryBuffer = getTileGameplayHeightsHistoryBuffer
		this. = m_Cache9
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.Network.TileCollisionHistoryMetadataElement> getTileCollisionHistoryMetadataBuffer = displayClass.getTileCollisionHistoryMetadataBuffer
		this.getTileCollisionHistoryMetadataBuffer = getTileCollisionHistoryMetadataBuffer
		this. = m_Cache9
		System.Boolean useTileCollision = displayClass.useTileCollision
		  = displayClass.
		this.useTileCollision = useTileCollision
		System.Boolean useDynamicCollision = displayClass.useDynamicCollision
		Unity.Entities.BufferFromEntity`1<ProjectM.Network.InputCommandStateHistoryBufferElement> getInputCommandStateHistoryBuffer = displayClass.getInputCommandStateHistoryBuffer
		this.useDynamicCollision = useDynamicCollision
		this.getInputCommandStateHistoryBuffer = getInputCommandStateHistoryBuffer
		this. = m_Cache9
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = displayClass.teamChecker._TeamsChecked
		ProjectM.CurveCollection curveCollection = displayClass.curveCollection
		this.curveCollection = curveCollection
		Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit> moveStopHits = displayClass.moveStopHits
		this.moveStopHits = moveStopHits
		Unity.Collections.NativeList`1<ProjectM.CastResult> dynamicCollisionCastResults = displayClass.dynamicCollisionCastResults
		this.dynamicCollisionCastResults = dynamicCollisionCastResults
		ProjectM.TeamCheckerMain teamChecker = displayClass.teamChecker
		this.teamChecker = teamChecker
		this.teamChecker._TeamsChecked = _TeamsChecked
		this.collisionWorld = teamChecker
		this.collisionWorld = _TeamsChecked
		this.collisionWorld = teamChecker
		this.collisionWorld = _TeamsChecked
		this.collisionWorld = teamChecker
		this.collisionWorld = _TeamsChecked
		this.collisionWorld = teamChecker
		this.collisionWorld = teamChecker
		this.collisionWorld = _TeamsChecked
		this.collisionWorld = teamChecker
		this.collisionWorld = _TeamsChecked
		this.collisionWorld = teamChecker
		this.collisionWorld = _TeamsChecked
		this.collisionWorld = teamChecker
		this.collisionWorld = _TeamsChecked
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PlayCommandsSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Network.PlayCommandsSystem_Client/<>c__DisplayClass11_0& displayClass)
		ProjectM.Tiles.TileMapCollisionMath/TilePolygons tilePolygons = this.tilePolygons
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleTopLeft = this.tilePolygons.TriangleTopLeft
		displayClass.currentFrame = constant1
		displayClass.tilePolygons = tilePolygons
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleTopRight = this.tilePolygons.TriangleTopRight
		displayClass.tilePolygons.TriangleTopLeft = triangleTopLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleBottomLeft = this.tilePolygons.TriangleBottomLeft
		displayClass.tilePolygons.TriangleTopRight = triangleTopRight
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleBottomRight = this.tilePolygons.TriangleBottomRight
		displayClass.tilePolygons.TriangleBottomLeft = triangleBottomLeft
		  = this.
		displayClass.tilePolygons.TriangleBottomRight = triangleBottomRight
		ProjectM.Terrain.TerrainChunkLookup terrainChunks = this.terrainChunks
		displayClass.terrainChunks = terrainChunks
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> getTileCollision = this.getTileCollision
		displayClass.getTileCollision = getTileCollision
		displayClass. = triangleBottomLeft
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights> getGameplayHeights = this.getGameplayHeights
		displayClass.getGameplayHeights = getGameplayHeights
		displayClass. = triangleBottomLeft
		Unity.Entities.LookupCache m_Cache = this.getMapCollision.m_Cache
		ProjectM.CollisionDetection collisionDetection = this.collisionDetection
		displayClass.collisionDetection = collisionDetection
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.MapCollision> getMapCollision = this.getMapCollision
		displayClass.getMapCollision = getMapCollision
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CollisionRadius> getCollisionRadius = this.getCollisionRadius
		displayClass.getMapCollision.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = this.getCollisionRadius.m_Cache
		displayClass.getCollisionRadius = getCollisionRadius
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.DynamicCollision> getDynamicCollision = this.getDynamicCollision
		displayClass.getCollisionRadius.m_Cache = m_Cache2
		Unity.Entities.LookupCache m_Cache3 = this.getDynamicCollision.m_Cache
		displayClass.getDynamicCollision = getDynamicCollision
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Immaterial> getImmaterial = this.getImmaterial
		displayClass.getDynamicCollision.m_Cache = m_Cache3
		Unity.Entities.LookupCache m_Cache4 = this.getImmaterial.m_Cache
		displayClass.getImmaterial = getImmaterial
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslation = this.getTranslation
		displayClass.getImmaterial.m_Cache = m_Cache4
		Unity.Entities.LookupCache m_Cache5 = this.getTranslation.m_Cache
		displayClass.getTranslation = getTranslation
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> getDead = this.getDead
		displayClass.getTranslation.m_Cache = m_Cache5
		Unity.Entities.LookupCache m_Cache6 = this.getDead.m_Cache
		displayClass.getDead = getDead
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.MoveStopTrigger> getMoveStopTrigger = this.getMoveStopTrigger
		displayClass.getDead.m_Cache = m_Cache6
		Unity.Entities.LookupCache m_Cache7 = this.getMoveStopTrigger.m_Cache
		displayClass.getMoveStopTrigger = getMoveStopTrigger
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityCategory> getEntityCategory = this.getEntityCategory
		displayClass.getMoveStopTrigger.m_Cache = m_Cache7
		Unity.Entities.LookupCache m_Cache8 = this.getEntityCategory.m_Cache
		displayClass.getEntityCategory = getEntityCategory
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PlayerCharacter> getPlayerCharacter = this.getPlayerCharacter
		displayClass.getEntityCategory.m_Cache = m_Cache8
		Unity.Entities.LookupCache m_Cache9 = this.getPlayerCharacter.m_Cache
		displayClass.getPlayerCharacter = getPlayerCharacter
		Unity.Entities.BufferFromEntity`1<ProjectM.Network.TileCollisionHistoryElement> getTileCollisionHistoryBuffer = this.getTileCollisionHistoryBuffer
		displayClass.getPlayerCharacter.m_Cache = m_Cache9
		  = this.
		displayClass.getTileCollisionHistoryBuffer = getTileCollisionHistoryBuffer
		displayClass. = m_Cache9
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.Network.TileGameplayHeightsHistoryElement> getTileGameplayHeightsHistoryBuffer = this.getTileGameplayHeightsHistoryBuffer
		displayClass.getTileGameplayHeightsHistoryBuffer = getTileGameplayHeightsHistoryBuffer
		displayClass. = m_Cache9
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.Network.TileCollisionHistoryMetadataElement> getTileCollisionHistoryMetadataBuffer = this.getTileCollisionHistoryMetadataBuffer
		displayClass.getTileCollisionHistoryMetadataBuffer = getTileCollisionHistoryMetadataBuffer
		displayClass. = m_Cache9
		System.Boolean useTileCollision = this.useTileCollision
		  = this.
		displayClass.useTileCollision = useTileCollision
		System.Boolean useDynamicCollision = this.useDynamicCollision
		Unity.Entities.BufferFromEntity`1<ProjectM.Network.InputCommandStateHistoryBufferElement> getInputCommandStateHistoryBuffer = this.getInputCommandStateHistoryBuffer
		displayClass.useDynamicCollision = useDynamicCollision
		displayClass.getInputCommandStateHistoryBuffer = getInputCommandStateHistoryBuffer
		displayClass. = m_Cache9
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = this.teamChecker._TeamsChecked
		ProjectM.CurveCollection curveCollection = this.curveCollection
		displayClass.curveCollection = curveCollection
		Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit> moveStopHits = this.moveStopHits
		displayClass.moveStopHits = moveStopHits
		Unity.Collections.NativeList`1<ProjectM.CastResult> dynamicCollisionCastResults = this.dynamicCollisionCastResults
		displayClass.dynamicCollisionCastResults = dynamicCollisionCastResults
		ProjectM.TeamCheckerMain teamChecker = this.teamChecker
		displayClass.teamChecker = teamChecker
		displayClass.teamChecker._TeamsChecked = _TeamsChecked
		displayClass.collisionWorld = teamChecker
		displayClass.collisionWorld = _TeamsChecked
		displayClass.collisionWorld = teamChecker
		displayClass.collisionWorld = _TeamsChecked
		displayClass.collisionWorld = teamChecker
		displayClass.collisionWorld = _TeamsChecked
		displayClass.collisionWorld = teamChecker
		displayClass.collisionWorld = teamChecker
		displayClass.collisionWorld = _TeamsChecked
		displayClass.collisionWorld = teamChecker
		displayClass.collisionWorld = _TeamsChecked
		displayClass.collisionWorld = teamChecker
		displayClass.collisionWorld = _TeamsChecked
		displayClass.collisionWorld = teamChecker
		displayClass.collisionWorld = _TeamsChecked
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PlayCommandsSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Network.PlayCommandsSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.Network.InputCommandBufferElement> runtime_inputCommandBuffer = runtimes.runtime_inputCommandBuffer
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PlayCommandsSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.PlayCommandsSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.InputCommandDataProxy inputCommandDataProxy = .For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.Controller controller = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PlayCommandsSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Network.PlayCommandsSystem_Client componentSystem, ProjectM.Network.PlayCommandsSystem_Client/<>c__DisplayClass11_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(PlayCommandsSystem_Client componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass11_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.IsSpellControlled> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.IsSpellControlled>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_IsSpellControlled_0 = constant21
		this._ComponentDataFromEntity_IsSpellControlled_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.InputCommandData> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Network.InputCommandData>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_InputCommandData_1 = constant25
		this._ComponentDataFromEntity_InputCommandData_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.InputCommandState> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Network.InputCommandState>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_InputCommandState_2 = constant29
		this._ComponentDataFromEntity_InputCommandState_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.ClientNetworkSnapshotState> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Network.ClientNetworkSnapshotState>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_ClientNetworkSnapshotState_3 = constant32
		this._ComponentDataFromEntity_ClientNetworkSnapshotState_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity5 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_Translation_4 = constant35
		this._ComponentDataFromEntity_Translation_4.m_Cache = m_Cache5

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LastTranslation> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.LastTranslation>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache
		this._ComponentDataFromEntity_LastTranslation_5 = constant38
		this._ComponentDataFromEntity_LastTranslation_5.m_Cache = m_Cache6

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Velocity> componentDataFromEntity7 = .GetComponentDataFromEntity<ProjectM.Velocity>()
		Unity.Entities.LookupCache m_Cache7 = componentDataFromEntity7.m_Cache
		this._ComponentDataFromEntity_Velocity_6 = constant41
		this._ComponentDataFromEntity_Velocity_6.m_Cache = m_Cache7

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.MoveVelocity> componentDataFromEntity8 = .GetComponentDataFromEntity<ProjectM.MoveVelocity>()
		Unity.Entities.LookupCache m_Cache8 = componentDataFromEntity8.m_Cache
		this._ComponentDataFromEntity_MoveVelocity_7 = constant44
		this._ComponentDataFromEntity_MoveVelocity_7.m_Cache = m_Cache8

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity9 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache9 = componentDataFromEntity9.m_Cache
		this._ComponentDataFromEntity_Rotation_8 = constant45
		this._ComponentDataFromEntity_Rotation_8.m_Cache = m_Cache9

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityAimData> componentDataFromEntity10 = .GetComponentDataFromEntity<ProjectM.EntityAimData>()
		Unity.Entities.LookupCache m_Cache10 = componentDataFromEntity10.m_Cache
		this._ComponentDataFromEntity_EntityAimData_9 = constant50
		this._ComponentDataFromEntity_EntityAimData_9.m_Cache = m_Cache10

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Mounter> componentDataFromEntity11 = .GetComponentDataFromEntity<ProjectM.Mounter>()
		Unity.Entities.LookupCache m_Cache11 = componentDataFromEntity11.m_Cache
		this._ComponentDataFromEntity_Mounter_10 = constant52
		this._ComponentDataFromEntity_Mounter_10.m_Cache = m_Cache11
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PlayCommandsSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Network.PlayCommandsSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Network.RunWithoutJobSystem_00002A8E$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PlayCommandsSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Network.PlayCommandsSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.PlayCommandsSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Network.PlayCommandsSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


