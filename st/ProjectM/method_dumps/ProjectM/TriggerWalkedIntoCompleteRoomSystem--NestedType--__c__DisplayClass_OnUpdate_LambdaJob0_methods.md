Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.TriggerWalkedIntoCompleteRoomSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(System.Int32 entityInQueryIndex, Unity.Entities.Entity entity, ProjectM.Network.User& user, Unity.Transforms.Translation& translation, ProjectM.Team& team)
		ulong local6 = 0
		ulong local7 = 0

		if (entityInQueryIndex == constant14)
		    ulong local8 = 0
		      = local7.

		    Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile()
		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> getTilePosition = this.getTilePosition
		    Unity.Entities.LookupCache m_Cache = this.getTilePosition.m_Cache

		    System.Boolean boolean = ProjectM.CastleBuilding.RoomUtility.TryGetFloorAtTile()

		    if (boolean != False)

		        System.Boolean boolean2 = .HasComponent(local8) //(Entity entity)

		        if (boolean2 != False)

		            ProjectM.CastleBuilding.CastleRoomConnection item = .Item
		              = item.

		            System.Boolean boolean3 = .TryGetSyncedEntity(local6) //(Entity& entity)

		            if (boolean3 != False)
		                ulong local27 = 0

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]

		                if (boolean3 == False)

		                    System.Boolean boolean4 = .HasComponent(local6) //(Entity entity)

		                    if (boolean4 != False)

		                        ProjectM.CastleBuilding.CastleRoom item2 = .Item
		                        ulong local31 = 0

		                        System.Boolean isEnclosedRoom = .IsEnclosedRoom

		                        if (isEnclosedRoom != False)

		                            System.Boolean boolean5 = .HasComponent(local31) //(Entity entity)

		                            if (boolean5 != False)

		                                ProjectM.CastleBuilding.CastleFloor item3 = .Item

		                                if (constant37 != 0)

		                                    System.Boolean boolean6 = .HasComponent()

		                                    if (boolean6 != False)

		                                        ProjectM.Team item4 = .Item
		                                          = item4.

		                                        System.Boolean isAllies = .IsAllies()

		                                        if (isAllies != False)
		                                            ulong local40 = 0

		                                            Unity.Entities.Entity entity = .CreateEntity()

		                                            ProjectM.PrefabGUID item5 = .Item

		                                            .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                                            [instruction error - managed method being called is null]
		                                        endif
                                                
		                                    endif
                                            
		                                    return



	Generated Pseudocode:

	Declaring Type: ProjectM.TriggerWalkedIntoCompleteRoomSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.TriggerWalkedIntoCompleteRoomSystem/<>c__DisplayClass6_0& displayClass)
		ProjectM.Tiles.SpatialLookupParams spatialLookupParams = displayClass.spatialLookupParams
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileBounds> boundsType = displayClass.spatialLookupParams.BoundsType
		this.lastQueriedEntityIndex = constant1
		this.spatialLookupParams = spatialLookupParams
		Unity.Entities.LookupCache m_Cache = displayClass.spatialLookupParams.BoundsType.m_Cache
		this.spatialLookupParams.BoundsType = boundsType
		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag> destroyType = displayClass.spatialLookupParams.DestroyType
		this.spatialLookupParams.BoundsType.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.spatialLookupParams.DestroyType.m_Cache
		this.spatialLookupParams.DestroyType = destroyType
		Unity.Entities.LookupCache m_Cache3 = displayClass.getCastleFloor.m_Cache
		this.spatialLookupParams.DestroyType.m_Cache = m_Cache2
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> getCastleFloor = displayClass.getCastleFloor
		this.getCastleFloor = getCastleFloor
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> getTilePosition = displayClass.getTilePosition
		this.getCastleFloor.m_Cache = m_Cache3
		Unity.Entities.LookupCache m_Cache4 = displayClass.getTilePosition.m_Cache
		this.getTilePosition = getTilePosition
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> getTileData = displayClass.getTileData
		this.getTilePosition.m_Cache = m_Cache4
		Unity.Entities.LookupCache m_Cache5 = displayClass.getTileData.m_Cache
		this.getTileData = getTileData
		this.getTileData.m_Cache = m_Cache5
		this.teamChecker = getTileData
		this.teamChecker = m_Cache5
		this.teamChecker = getTileData
		this.teamChecker = m_Cache5
		this.teamChecker = getTileData
		this.teamChecker = m_Cache5
		this.teamChecker = getTileData
		this.teamChecker = m_Cache5
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TriggerWalkedIntoCompleteRoomSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.TriggerWalkedIntoCompleteRoomSystem/<>c__DisplayClass6_0& displayClass)
		ProjectM.Tiles.SpatialLookupParams spatialLookupParams = this.spatialLookupParams
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileBounds> boundsType = this.spatialLookupParams.BoundsType
		displayClass.lastQueriedEntityIndex = constant1
		displayClass.spatialLookupParams = spatialLookupParams
		Unity.Entities.LookupCache m_Cache = this.spatialLookupParams.BoundsType.m_Cache
		displayClass.spatialLookupParams.BoundsType = boundsType
		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag> destroyType = this.spatialLookupParams.DestroyType
		displayClass.spatialLookupParams.BoundsType.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = this.spatialLookupParams.DestroyType.m_Cache
		displayClass.spatialLookupParams.DestroyType = destroyType
		Unity.Entities.LookupCache m_Cache3 = this.getCastleFloor.m_Cache
		displayClass.spatialLookupParams.DestroyType.m_Cache = m_Cache2
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> getCastleFloor = this.getCastleFloor
		displayClass.getCastleFloor = getCastleFloor
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> getTilePosition = this.getTilePosition
		displayClass.getCastleFloor.m_Cache = m_Cache3
		Unity.Entities.LookupCache m_Cache4 = this.getTilePosition.m_Cache
		displayClass.getTilePosition = getTilePosition
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> getTileData = this.getTileData
		displayClass.getTilePosition.m_Cache = m_Cache4
		Unity.Entities.LookupCache m_Cache5 = this.getTileData.m_Cache
		displayClass.getTileData = getTileData
		displayClass.getTileData.m_Cache = m_Cache5
		displayClass.teamChecker = getTileData
		displayClass.teamChecker = m_Cache5
		displayClass.teamChecker = getTileData
		displayClass.teamChecker = m_Cache5
		displayClass.teamChecker = getTileData
		displayClass.teamChecker = m_Cache5
		displayClass.teamChecker = getTileData
		displayClass.teamChecker = m_Cache5
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TriggerWalkedIntoCompleteRoomSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.TriggerWalkedIntoCompleteRoomSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Network.User> runtime_user = runtimes.runtime_user
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TriggerWalkedIntoCompleteRoomSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.TriggerWalkedIntoCompleteRoomSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    System.Int32 int32 = runtimes.For(local5) //(Int32 i)

		    Unity.Entities.Entity entity = .For(local5) //(Int32 i)

		    ProjectM.Network.User user = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    ProjectM.Team team = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TriggerWalkedIntoCompleteRoomSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.TriggerWalkedIntoCompleteRoomSystem componentSystem, ProjectM.TriggerWalkedIntoCompleteRoomSystem/<>c__DisplayClass6_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(TriggerWalkedIntoCompleteRoomSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass6_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleRoomConnection> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleRoomConnection>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_CastleRoomConnection_0 = constant15
		this._ComponentDataFromEntity_CastleRoomConnection_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleRoom> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleRoom>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_CastleRoom_1 = constant19
		this._ComponentDataFromEntity_CastleRoom_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Team>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Team_2 = constant23
		this._ComponentDataFromEntity_Team_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_3 = constant25
		this._ComponentDataFromEntity_PrefabGUID_3.m_Cache = m_Cache4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TriggerWalkedIntoCompleteRoomSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.TriggerWalkedIntoCompleteRoomSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_000019CB$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TriggerWalkedIntoCompleteRoomSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.TriggerWalkedIntoCompleteRoomSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.TriggerWalkedIntoCompleteRoomSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.TriggerWalkedIntoCompleteRoomSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


