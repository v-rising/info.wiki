Type: HandleMovedWorkstationsEventsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingWorkstationsSystem/HandleMovedWorkstationsEventsJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Collections.NativeArray`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>> nativeArray = .GetNativeArray<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>> updatedEventType = this.UpdatedEventType

		Unity.Collections.NativeArray`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>> nativeArray2 = .GetNativeArray<ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>>()
		ulong local10 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    this.HandleMovedWorkstation()
		    local10 += 1

		    System.Int32 count2 = chunk.Count
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingWorkstationsSystem/HandleMovedWorkstationsEventsJob
	System.Void HandleMovedWorkstation(ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>& entityEvent, ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>& updatedEvent)
		ulong local3 = 0
		ulong local4 = 0
		  = updatedEvent.

		T item = .Item
		ulong local6 = 0
		  = .

		[instruction error - managed method being called is null]
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> getTileData = this.GetTileData

		System.Boolean boolean = ProjectM.CastleBuilding.RoomUtility.TryGetFloorAtTile()

		if (boolean != False)
		    ulong local20 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean != False)

		        T item2 = .Item
		          = .
		    endif
            
		    ulong local23 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean == False)
                goto INSN_18495F030
            endif
		    Unity.Collections.NativeList`1<Unity.Entities.Entity> workstationsWithNoConnection = this.WorkstationsWithNoConnection

		    System.Int32 int32 = Unity.Collections.NativeArrayExtensions.IndexOf<Unity.Entities.Entity, Unity.Entities.Entity>()

		    if (int32 == -1)
                goto INSN_18495F030
            endif

		    .RemoveAtSwapBack(int32) //(Int32 index)

		    INSN_18495F030:
		    ulong local27 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (int32 == 0)
                goto INSN_18495F060
            endif

		    .Add()

		    INSN_18495F060:

		    [instruction error - managed method being called is null]

		    if (int32 != 0)
                goto INSN_18495F26A
            endif
		    ulong local30 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (int32 == 0)
                goto INSN_18495F1A6
            endif

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)
                goto INSN_18495F141
            endif

		    Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		    System.Int32 length = .Length

		    if (length <= 0)
                goto INSN_18495F141
            endif

		    ProjectM.CastleBuilding.CastleRoomWorkstationsBuffer item4 = .Item

		    [instruction error - managed method being called is null]

		    if (item4 != 0)
                goto INSN_18495F132
            endif
		    local4 += 1

		    System.Int32 length2 = .Length

		    INSN_18495F132:

		    .RemoveAt(local4) //(Int32 index)

		    INSN_18495F141:
		    ulong local39 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (length2 == 0)
                goto INSN_18495F1A6
            endif
		    ulong local41 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (length2 == 0)
                goto INSN_18495F1A6
            endif
		    ulong local43 = 0

		    .SetComponent<ProjectM.CastleBuilding.CastleRoomConnection>()

		    INSN_18495F1A6:
		    ulong local44 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (local43 == 0)
                goto INSN_18495F253
            endif

		    [instruction error - managed method being called is null]
		      = local43.

		    .SetComponent<ProjectM.CastleBuilding.CastleRoomConnection>()

		    Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		    System.Boolean boolean3 = ProjectM.CastleBuilding.CastleBuildingWorkstationsSystem.AddWorkstationEntity()

		    INSN_18495F253:

		    .AddComponent<ProjectM.Shared.CastleWorkstationRecalculateLevel>()

		    INSN_18495F26A:
		    return


