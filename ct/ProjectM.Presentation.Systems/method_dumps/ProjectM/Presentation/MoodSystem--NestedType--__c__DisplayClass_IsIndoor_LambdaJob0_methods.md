Type: <>c__DisplayClass_IsIndoor_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_IsIndoor_LambdaJob0
	System.Void OriginalLambdaBody()
		  = this.
		ulong local1 = 0
		ulong local2 = 0
		ulong local3 = 0

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile()
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> getTileData = this.getTileData
		Unity.Entities.LookupCache m_Cache = this.getTileData.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> getTilePosition = this.getTilePosition

		System.Boolean boolean = ProjectM.CastleBuilding.RoomUtility.TryGetFloorAtTile()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent(local3) //(Entity entity)

		    if (boolean2 != False)

		        ProjectM.CastleBuilding.CastleRoomConnection item = .Item
		          = item.

		        System.Boolean boolean3 = .TryGetSyncedEntity()

		        if (boolean3 == False)
                    goto INSN_1821B102F
                endif
		        ulong local22 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (boolean3 != False)
                    goto INSN_1821B102F
                endif

		        System.Boolean boolean4 = .HasComponent()

		        if (boolean4 != False)

		            ProjectM.CastleBuilding.CastleRoom item2 = .Item

		            System.Boolean isEnclosedRoom = .IsEnclosedRoom

		            if (isEnclosedRoom == False)
                        goto INSN_1821B102F
                    endif
		            this.isIndoor = True
		            return
		        endif
                
		    else
		    endif
            

		    UnityEngine.Debug.LogError("Floor entity is missing a CastleRoomConnection component.") //(Object message)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_IsIndoor_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Presentation.MoodSystem/<>c__DisplayClass25_0& displayClass)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileBounds> boundsType = displayClass.spatialLookupParams.BoundsType
		  = displayClass.
		ProjectM.Tiles.SpatialLookupParams spatialLookupParams = displayClass.spatialLookupParams
		this. = 
		System.Boolean isIndoor = displayClass.isIndoor
		this.spatialLookupParams = spatialLookupParams
		this.isIndoor = isIndoor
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
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_IsIndoor_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Presentation.MoodSystem/<>c__DisplayClass25_0& displayClass)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileBounds> boundsType = this.spatialLookupParams.BoundsType
		  = this.
		ProjectM.Tiles.SpatialLookupParams spatialLookupParams = this.spatialLookupParams
		displayClass. = 
		System.Boolean isIndoor = this.isIndoor
		displayClass.spatialLookupParams = spatialLookupParams
		displayClass.isIndoor = isIndoor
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
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_IsIndoor_LambdaJob0
	System.Void Execute()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_IsIndoor_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Presentation.MoodSystem componentSystem, ProjectM.Presentation.MoodSystem/<>c__DisplayClass25_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass25_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleRoomConnection> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleRoomConnection>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_CastleRoomConnection_0 = constant12
		this._ComponentDataFromEntity_CastleRoomConnection_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleRoom> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleRoom>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_CastleRoom_1 = constant14
		this._ComponentDataFromEntity_CastleRoom_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_IsIndoor_LambdaJob0
	static System.Void RunWithoutJobSystem(System.Void* jobData)
		ulong local1 = 0

		System.Boolean isEnabled = Unity.Burst.BurstCompiler.IsEnabled

		if (isEnabled != False)
		    System.IntPtr deferredCompilation = ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_IsIndoor_LambdaJob0/ProjectM.Presentation.RunWithoutJobSystem_000001EA$BurstDirectCall.DeferredCompilation

		    System.Void* iLPPMethodFunctionPointer = Unity.Burst.BurstCompiler.GetILPPMethodFunctionPointer(deferredCompilation) //(IntPtr ilppMethod)
		    ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_IsIndoor_LambdaJob0/ProjectM.Presentation.RunWithoutJobSystem_000001EA$BurstDirectCall.Pointer = iLPPMethodFunctionPointer
		    System.IntPtr pointer = ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_IsIndoor_LambdaJob0/ProjectM.Presentation.RunWithoutJobSystem_000001EA$BurstDirectCall.Pointer

		    if (pointer != 0)
		    endif
            

		    ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_IsIndoor_LambdaJob0.RunWithoutJobSystem$BurstManaged(jobData) //(Void* jobData)
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_IsIndoor_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(System.Void* jobData)

		jobData.Execute()
		return


