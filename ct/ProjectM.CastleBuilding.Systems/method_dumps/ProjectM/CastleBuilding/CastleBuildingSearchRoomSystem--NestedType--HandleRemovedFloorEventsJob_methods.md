Type: HandleRemovedFloorEventsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/HandleRemovedFloorEventsJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> entityEventType = this.EntityEventType

		Unity.Collections.NativeArray`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> nativeArray2 = .GetNativeArray<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> removedEventType = this.RemovedEventType

		Unity.Collections.NativeArray`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> nativeArray3 = .GetNativeArray<ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()
		ulong local12 = 0

		System.Int32 count = chunk.Count

		if (count > 0)
		    local6 -= local10

		    this.HandleRemovedFloor()
		    local12 += 1

		    System.Int32 count2 = chunk.Count
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/HandleRemovedFloorEventsJob
	System.Void HandleRemovedFloor(Unity.Entities.Entity& eventEntity, ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>& entityEvent, ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>& removedEvent)
		ulong local4 = 0

		T item = .Item
		  = .
		  = .
		  = .
		Unity.Collections.NativeList`1<Unity.Entities.Entity> floorsScanQueue = this.FloorsScanQueue

		ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem.AddNeighboursToQueue()

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    T item2 = .Item
		    ulong local10 = 0
		      = .

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (item2 == 0)

		        System.Boolean boolean2 = .HasComponent()

		        if (boolean2 != False)

		            Unity.Entities.DynamicBuffer`1<T> item3 = .Item
		            ulong local14 = 0

		            System.Int32 length = .Length

		            if (length > 0)

		                T item4 = .Item
		                  = .

		                [instruction error - managed method being called is null]

		                if (item4 != 0)
                            goto INSN_1822FABBA
                        endif
		                local14 += 1

		                System.Int32 length2 = .Length
		            endif
                    

		            System.String string = System.String.Format()

		            INSN_1822FABBA:

		            .RemoveAt()

		            System.Int32 length3 = .Length

		            if (length3 != 0)
                        goto INSN_1822FAC36
                    endif
		            Unity.Entities.EntityCommandBuffer commandBuffer = this.CommandBuffer

		            ProjectM.Shared.DestroyUtility.Destroy()

		            Unity.Entities.Entity entity = .CreateEntity()

		            .AddComponent<ProjectM.CastleBuilding.CastleRoomEvent>()

		            INSN_1822FAC36:
		            return
		        endif
                
		    else
		    endif
            

		    System.String string2 = System.String.Format()

		    UnityEngine.Debug.LogError(string2) //(Object message)
		endif
        

		System.String string3 = System.String.Format()

		UnityEngine.Debug.LogError(string3) //(Object message)


