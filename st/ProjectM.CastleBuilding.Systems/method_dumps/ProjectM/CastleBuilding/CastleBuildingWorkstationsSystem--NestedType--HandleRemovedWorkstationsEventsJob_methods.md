Type: HandleRemovedWorkstationsEventsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingWorkstationsSystem/HandleRemovedWorkstationsEventsJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Collections.NativeArray`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>> nativeArray = .GetNativeArray<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>> removedEventType = this.RemovedEventType

		Unity.Collections.NativeArray`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>> nativeArray2 = .GetNativeArray<ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>>()
		ulong local10 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    this.HandleRemovedWorkstation()
		    local10 += 1

		    System.Int32 count2 = chunk.Count
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingWorkstationsSystem/HandleRemovedWorkstationsEventsJob
	System.Void HandleRemovedWorkstation(ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>& entityEvent, ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>& removedEvent)
		ulong local3 = 0

		T item = .Item
		ulong local5 = 0
		  = .

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (item == 0)

		    System.Boolean boolean = .HasComponent()

		    if (boolean == False)
                goto INSN_18495FC15
            endif

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		    ulong local9 = 0

		    System.Int32 length = .Length

		    if (length <= 0)
                goto INSN_18495FC15
            endif

		    ProjectM.CastleBuilding.CastleRoomWorkstationsBuffer item3 = .Item

		    [instruction error - managed method being called is null]

		    if (item3 == 0)
		        local9 += 1

		        System.Int32 length2 = .Length
		        return
		    endif
            

		    .RemoveAt(local9) //(Int32 index)
		    return
		endif
        
		Unity.Collections.NativeList`1<Unity.Entities.Entity> workstationsWithNoConnection = this.WorkstationsWithNoConnection

		System.Int32 int32 = Unity.Collections.NativeArrayExtensions.IndexOf<Unity.Entities.Entity, Unity.Entities.Entity>()

		if (int32 == -1)
            goto INSN_18495FC15
        endif

		.RemoveAtSwapBack(int32) //(Int32 index)

		INSN_18495FC15:
		return


