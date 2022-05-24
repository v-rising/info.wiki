Type: CastleBuildingWorkstationsSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingWorkstationsSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Tiles.TileModelSpatialLookupMap existingSystem = world.GetExistingSystem<ProjectM.Tiles.TileModelSpatialLookupMap>()
		this._TileModelSpatialLookupMap = existingSystem
		ulong local4 = 0
		System.Int32 50 = 50
		System.Int32 4 = 4

		..ctor(50, 4) //(Int32 initialCapacity, Allocator allocator)
		this._WorkstationsWithNoConnection = local4
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityAddUpdateRemoveEventSystem`2/AddedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()
		local5[1] = componentType2

		[instruction error - managed method being called is null]
		this._AddedFloorsQuery = constant33
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()
		local9[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()
		local9[1] = componentType4

		[instruction error - managed method being called is null]
		this._MovedFloorsQuery = constant42
		Unity.Entities.ComponentType[] local13 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>>()
		local13[0] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityAddUpdateRemoveEventSystem`2/AddedEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>>()
		local13[1] = componentType6

		[instruction error - managed method being called is null]
		this._AddedWorkstationsQuery = constant51
		Unity.Entities.ComponentType[] local17 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>>()
		local17[0] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>>()
		local17[1] = componentType8

		[instruction error - managed method being called is null]
		this._MovedWorkstationsQuery = constant60
		Unity.Entities.ComponentType[] local21 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>>()
		local21[0] = componentType9

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>>()
		local21[1] = componentType10

		[instruction error - managed method being called is null]
		this._RemovedWorkstationsQuery = constant69
		Unity.Entities.ComponentType[] local25 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.CastleRoomEvent>()
		local25[0] = componentType11

		[instruction error - managed method being called is null]
		this._HandleRoomEventsQuery = constant76
		Unity.Entities.EntityQueryDesc[] local28 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local29 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CastleWorkstation>()
		local29[0] = componentType12

		Unity.Entities.ComponentType componentType13 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Shared.CastleWorkstationRecalculateLevel>()
		local29[1] = componentType13

		Unity.Entities.EntityQueryDesc entityQueryDesc = ProjectM.TileModelQueryDesc.QueryEnabledTileModels(local29) //(ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_184BE1A58
            endif
		endif
        
		local28[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		this._RecalculateWorkstationLevelQuery = constant94
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingWorkstationsSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingWorkstationsSystem
	System.Void OnUpdate()
		ProjectM.Tiles.TileModelSpatialLookupMap local1 = this._TileModelSpatialLookupMap
		ulong local2 = 0
		ulong local3 = 0

		ProjectM.Tiles.SpatialLookupParams local4 = .GetLookupParamsAndComplete(local1) //(ComponentSystemBase system)
		ulong local5 = 0
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileBounds> local6 = local4.BoundsType
		Unity.Entities.LookupCache local7 = local4.BoundsType.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag> local8 = local4.DestroyType
		Unity.Entities.LookupCache local9 = local4.DestroyType.m_Cache

		base.CompleteDependency()
		ulong local10 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)
		System.Int64 local11 = 1

		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>> local12 = .GetComponentTypeHandle<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>>()
		System.Int64 local13 = 1

		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>> local14 = .GetComponentTypeHandle<ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>>()
		System.Int64 local15 = 1

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleRoomConnection> local16 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleRoomConnection>()
		ulong local17 = 0
		Unity.Entities.LookupCache local18 = local16.m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.CastleBuilding.CastleRoomWorkstationsBuffer> local19 = .GetBufferFromEntity<ProjectM.CastleBuilding.CastleRoomWorkstationsBuffer>()
		Unity.Collections.NativeList`1<Unity.Entities.Entity> local20 = this._WorkstationsWithNoConnection
		  = local19.
		Unity.Entities.EntityQuery local21 = this._RemovedWorkstationsQuery

		Unity.Entities.JobChunkExtensions.Run<ProjectM.CastleBuilding.CastleBuildingWorkstationsSystem/HandleRemovedWorkstationsEventsJob>()
		ulong local22 = 0

		Unity.Entities.EntityManager local23 = base.EntityManager
		ulong local24 = 0

		[instruction error - managed method being called is null]
		ulong local25 = 0

		.Dispose()
		ulong local26 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)
		System.Int64 local27 = 1

		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>> local28 = .GetComponentTypeHandle<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>>()
		System.Int64 local29 = 1

		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>> local30 = .GetComponentTypeHandle<ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleWorkstation,ProjectM.TilePosition>>()
		System.Int64 local31 = 1

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleRoomConnection> local32 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleRoomConnection>()
		System.Int64 local33 = 1
		Unity.Entities.LookupCache local34 = local32.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> local35 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleFloor>()
		System.Int64 local36 = 1
		Unity.Entities.LookupCache local37 = local35.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> local38 = .GetComponentDataFromEntity<ProjectM.TilePosition>()
		System.Int64 local39 = 1
		Unity.Entities.LookupCache local40 = local38.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> local41 = .GetComponentDataFromEntity<ProjectM.TileData>()
		ulong local42 = 0
		Unity.Entities.LookupCache local43 = local41.m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.CastleBuilding.CastleRoomWorkstationsBuffer> local44 = .GetBufferFromEntity<ProjectM.CastleBuilding.CastleRoomWorkstationsBuffer>()
		  = local44.
		Unity.Collections.NativeList`1<Unity.Entities.Entity> local45 = this._WorkstationsWithNoConnection
		System.Int64 local46 = 2
		Unity.Entities.EntityQuery local47 = this._MovedWorkstationsQuery
		  = local44.



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingWorkstationsSystem
	static System.Boolean AddWorkstationEntity(Unity.Entities.DynamicBuffer`1<ProjectM.CastleBuilding.CastleRoomWorkstationsBuffer>& buffer, Unity.Entities.Entity workstationEntity)
		ulong local2 = 0

		System.Int32 length = buffer.Length

		if (length > 0)

		    ProjectM.CastleBuilding.CastleRoomWorkstationsBuffer item = buffer.Item

		    [instruction error - managed method being called is null]

		    if (item != 0)
                goto INSN_184BE14FC
            endif
		    local2 += 1

		    System.Int32 length2 = buffer.Length
		endif
        

		System.Int32 int32 = buffer.Add(workstationEntity) //(T elem)
		return True

		INSN_184BE14FC:
		ulong local8 = 0
		return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingWorkstationsSystem
	static System.Void TryConnectWorkstationsWithNoConnection(Unity.Entities.Entity floorEntity, Unity.Collections.NativeList`1<Unity.Entities.Entity> workstationsWithNoConnection, Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> getTilePosition, Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileCollisionTag> getCollisionTag, Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileBounds> getTileBounds, Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleRoomConnection> getCastleRoomConnection, Unity.Entities.BufferFromEntity`1<ProjectM.CastleBuilding.CastleRoomWorkstationsBuffer> getRoomWorkstationsBuffer, Unity.Entities.EntityCommandBuffer commandBuffer)
		ulong local8 = 0

		System.Boolean boolean = getCollisionTag.HasComponent(floorEntity) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		    ulong local11 = 0

		    System.Int32 length = workstationsWithNoConnection.Length

		    if (length > 0)

		        Unity.Entities.Entity item2 = workstationsWithNoConnection.Item

		        System.Boolean boolean2 = getTilePosition.HasComponent(item2) //(Entity entity)

		        if (boolean2 != False)

		            T item3 = .Item

		            System.Boolean boolean3 = .Contains()

		            if (boolean3 != False)

		                T item4 = .Item
		                  = .

		                System.Boolean boolean4 = .HasComponent()

		                if (boolean4 != False)

		                    [instruction error - managed method being called is null]
		                      = boolean4.

		                    .SetComponent<ProjectM.CastleBuilding.CastleRoomConnection>()

		                    .AddComponent<ProjectM.Shared.CastleWorkstationRecalculateLevel>(item2) //(Entity e)

		                    Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		                    System.Boolean boolean5 = ProjectM.CastleBuilding.CastleBuildingWorkstationsSystem.AddWorkstationEntity()

		                    workstationsWithNoConnection.RemoveAtSwapBack(local11) //(Int32 index)
		                else

		                    System.String string = System.String.Format()

		                    UnityEngine.Debug.LogError(string) //(Object message)
		                endif
                        
		                local11 += 1

		                System.Int32 length2 = workstationsWithNoConnection.Length
		            endif
                    
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingWorkstationsSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingWorkstationsSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


