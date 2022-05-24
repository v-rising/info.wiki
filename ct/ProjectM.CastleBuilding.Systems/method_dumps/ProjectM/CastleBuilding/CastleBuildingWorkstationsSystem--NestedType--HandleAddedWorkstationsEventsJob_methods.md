Type: HandleAddedWorkstationsEventsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingWorkstationsSystem/HandleAddedWorkstationsEventsJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Collections.NativeArray`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>> nativeArray = .GetNativeArray<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/AddedEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>> addedEventType = this.AddedEventType

		Unity.Collections.NativeArray`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/AddedEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>> nativeArray2 = .GetNativeArray<ProjectM.EntityAddUpdateRemoveEventSystem`2/AddedEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>>()
		ulong local10 = 0

		System.Int32 count = chunk.Count

		if (count > 0)
		      = .

		    this.HandleAddedWorkstation()
		    local10 += 1

		    System.Int32 count2 = chunk.Count
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingWorkstationsSystem/HandleAddedWorkstationsEventsJob
	System.Void HandleAddedWorkstation(ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>& entityEvent, ProjectM.EntityAddUpdateRemoveEventSystem`2/AddedEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>& addedEvent)
		Unity.Entities.LookupCache m_Cache = this.GetTileData.m_Cache
		ulong local4 = 0
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> getTileData = this.GetTileData
		ulong local6 = 0
		  = addedEvent.

		System.Boolean boolean = ProjectM.CastleBuilding.RoomUtility.TryGetFloorAtTile()

		if (boolean != False)
		    ulong local20 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean != False)
                goto INSN_1822F9937
            endif

		    T item = .Item
		      = .

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        [instruction error - managed method being called is null]
		          = boolean2.

		        .SetComponent<ProjectM.CastleBuilding.CastleRoomConnection>()

		        .AddComponent<ProjectM.Shared.CastleWorkstationRecalculateLevel>()

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		        System.Boolean boolean3 = ProjectM.CastleBuilding.CastleBuildingWorkstationsSystem.AddWorkstationEntity()
		    else
		        ulong local29 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (boolean2 != False)
                    goto INSN_1822F9915
                endif

		        UnityEngine.Debug.LogError("HandleAddedWorkstation - RoomEntity does not have RoomWorkstationsBuffer") //(Object message)
		    endif
            
		endif
        
		return

		INSN_1822F9915:

		if ( == 4)
            goto INSN_1822F992C
        endif

		if ( != 0)
            goto INSN_1822F992C
        endif

		INSN_1822F992C:
		ulong local32 = 0

		INSN_1822F9937:

		.Add(local32) //(T& value)


