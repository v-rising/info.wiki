Type: UpdateRoofsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofUpdateSystem/UpdateRoofsJob
	System.Void Execute()
		ulong local2 = 0
		System.Int32 100 = 100
		System.Int32 2 = 2

		..ctor(100, 2) //(Int32 capacity, Allocator allocator)
		System.Int32 2 = 2

		..ctor(2) //(Allocator allocator)
		System.Int32 2 = 2

		..ctor(2) //(Allocator allocator)
		System.Int32 2 = 2

		..ctor(2) //(Allocator allocator)

		System.Int32 length = .Length

		if (length > 0)

		    Unity.Entities.Entity item = .Item

		    System.Boolean boolean = .Contains(item) //(T item)

		    if (boolean == False)

		        .Clear()

		        System.Int32 int32 = .Count()

		        this.CompileStructureData()

		        System.Int32 length2 = this.Length

		        if (length2 != 0)
		            System.Int64 local8 = 1
		            length2 -= item
		            System.UInt32 local9 = local8 + 1
		            length2 -= item
		            length2 += 3

		            length2..ctor()
		            System.Int64 local11 = 1
		            System.UInt32 local13 = local11 + 1

		            length2..ctor()

		            System.Int32 length3 = length2.Length

		            if (length3 > 0)

		                T item2 = length2.Item
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .
		                item2 -= item
		                item2 -= item
		                item2 += 1

		                System.Int32 coordinate = ProjectM.CastleBuilding.RoomRoofUpdateSystem/UpdateRoofsJob.GetCoordinate()
		                local2 += 1
		                item2. = constant53
		                item2. = 
		                item2. = 
		                item2. = 
		                item2. = 
		                item2. = 
		                coordinate.m_value = item2

		                System.Int32 length4 = item2.Length
		            endif
                    

		            if (local13 <= 0)
                        goto INSN_18230976E
                    endif

		            if (length2 == 0)
                        goto INSN_182309753
                    endif

		            this.FloodFill()

		            System.Int32 length5 = this.Length

		            if (length5 <= 0)
                        goto INSN_182309506
                    endif

		            Unity.Mathematics.int2 item3 = this.Item
		            if (item3 >= item) System.Int32 local21 = item.Index
		            if (item3 >= item) System.Int32 local22 = item.Index

		            Unity.Mathematics.int2 item4 = item.Item
		            if (item4 <= item) System.Int32 local24 = item.Index
		            if (item4 <= item) System.Int32 local25 = item.Index
		            local2 += 1

		            System.Int32 length6 = item.Length

		            INSN_182309506:
		            System.Int32 local27 = item.Index
		            local27 -= item
		            System.Int64 local28 = 1
		            System.Int32 local29 = local27 + 1
		            item -= item
		            System.UInt32 local30 = local28 + 1
		            item += local27
		            System.Int32 local32 = local29 * local29

		            item..ctor()

		            System.Int32 length7 = item.Length

		            if (length7 <= 0)
                        goto INSN_1823095FD
                    endif

		            Unity.Mathematics.int2 item5 = item.Item
		            System.Int32 local35 = item5.x
		            local35 -= item
		            item5 -= item
		            local2 += 1
		            System.Int32 local36 = local35 * local29
		            local36 += local35
		            local35 = local36

		            System.Int32 length8 = local35.Length

		            INSN_1823095FD:
		            System.Int32 local38 = item.Index
		            System.Int32 48 = 48

		            System.Boolean boolean2 = .TryGetValue()

		            if (boolean2 == False)
                        goto INSN_1823096EF
                    endif
		            System.Int32 424 = 424

		            Unity.Entities.DynamicBuffer`1<T> item6 = .Item
		            System.Int32 384 = 384

		            Unity.Entities.DynamicBuffer`1<T> item7 = .Item
		            System.Int32 572 = 572

		            ProjectM.CastleBuilding.RoomRoofUpdateSystem/UpdateRoofsJob.CalculateRoofsToSpawn()

		            INSN_1823096EF:

		            local2.RespawnRoofs()

		            local2.Clear()

		            local2.Clear()

		            INSN_182309753:
		            local29 += 1
		            local2 += 96
		        endif
                
		        local2 += 1

		        System.Int32 length9 = .Length
		    endif
            

		    Unity.Collections.NativeKeyValueArrays`2<TKey,TValue> keyValueArrays = .GetKeyValueArrays()

		    System.Int32 length10 = .Length

		    if (length10 <= 0)
                goto INSN_182309899
            endif
		    ulong local52 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (length10 != 0)
                goto INSN_182309879
            endif

		    if (local2 == 0)
                goto INSN_18230986A
            endif

		    INSN_18230986A:

		    this.DestroyRoof()

		    INSN_182309879:
		    local2 += 1
		    local2 += 16
		    local2 += 12

		    System.Int32 length11 = this.Length

		    INSN_182309899:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofUpdateSystem/UpdateRoofsJob
	System.Void RespawnRoofs(Unity.Collections.NativeList`1<ProjectM.CastleBuilding.RoomRoofUpdateSystem/UpdateRoofsJob/RoofData> resultRoofsInAffectedFloors, Unity.Mathematics.int2 structureSize, Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.RoomRoofUpdateSystem/UpdateRoofsJob/StructureFloorData> floorDataArray, ProjectM.Roofs.RoofCategoryType category)
		ulong local5 = 0
		ulong local6 = 0

		System.Int32 length = resultRoofsInAffectedFloors.Length

		if (length > 0)

		    ProjectM.CastleBuilding.RoomRoofUpdateSystem/UpdateRoofsJob/RoofData item = resultRoofsInAffectedFloors.Item
		    System.Int32 local11 = structureSize.x
		    System.Single single = item.EastWallPos.z

		    System.Int32 coordinate = ProjectM.CastleBuilding.RoomRoofUpdateSystem/UpdateRoofsJob.GetCoordinate()

		    System.Boolean boolean = .TryGetValue(resultRoofsInAffectedFloors, local5) //(TKey key, TValue& item)

		    if (boolean == False)
		        ulong local19 = 0

		        [instruction error - managed method being called is null]
		    else
		    endif
            
		      = .

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)
                goto INSN_18230A171
            endif

		    T item2 = .Item
		      = .

		    INSN_18230A171:
		    ulong local23 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (item2 != 0)
                goto INSN_18230A217
            endif

		    System.Boolean boolean3 = .HasComponent(local5) //(Entity entity)

		    if (boolean3 == False)
                goto INSN_18230A217
            endif

		    T item3 = .Item
		      = .

		    System.Boolean boolean4 = .Equals()

		    if (boolean4 == False)
                goto INSN_18230A217
            endif

		    INSN_18230A217:
		    System.Int64 local30 = 1

		    .set_Item()

		    ProjectM.CastleBuilding.CastleRoom item4 = .Item

		    .set_Item(local6, item4) //(Entity entity, T value)

		    if (local30 == 0)
                goto INSN_18230A8B4
            endif
		    ulong local34 = 0

		    [instruction error - managed method being called is null]
		    ulong local35 = 0
		    System.Boolean local36 = item4.IsMissingWalls

		    [instruction error - managed method being called is null]

		    if (item4 != 0)
                goto INSN_18230A57C
            endif

		    System.Boolean boolean5 = .TryGetValue(local30, local35) //(TKey key, TValue& item)

		    if (boolean5 == False)
                goto INSN_18230A57C
            endif

		    Unity.Entities.Entity entity = .Instantiate()

		    [instruction error - managed method being called is null]
		    ulong local41 = 0
		      = entity.

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    .SetComponent<ProjectM.CastleBuilding.CastleFloorRoof>(entity, local41) //(Entity e, T component)
		    ulong local42 = 0

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    .SetComponent<ProjectM.CastleBuilding.CastleFloorRoof>(entity, local42) //(Entity e, T component)
		    ulong local43 = 0

		    Unity.Entities.Entity entity2 = .TrySpawnOrnament()

		    Unity.Entities.Entity entity3 = .TrySpawnOrnament()

		    Unity.Entities.Entity entity4 = .TrySpawnOrnament()

		    Unity.Entities.Entity entity5 = .TrySpawnOrnament()

		    [instruction error - managed method being called is null]
		      = entity5.

		    [instruction error - managed method being called is null]
		      = entity5.

		    [instruction error - managed method being called is null]
		      = entity5.

		    [instruction error - managed method being called is null]
		    ulong local56 = 0
		      = entity5.

		    entity4.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    entity4.SetComponent<ProjectM.CastleBuilding.CastleFloorRoof>(entity, local56) //(Entity e, T component)

		    INSN_18230A57C:
		    ulong local57 = 0

		    [instruction error - managed method being called is null]
		    System.Int32 local59 = entity5.Index

		    [instruction error - managed method being called is null]

		    if (entity5 == 0)
                goto INSN_18230A607
            endif

		    System.String string = System.String.Format("Invalid PrefabGUID {0} for RoofType {1}", entity5, entity5) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.LogError(string) //(Object message)

		    INSN_18230A607:

		    Unity.Entities.Entity entity6 = entity4.CreateEntity()

		    entity4.AssertEntitySpawnedWithinECB(entity6) //(Entity entity)

		    [instruction error - managed method being called is null]
		    ulong local69 = 0

		    [instruction error - managed method being called is null]
		    ulong local70 = 0

		    [instruction error - managed method being called is null]
		    ulong local71 = 0

		    [instruction error - managed method being called is null]
		    ulong local72 = 0

		    [instruction error - managed method being called is null]
		    ulong local73 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (entity6 == 0)
                goto INSN_18230A8AD
            endif

		    ..ctor()

		    [instruction error - managed method being called is null]
		      = entity6.

		    entity4.SetComponent<ProjectM.CastleBuilding.CastleFloorRoof>()

		    if ( == 0)
                goto INSN_18230A78E
            endif

		    INSN_18230A78E:

		    if ( == 0)
                goto INSN_18230A79C
            endif

		    INSN_18230A79C:
		    ulong local78 = 0

		    entity4.AssertEntitySpawnedWithinECB(entity6) //(Entity entity)

		    entity4.SetComponent<ProjectM.CastleBuilding.CastleFloorRoof>(entity6, local78) //(Entity e, T component)
		    ulong local83 = 0

		    entity4.AssertEntitySpawnedWithinECB(entity6) //(Entity entity)

		    entity4.SetComponent<ProjectM.CastleBuilding.CastleFloorRoof>(entity6, local83) //(Entity e, T component)

		    INSN_18230A8AD:

		    INSN_18230A8B4:
		    local6 += 1

		    System.Int32 length2 = resultRoofsInAffectedFloors.Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofUpdateSystem/UpdateRoofsJob
	Unity.Entities.Entity TrySpawnOrnament(ProjectM.PrefabGUID ornamentPrefabGUID, Unity.Entities.Entity roofEntity, Unity.Mathematics.float3 wallPos, ProjectM.CastleBuilding.CardinalDirection dir)
		System.Int32 local5 = ornamentPrefabGUID.GuidHash
		ulong local6 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (quaternion == 0)

		    System.Boolean boolean = .TryGetValue()

		    if (boolean != False)

		        ProjectM.Tiles.TileRotation ornamentRotation = ProjectM.CastleBuilding.CardinalDirectionExtensions.GetOrnamentRotation()
		        System.Int64 local13 = ornamentRotation * 90
		        System.Single local15 =  * 0.017453292

		        Unity.Entities.Entity entity = .Instantiate()

		        .AssertEntitySpawnedWithinECB(entity) //(Entity entity)
		        System.Single single = wallPos.z

		        [instruction error - managed method being called is null]

		        .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        [instruction error - managed method being called is null]

		        ..ctor(roofEntity) //(Entity parent)

		        .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        [instruction error - managed method being called is null]
		    else
		        ulong local27 = 0

		        [instruction error - managed method being called is null]
		    endif
            
		    return quaternion



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofUpdateSystem/UpdateRoofsJob
	System.Void CompileStructureData(Unity.Entities.Entity rootRoom, Unity.Collections.NativeHashSet`1<Unity.Entities.Entity> processedRooms, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.RoomRoofUpdateSystem/UpdateRoofsJob/StructureFloorData> floorDatas, Unity.Mathematics.int2& minFloorTile, Unity.Mathematics.int2& maxFloorTile)
		ulong local6 = 0
		System.Int32 96 = 96
		System.Int64 local8 = 100

		..ctor(local8, 96) //(Int32 capacity, Allocator allocator)
		System.Int64 local9 = 100

		..ctor(local9, 96) //(Int32 capacity, Allocator allocator)

		ProjectM.CastleBuilding.RoomUtility.FindAllConnectedRoomsForRoom()

		Unity.Collections.NativeArray`1<T> nativeArray = rootRoom.ToNativeArray()

		if (nativeArray > 0)
		    System.Void* local15 = nativeArray.m_Buffer

		    System.Boolean boolean = processedRooms.Add()

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)
                goto INSN_182308CEE
            endif

		    System.Boolean boolean3 = .HasComponent()

		    if (boolean3 == False)
                goto INSN_182308C92
            endif

		    System.Boolean boolean4 = .HasComponent()

		    ProjectM.CastleBuilding.CastleRoom item = .Item

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    if (boolean4 == False)

		        if (this.RequireWalls == boolean4)
		        else
		            System.Boolean local24 = "{il2cpp field on {'constant1' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0x2B0}" == 0
		        else
		            ulong local25 = 0
		        endif
                

		        .set_Item()

		        if (local25 == 0)
                    goto INSN_18230878F
                endif
		        ulong local26 = 0

		        System.Int32 length = .Length

		        if (length <= 0)
                    goto INSN_18230878F
                endif

		        T item3 = .Item
		          = .

		        System.Boolean boolean5 = .HasComponent()

		        if (boolean5 == False)
                    goto INSN_18230876B
                endif

		        T item4 = .Item

		        if (constant63 == 0)
                    goto INSN_182308788
                endif

		        INSN_18230876B:
		        local26 += 1

		        System.Int32 length2 = .Length

		        INSN_182308788:

		        INSN_18230878F:
		        ulong local32 = 0

		        System.Int32 length3 = .Length

		        if (length3 <= 0)
                    goto INSN_1823088CE
                endif

		        T item5 = .Item
		          = .

		        System.Boolean boolean6 = .HasComponent()

		        if (boolean6 == False)
                    goto INSN_1823088B3
                endif

		        T item6 = .Item
		          = .

		        System.Boolean boolean7 = .TryGetValue()

		        if (boolean7 == False)
                    goto INSN_18230886E
                endif

		        INSN_18230886E:

		        .set_Item()

		        INSN_1823088B3:
		        local32 += 1

		        System.Int32 length4 = .Length

		        INSN_1823088CE:
		        ulong local40 = 0

		        System.Int32 length5 = .Length

		        if (length5 <= 0)
                    goto INSN_182308C3B
                endif

		        T item7 = .Item
		          = .

		        System.Boolean boolean8 = .HasComponent()

		        if (boolean8 == False)
                    goto INSN_182308BC5
                endif
		        ulong local44 = 0

		        System.Boolean boolean9 = .HasComponent()

		        if (boolean9 == False)
                    goto INSN_182308A7E
                endif

		        T item8 = .Item
		        ulong local49 = 0
		          = .
		          = .

		        this.GetOrnament()

		        this.GetOrnament()

		        this.GetOrnament()

		        this.GetOrnament()

		        INSN_182308A7E:

		        T item9 = this.Item
		         += constant101
		        System.UInt64 local58 = (System.UInt64) this / 10
		        local58 += local58

		        local59.Add()

		        INSN_182308BC5:

		        System.String string = System.String.Format()

		        UnityEngine.Debug.LogError(string) //(Object message)
		        local40 += 1

		        System.Int32 length6 = .Length

		        INSN_182308C3B:
		         += 8

		        if (local40 == length6)
		        endif
                
		        return

		        INSN_182308C92:

		        System.String string2 = System.String.Format("Weird error, encountered room {0} that doesn't have floor buffer", nativeArray) //(String format, Object arg0)

		        UnityEngine.Debug.LogError(string2) //(Object message)

		        INSN_182308CEE:



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofUpdateSystem/UpdateRoofsJob
	System.Void GetOrnament(Unity.Entities.Entity wallEntity, ProjectM.Roofs.RoofCategoryOrnamentCustomization direction, ProjectM.Roofs.RoofCategoryOrnamentCustomization& roofCategory, ProjectM.CastleBuilding.RoomRoofUpdateSystem/UpdateRoofsJob/StructureFloorData/DirData& dirData)

		System.Boolean boolean = .HasComponent(wallEntity) //(Entity entity)

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent(wallEntity) //(Entity entity)

		    if (boolean2 != False)

		        ProjectM.CastleBuilding.WallRoofOrnament item = .Item

		        T item2 = .Item
		          = .

		        if (item == 0)
                    goto INSN_182309CFF
                endif
		    else
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofUpdateSystem/UpdateRoofsJob
	System.Void DestroyRoof(Unity.Entities.Entity roofFloor)

		System.Boolean boolean = .HasComponent(roofFloor) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		      = .

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        System.Boolean boolean3 = .HasComponent()

		        if (boolean3 != False)

		            ProjectM.Shared.DestroyUtility.Destroy()
		        endif
                
		        ulong local8 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]
		          = boolean2.

		        .set_Item()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofUpdateSystem/UpdateRoofsJob
	System.Void FloodFill(Unity.Collections.NativeArray`1<ProjectM.Roofs.RoofCategoryType> categories, Unity.Collections.NativeList`1<Unity.Mathematics.int2> points, Unity.Mathematics.int2 pt, Unity.Mathematics.int2 arraySize)
		pt += pt

		..ctor()

		.Add()

		System.Int32 length = .Length

		if (length != 0)

		    System.Int32 length2 = .Length
		    System.Int32 local9 = length2 - 1

		    Unity.Mathematics.int2 item = .Item
		    System.Int32 local11 = length2 - 1

		    .RemoveAt(local11) //(Int32 index)
		    System.Int32 local13 = item.x
		    System.Int32 local14 = item.x

		    System.Int32 coordinate = ProjectM.CastleBuilding.RoomRoofUpdateSystem/UpdateRoofsJob.GetCoordinate()
		    local14 = coordinate

		    if (constant18 == )
		    endif
            
		    ulong local16 = 0
		    item += 1
		    ulong local17 = 0

		    if (item >= )
                goto INSN_182309B9A
            endif
		    System.Int32 local19 = item.x
		    System.Int32 local20 = item.x

		    System.Int32 coordinate2 = ProjectM.CastleBuilding.RoomRoofUpdateSystem/UpdateRoofsJob.GetCoordinate()
		    local20 = coordinate2

		    if (coordinate2 != )
                goto INSN_182309B9A
            endif
		    local20.m_value = coordinate2

		    local20.Add()

		    if (local16 != 0)
                goto INSN_182309AF7
            endif

		    if (item <= 0)
                goto INSN_182309B19
            endif
		    System.Int32 local23 = item.x

		    System.Int32 coordinate3 = ProjectM.CastleBuilding.RoomRoofUpdateSystem/UpdateRoofsJob.GetCoordinate()

		    if (constant22 != )
                goto INSN_182309B19
            endif

		    coordinate3.Add()

		    INSN_182309AF7:
		    System.Int32 local26 = item.x

		    System.Int32 coordinate4 = ProjectM.CastleBuilding.RoomRoofUpdateSystem/UpdateRoofsJob.GetCoordinate()
		    coordinate3 = coordinate4

		    if (constant25 == )
                goto INSN_182309B19
            endif
		    ulong local28 = 0

		    INSN_182309B19:

		    if (local17 != 0)
                goto INSN_182309B6A
            endif

		    if (item >= local28)
                goto INSN_182309B8A
            endif
		    System.Int32 local30 = item.x

		    System.Int32 coordinate5 = ProjectM.CastleBuilding.RoomRoofUpdateSystem/UpdateRoofsJob.GetCoordinate()

		    if (constant27 != )
                goto INSN_182309B8A
            endif

		    coordinate5.Add()

		    INSN_182309B6A:

		    if (item >= coordinate5)
                goto INSN_182309B8A
            endif
		    System.Int32 local34 = item.x

		    System.Int32 coordinate6 = ProjectM.CastleBuilding.RoomRoofUpdateSystem/UpdateRoofsJob.GetCoordinate()
		    coordinate5 = coordinate6

		    if (constant29 == )
                goto INSN_182309B8A
            endif

		    INSN_182309B8A:
		    item += 1

		    INSN_182309B9A:

		    System.Int32 length3 = coordinate5.Length

		    if (length3 == 0)
		    endif
            

		    .Dispose()
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofUpdateSystem/UpdateRoofsJob
	static System.Boolean IsCorrectCategory(Unity.Collections.NativeArray`1<ProjectM.Roofs.RoofCategoryType> categories, System.Int32 x, System.Int32 y, System.Int32 structureWidth, ProjectM.Roofs.RoofCategoryType targetType)
		y = structureWidth
		x = y

		System.Int32 coordinate = ProjectM.CastleBuilding.RoomRoofUpdateSystem/UpdateRoofsJob.GetCoordinate(x, x, y) //(Int32 x, Int32 y, Int32 structureWidth)
		x = coordinate
		System.Boolean local7 = x == 
		return local7
		ulong local8 = 0
		return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofUpdateSystem/UpdateRoofsJob
	static System.Int32 GetCoordinate(System.Int32 x, System.Int32 y, System.Int32 structureWidth)
		System.Int32 local3 = y * structureWidth
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofUpdateSystem/UpdateRoofsJob
	static System.Void CalculateRoofsToSpawn(Unity.Mathematics.Random& random, Unity.Mathematics.int2 worldTileOffset, System.Int32 width, System.Int32 height, Unity.Collections.NativeArray`1<System.Boolean> floorsForRoom, Unity.Mathematics.int2 structureSize, Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.RoomRoofUpdateSystem/UpdateRoofsJob/StructureFloorData> structureFloorArray, Unity.Entities.DynamicBuffer`1<ProjectM.Roofs.RoofRootBlobElement> rootBlobs, Unity.Entities.DynamicBuffer`1<ProjectM.Roofs.RoofTileVariations> tileVariations, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.RoomRoofUpdateSystem/UpdateRoofsJob/RoofData> out_RoofsToSpawn)
		System.Int32 92 = 92
		System.Int32 92 = 92
		ulong local16 = 0

		if (height > 0)
		    ulong local18 = 0

		    if (width > 0)
		        System.Int32 local19 = local16 * width
		          = local19.

		        if (width < height)
		            local19 = width

		            if (constant16 != 0)
		                local18 += worldTileOffset

		                System.Int32 coordinate = ProjectM.CastleBuilding.RoomRoofUpdateSystem/UpdateRoofsJob.GetCoordinate()
		                System.Int32 -1 = 4294967295
		                System.Boolean local24 = local18 <= coordinate
		                System.Int32 1 = 1
		                System.Boolean local26 = 1 < coordinate
		                System.Int32 1 = 1
		                System.Boolean local28 = 1 < "{il2cpp field on {'constant1' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0x168}"
		                System.Int32 -1 = 4294967295
		                System.Boolean local30 = local16 <= "{il2cpp field on {'constant1' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0x168}"
		                System.Int32 local31 = width - 1

		                if (local26 != False)
		                    width += 1
		                else
		                endif
                        
		                System.Int64 local33 = 0xFFFFFFFF

		                if (local28 != False)
                            goto INSN_182307CF6
                        endif

		                INSN_182307CF6:

		                if (local30 == False)
                            goto INSN_182307D06
                        endif

		                INSN_182307D06:

		                if (local28 == local24)
                            goto INSN_182307D1D
                        endif
		                System.Int32 local34 = coordinate - 1
		                local34 += local18

		                INSN_182307D1D:

		                if (local28 == local26)
                            goto INSN_182307D36
                        endif
		                System.Int32 local36 = coordinate + 1
		                local36 += local18

		                INSN_182307D36:
		                System.Int64 local38 = 0xFFFFFFFF

		                if (local24 == local30)
                            goto INSN_182307D47
                        endif
		                local38 += local18

		                INSN_182307D47:

		                if (local26 == local30)
                            goto INSN_182307D59
                        endif
		                local30 += local18

		                INSN_182307D59:
		                System.Int64 local39 = 0xFFFFFFFF

		                if (local33 >= height)
                            goto INSN_182307D73
                        endif

		                INSN_182307D73:
		                ulong local40 = 0
		                System.Boolean local41 = local40 != 0

		                if (local17 >= height)
                            goto INSN_182307D94
                        endif

		                INSN_182307D94:
		                ulong local42 = 0
		                System.Boolean local43 = local42 != 0

		                if (local33 >= height)
                            goto INSN_182307DB1
                        endif

		                INSN_182307DB1:
		                ulong local44 = 0
		                System.Boolean local45 = local44 != 0

		                if (local32 >= height)
                            goto INSN_182307DD1
                        endif

		                INSN_182307DD1:
		                ulong local46 = 0
		                System.Boolean local47 = local46 != 0

		                if (local41 == False)
                            goto INSN_182307E03
                        endif

		                if (local41 == False)
                            goto INSN_182307E03
                        endif

		                if (local35 >= height)
                            goto INSN_182307E03
                        endif

		                INSN_182307E03:
		                ulong local48 = 0
		                System.Boolean local49 = local48 != 0

		                if (local41 == False)
                            goto INSN_182307E31
                        endif

		                if (local41 == False)
                            goto INSN_182307E31
                        endif

		                if (local38 >= height)
                            goto INSN_182307E31
                        endif

		                INSN_182307E31:
		                ulong local50 = 0
		                System.Boolean local51 = local50 != 0

		                if (local41 == False)
                            goto INSN_182307E67
                        endif

		                if (local41 == False)
                            goto INSN_182307E67
                        endif

		                if (local38 >= height)
                            goto INSN_182307E67
                        endif

		                INSN_182307E67:
		                ulong local52 = 0
		                System.Boolean local53 = local52 != 0

		                if (local41 == False)
                            goto INSN_182307E9C
                        endif

		                if (local41 == False)
                            goto INSN_182307E9C
                        endif

		                if (local39 >= height)
                            goto INSN_182307E9C
                        endif

		                INSN_182307E9C:
		                ulong local54 = 0
		                System.Boolean local55 = local54 != 0
		                System.Int64 local58 = 1
		                System.Boolean local60 = local41 == False
		                System.Boolean local61 = local41 == False
		                local41 = local60

		                System.Boolean boolean = .TryGetBlobTypes()

		                if (boolean == False)
                            goto INSN_1823081D9
                        endif

		                ProjectM.Roofs.RoofRootBlobElement item = .Item

		                if (item == 0)
                            goto INSN_18230812E
                        endif
		                item += item

		                ProjectM.Roofs.RoofTileVariations item2 = .Item
		                ProjectM.PrefabGUID local66 = item2.PrefabGUID

		                ProjectM.Terrain.OrthogonalRotation orthogonalRotation = ProjectM.Terrain.OrthogonalRotationExtension.AddRotation()

		                if ( == 0)
                            goto INSN_1823080B7
                        endif

		                INSN_1823080B7:
		                ulong local68 = 0

		                [instruction error - managed method being called is null]

		                if (local39 == 0)
                            goto INSN_1823080CE
                        endif

		                INSN_1823080CE:
		                ulong local69 = 0

		                [instruction error - managed method being called is null]

		                if ( == 0)
                            goto INSN_1823080E9
                        endif

		                INSN_1823080E9:
		                ulong local70 = 0

		                [instruction error - managed method being called is null]

		                if ( == 0)
                            goto INSN_182308104
                        endif

		                INSN_182308104:
		                ulong local71 = 0

		                [instruction error - managed method being called is null]

		                local71.Add()

		                INSN_18230812E:
		                ulong local72 = 0

		                [instruction error - managed method being called is null]
		                ulong local73 = 0

		                [instruction error - managed method being called is null]
		                ulong local75 = 0

		                [instruction error - managed method being called is null]
		                ulong local76 = 0

		                [instruction error - managed method being called is null]
		                ulong local77 = 0

		                [instruction error - managed method being called is null]

		                local77.Add()

		                INSN_1823081D9:

		                ProjectM.Roofs.TileBlobType tileBlobType = .ToBlobType()

		                System.String string = System.String.Format("Invalid Configuration {0}", tileBlobType) //(String format, Object arg0)

		                UnityEngine.Debug.Log(string) //(Object message)
		            endif
                    
		            local18 += 1
		        endif
                
		        local16 += 1
		    endif
            
		    return


