Type: RoomScanFloorsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/RoomScanFloorsJob
	System.Void Execute()
		ulong local1 = 0
		ulong local2 = 0
		System.Int32 2 = 2

		..ctor(local2, 2) //(Int32 capacity, Allocator allocator)
		ulong local3 = 0
		System.Int32 2 = 2

		..ctor(local3, 2) //(Int32 capacity, Allocator allocator)
		ulong local4 = 0
		System.Int32 2 = 2

		..ctor(local4, 2) //(Int32 capacity, Allocator allocator)
		ulong local5 = 0

		System.Int32 length = this.Length

		if (length > 0)
		    ulong local7 = 0

		    Unity.Entities.Entity item = this.Item

		    System.Boolean boolean = this.Contains(item) //(T item)

		    if (boolean == False)

		        ..ctor(2) //(Allocator allocator)

		        ..ctor(2) //(Allocator allocator)

		        ..ctor(2) //(Allocator allocator)
		        Unity.Entities.LookupCache m_Cache = this.GetCastleFloor.m_Cache

		        this.SearchRecursive()

		        System.Int32 length2 = .Length

		        if (length2 > 0)

		            Unity.Entities.Entity item2 = .Item

		            System.Boolean boolean2 = .Add(item2) //(T item)

		            if (boolean2 == False)
		                System.Object[] local20 = new System.Object[4]

		                Unity.Entities.Entity item3 = .Item
		                local20[0] = local22

		                System.Int32 length3 = .Length
		                local20[1] = length3
		                local20[2] = length3
		                local20[3] = local24

		                System.String string = System.String.Format("RoomSearch - Floor has already been handled! FloorEntity: {0}, searchedFloors.Length: {1}, floorFromScanQueue: {2}, internalRoomCounter: {3}", local20) //(String format, Object[] args)

		                UnityEngine.Debug.LogWarning(string) //(Object message)
		            endif
                    
		            local5 += 1

		            System.Int32 length4 = .Length
		        endif
                

		        this.CreateOrMergeRoom()

		        .Dispose()

		        .Dispose()

		        .Dispose()
		        local5 += 1
		    else

		        System.Int32 int32 = Unity.Collections.NativeArrayExtensions.IndexOf<Unity.Entities.Entity, Unity.Entities.Entity>()

		        if (int32 != -1)

		            this.RemoveAtSwapBack(int32) //(Int32 index)
		        endif
                

		        System.String string2 = System.String.Format("RoomSearch - Remove already handled floor {0}. internalRoomCounter: {1}", int32, local30) //(String format, Object arg0, Object arg1)

		        UnityEngine.Debug.LogWarning(string2) //(Object message)
		    endif
            

		    System.Int32 length5 = this.Length
		endif
        

		this.Dispose()

		this.Dispose()

		this.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/RoomScanFloorsJob
	System.Void SearchRecursive(Unity.Entities.Entity floorFromScanQueue, Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> getCastleFloor, Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleWall> getCastleWall, Unity.Collections.NativeList`1<Unity.Entities.Entity> searchedFloors, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/ExistingWallForFloor> existingWalls, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/MissingWallForFloor> missingWalls)
		ulong local7 = 0

		System.Boolean boolean = Unity.Collections.NativeArrayExtensions.Contains<Unity.Entities.Entity, Unity.Entities.Entity>()

		if (boolean == False)

		    .Add()

		    System.Int32 int32 = Unity.Collections.NativeArrayExtensions.IndexOf<Unity.Entities.Entity, Unity.Entities.Entity>()

		    if (int32 != -1)

		        this.RemoveAtSwapBack(int32) //(Int32 index)
		    endif
            

		    Unity.Entities.Entity item = .Item
		    ulong local12 = 0
		      = item.
		      = item.
		      = item.

		    Unity.Entities.Entity wall = .GetWall(local12) //(CardinalDirection direction)

		    System.Boolean boolean2 = getCastleWall.HasComponent(wall) //(Entity entity)

		    if (boolean2 == False)
                goto INSN_1822FEF25
            endif

		    getCastleWall.Add()

		    INSN_1822FEF25:

		    Unity.Entities.Entity neighbourFloor = getCastleWall.GetNeighbourFloor(local12) //(CardinalDirection direction)

		    System.Boolean boolean3 = getCastleFloor.HasComponent(neighbourFloor) //(Entity entity)

		    if (boolean3 == False)
                goto INSN_1822FEFC7
            endif

		    this.SearchRecursive()

		    INSN_1822FEFC7:

		    this.Add()
		    local12 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/RoomScanFloorsJob
	System.Void CreateOrMergeRoom(Unity.Collections.NativeList`1<Unity.Entities.Entity> searchedFloors, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/ExistingWallForFloor> existingWalls, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/MissingWallForFloor> missingWalls, Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> roomsHandled, System.Int32 internalRoomCounter, Unity.Collections.NativeHashSet`1<Unity.Entities.Entity> roomsRemoved)
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 16 = 16
		System.Int32 2 = 2

		..ctor(16, 2) //(Int32 capacity, Allocator allocator)

		System.Int32 local9 = searchedFloors.Length

		if (local9 > 0)

		    Unity.Entities.Entity local10 = searchedFloors.Item

		    Unity.Entities.Entity local11 = searchedFloors.Item
		    ulong local12 = 0
		      = local11.

		    [instruction error - managed method being called is null]
		    ulong local13 = 0

		    [instruction error - managed method being called is null]

		    if (local11 != 0)

		        System.Boolean local14 = .HasComponent()

		        if (local14 != False)

		            System.Boolean local15 = .HasComponent()

		            if (local15 != False)

		                System.Boolean local16 = .HasComponent()

		                if (local16 != False)

		                    System.Boolean local17 = .Contains()

		                    if (local17 == False)

		                        System.Boolean local18 = .Add()
		                    else

		                        System.String local19 = System.String.Format()
		                        ulong local20 = 0

		                        UnityEngine.Debug.LogWarning(local19) //(Object message)
		                    else

		                        System.String local21 = System.String.Format()
		                        ulong local22 = 0

		                        UnityEngine.Debug.LogError(local21) //(Object message)
		                    endif
                            
		                    local8 += 1

		                    System.Int32 local23 = searchedFloors.Length
		                endif
                        
		                System.Int64 local24 = 2

		                Unity.Collections.NativeArray`1<Unity.Entities.Entity> local25 = searchedFloors.ToNativeArray()
		                System.Boolean local26 =  == 0
		                System.Boolean local27 =  == 1
		                System.Boolean local28 =  <= 2
		                ulong local29 = 0

		                [instruction error - managed method being called is null]

		                if ( == 2)
                            goto INSN_1822FD0EA
                        endif

		                INSN_1822FD0EA:

		                System.Boolean local30 = local29.ContainsKey()

		                if (local30 == False)
                            goto INSN_1822FD29A
                        endif
		                ulong local31 = 0

		                System.Int32 local32 = searchedFloors.Length

		                if (local32 <= 0)
                            goto INSN_1822FD28B
                        endif

		                Unity.Entities.Entity local33 = searchedFloors.Item

		                Unity.Collections.NativeMultiHashMap`2/Enumerator<TKey,TValue> local34 = searchedFloors.GetValuesForKey(local8) //(TKey key)
		                  = local34.



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/RoomScanFloorsJob
	ProjectM.CastleBuilding.CastleRoomFloorsBuffer CreateFloorElement(Unity.Entities.Entity floor)

		[instruction error - managed method being called is null]
		this. = NetworkedEntity
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/RoomScanFloorsJob
	ProjectM.CastleBuilding.CastleRoomWallsBuffer CreateWallElement(ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/ExistingWallForFloor wall)

		[instruction error - managed method being called is null]
		this.FloorsScanQueue = local5
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/RoomScanFloorsJob
	ProjectM.CastleBuilding.CastleRoomMissingWallsBuffer CreateMissingWallElement(ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/MissingWallForFloor missingWall)

		[instruction error - managed method being called is null]
		this.FloorsScanQueue = 0
		return this


