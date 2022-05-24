Type: HandleMovedFloorsEventsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingWorkstationsSystem/HandleMovedFloorsEventsJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Collections.NativeArray`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> nativeArray = .GetNativeArray<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> updatedEventType = this.UpdatedEventType

		Unity.Collections.NativeArray`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> nativeArray2 = .GetNativeArray<ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()
		ulong local9 = 0

		System.Int32 count = chunk.Count

		if (count > 0)
		    Unity.Entities.EntityCommandBuffer commandBuffer = this.CommandBuffer
		      = this.
		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleRoomConnection> getCastleRoomConnection = this.GetCastleRoomConnection
		    Unity.Collections.NativeList`1<Unity.Entities.Entity> workstationsWithNoConnection = this.WorkstationsWithNoConnection

		    ProjectM.CastleBuilding.CastleBuildingWorkstationsSystem.TryConnectWorkstationsWithNoConnection()
		    local9 += 1

		    System.Int32 count2 = chunk.Count
		endif
        
		return


