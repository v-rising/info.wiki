Type: HandleMovedFloorEventsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/HandleMovedFloorEventsJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> entityEventType = this.EntityEventType

		Unity.Collections.NativeArray`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> nativeArray2 = .GetNativeArray<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> updatedEventType = this.UpdatedEventType

		Unity.Collections.NativeArray`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> nativeArray3 = .GetNativeArray<ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()
		ulong local12 = 0

		System.Int32 count = chunk.Count

		if (count > 0)
		    local6 -= local10

		    this.HandleMovedFloor()
		    local12 += 1

		    System.Int32 count2 = chunk.Count
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/HandleMovedFloorEventsJob
	System.Void HandleMovedFloor(Unity.Entities.Entity& eventEntity, ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>& entityEvent, ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>& updatedEvent)

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		Unity.Collections.NativeList`1<Unity.Entities.Entity> floorsScanQueue = this.FloorsScanQueue

		ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem.AddNeighboursToQueue()
		ulong local9 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (item == 0)
		    ulong local11 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (item == 0)
		        ulong local13 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (item == 0)
		            ulong local15 = 0

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (item == 0)
                        goto INSN_1822F9D80
                    endif
		        endif
                
		        ulong local17 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (item == 0)
                    goto INSN_1822F9C57
                endif
		        ulong local19 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (item == 0)
                    goto INSN_1822F9C57
                endif

		        [instruction error - managed method being called is null]

		        INSN_1822F9C57:
		        ulong local22 = 0
		        ulong local23 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (item == 0)
                    goto INSN_1822F9CA7
                endif
		        ulong local25 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (item == 0)
                    goto INSN_1822F9CA7
                endif

		        [instruction error - managed method being called is null]

		        INSN_1822F9CA7:
		        ulong local28 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (item == 0)
                    goto INSN_1822F9CF8
                endif
		        ulong local30 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (item == 0)
                    goto INSN_1822F9CF8
                endif

		        [instruction error - managed method being called is null]

		        INSN_1822F9CF8:
		        ulong local33 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (item == 0)
                    goto INSN_1822F9D43
                endif
		        ulong local35 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (item == 0)
                    goto INSN_1822F9D43
                endif

		        [instruction error - managed method being called is null]

		        if (item != 0)
                    goto INSN_1822F9D48
                endif

		        INSN_1822F9D43:

		        if (local22 != 0)
                    goto INSN_1822F9D78
                endif

		        INSN_1822F9D48:
		        ulong local38 = 0

		        .SetComponent<ProjectM.CastleBuilding.CastleRoomConnection>()

		        INSN_1822F9D78:

		        INSN_1822F9D80:
		        Unity.Collections.NativeList`1<Unity.Entities.Entity> floorsScanQueue2 = this.FloorsScanQueue

		        System.Boolean boolean = ProjectM.CastleBuilding.NativeListExtension.AddIfNotExist<Unity.Entities.Entity>()
		        return


