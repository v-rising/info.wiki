Type: UpdateJob


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionUpdateSystem/UpdateJob
	System.Void Execute()
		ulong local1 = 0
		ulong local2 = 0

		System.Int32 length = .Length
		System.Int64 local4 = 24

		if (local4 > 0)

		    while (local2 < 24)

		        T item = local4.Item

		        while (local2 <= 24)

		            System.Boolean boolean = .HasComponent()

		            if (boolean != False)

		                T item2 = .Item
		                  = .
		                  = .

		                Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		                Unity.Entities.DynamicBuffer`1<T> item4 = .Item

		                Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		                System.Int32 length2 = .Length

		                ..ctor()

		                System.Int32 length3 = .Length

		                ..ctor()

		                System.Int32 length4 = .Length

		                ..ctor()

		                System.Int32 length5 = .Length
		                System.Int64 local19 = 1
		                System.UInt32 local21 = local19 + 1

		                ..ctor()

		                System.Int32 length6 = .Length

		                if (length6 > 0)

		                    T item6 = .Item

		                    if ( == 0)

		                        if ( <= 0)

		                            .Add()
		                        else
		                            local2 += 1

		                            .Add()

		                            .Add()
		                        endif
                                
		                         += 1

		                        System.Int32 length7 = .Length
		                    endif
                            

		                    ..ctor()

		                    System.Int32 length8 = .Length

		                    if (length8 <= 0)
                                goto INSN_181C251CA
                            endif

		                    T item7 = .Item
		                    ulong local28 = 0
		                      = .

		                    System.Int32 length9 = .Length

		                    if (length9 <= 0)
                                goto INSN_181C25173
                            endif

		                    System.Int32 item8 = .Item

		                    System.Single item9 = .Item

		                    if (local2 == item8)
                                goto INSN_181C251AA
                            endif

		                    T item10 = .Item
		                      = .

		                    if (item9 >= constant87)
                                goto INSN_181C251AA
                            endif
		                    local28 += 1

		                    System.Int32 length10 = .Length

		                    INSN_181C25173:

		                    .Add()

		                    INSN_181C251AA:
		                    local2 += 1

		                    System.Int32 length11 = .Length

		                    INSN_181C251CA:
		                    ulong local36 = 0

		                    System.Int32 length12 = .Length

		                    if (length12 <= 0)
                                goto INSN_181C25533
                            endif

		                    System.Int32 item11 = .Item

		                    T item12 = .Item

		                    System.Int32 length13 = .Length

		                    if (length13 == 0)
                                goto INSN_181C2551B
                            endif

		                    System.Boolean boolean2 = this.TryGetRandomSpawnTable()

		                    if (boolean2 == False)
                                goto INSN_181C2551B
                            endif

		                    System.Boolean boolean3 = .TryGetValue()

		                    if (boolean3 == False)
                                goto INSN_181C2551B
                            endif

		                    System.Int32 length14 = .Length
		                    Unity.Mathematics.Random random = this.Random
		                    System.UInt32 local46 = random.state
		                    this.Random = local46
		                    System.UInt32 local47 = random.state
		                    System.UInt32 local48 = local47 * length14

		                    T item13 = local48.Item
		                    System.Int64 local50 = 1
		                      = .
		                    System.UInt32 local51 = local50 + 1

		                    local48..ctor()

		                    System.Boolean boolean4 = this.TryFindValidSpawnPositions()

		                    if (boolean4 == False)
                                goto INSN_181C25521
                            endif

		                    if (local2 <= 0)
                                goto INSN_181C25453
                            endif
		                    Unity.Entities.Entity eventPrefab = this.EventPrefab
		                    ulong local56 = 0

		                    Unity.Entities.Entity entity = .Instantiate(eventPrefab) //(Entity e)
		                    local36 += 1
		                    System.Int32 12 = 12
		                    ulong local58 = 0

		                    INSN_181C25453:
		                    local2 += 1

		                    this.RemoveAvailableSpawnPoint()

		                    .set_Item(item11, local56) //(Int32 index, T value)
		                    local36 += 1

		                    System.Int32 length15 = .Length

		                    INSN_181C2551B:

		                    INSN_181C25521:

		                    INSN_181C25533:

		                    .set_Item()
		                endif
                        
		                local2 += 1
		            endwhile
                    
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionUpdateSystem/UpdateJob
	System.Boolean TryFindValidSpawnPositions(Unity.Entities.Entity prefab, Unity.Collections.NativeArray`1<Unity.Mathematics.float3> spawnPositionsToFill, Unity.Mathematics.float3 spawnPoint)

		System.Boolean boolean = .HasComponent(prefab) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		      = .
		endif
        
		System.Single single = spawnPoint.z

		ProjectM.Terrain.SpawnPointUtilities.FillAndSpreadOutPointsAroundCenter()
		System.Int32 m_Length = spawnPositionsToFill.m_Length

		if (m_Length <= 0)
            goto INSN_181C25B59
        endif
		ulong local10 = 0
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean isValidSpawnPosition = this.IsValidSpawnPosition()

		if (isValidSpawnPosition == False)
            goto INSN_181C25B80
        endif
		local10 += 1
		 += 12

		INSN_181C25B59:
		System.Int64 local12 = 1
		return local12

		INSN_181C25B80:



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionUpdateSystem/UpdateJob
	System.Boolean IsValidSpawnPosition(Unity.Mathematics.float3 pos, Unity.Entities.Entity prefab, System.Single prefabMapCollisionRadius)

		System.Boolean boolean = .HasComponent(prefab) //(Entity entity)

		if (boolean != False)
		    ulong local7 = 0

		    [instruction error - managed method being called is null]
		    ulong local8 = 0
		    Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity

		    [instruction error - managed method being called is null]
		    System.Single single = pos.z

		    ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation operation = ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation.Create()

		    ProjectM.CastleBuilding.Placement.PlacementResult result = ProjectM.CastleBuilding.Placement.GetPlacementResult.GetResult()
		    single.m_value = constant23
		    System.Boolean has_value = result.UserTeam.has_value
		    single. = has_value
		      = result.
		    single. = constant23
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData> tileModelsToCreate = result.TileModelsToCreate
		    single. = tileModelsToCreate
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData> tileModelsToMove = result.TileModelsToMove
		    single. = tileModelsToMove
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.BlockedTileModelData> tileModelsToBlock = result.TileModelsToBlock
		    single. = tileModelsToBlock
		    Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.TileModelBlockReasonData> blockReasonsPerBlockedTileModel = result.BlockReasonsPerBlockedTileModel
		    single. = blockReasonsPerBlockedTileModel
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> tileModelsToDestroy = result.TileModelsToDestroy
		    single. = tileModelsToDestroy
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.AttachTileModelData> tileModelsToAttach = result.TileModelsToAttach
		    single. = tileModelsToAttach
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> tileModelsToDetach = result.TileModelsToDetach
		    single. = tileModelsToDetach

		    System.Int32 length = single.Length

		    System.Int32 length2 = single.Length

		    if (length2 == 0)
                goto INSN_181C2588B
            endif

		    single.Dispose()
		endif
        
		return True

		INSN_181C2588B:

		.Dispose()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionUpdateSystem/UpdateJob
	System.Boolean TryGetRandomSpawnTable(System.Int32 currentActiveSpawnPoints, Unity.Collections.NativeArray`1<System.Int32> activePointsByGroup, Unity.Entities.DynamicBuffer`1<ProjectM.SpawnGroupBuffer>& spawnGroups, System.Int32& spawnGroupIndex, ProjectM.SpawnGroup_SpawnTableBuffer& spawnTableInstance)
		ulong local7 = 0

		System.Boolean boolean = this.TryGetNextSpawnGroupIndex()

		if (boolean != False)

		    T item = this.Item

		    ProjectM.SpawnGroupData item2 = .Item

		    Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		    System.Int32 length = .Length

		    if (length != 0)
		        Unity.Mathematics.Random random = this.Random
		        System.UInt32 local15 = random.state
		        System.Single local16 =  * 10
		        System.UInt32 local17 = random.state
		        this.Random = local15

		        System.Int32 length2 = local17.Length

		        if (length2 > 0)

		            T item4 = local17.Item

		            if (length2 < 0)
		                local7 += 1

		                System.Int32 length3 = local17.Length
		            endif
                    

		            System.Int32 length4 = local17.Length

		            System.Int32 length5 = local17.Length
		            System.Int32 local25 = length5 - 1

		            T item5 = local17.Item
		            item5. = constant29
		            return True
		        endif
                
		        ulong local27 = 0
		        length.m_value = local27
		        length. = local27
		    endif
            
		    ulong local29 = 0
		    boolean.m_value = local29
		    boolean. = local29



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionUpdateSystem/UpdateJob
	System.Boolean TryGetNextSpawnGroupIndex(System.Int32 currentActiveSpawnPoints, Unity.Collections.NativeArray`1<System.Int32> activePointsByGroup, Unity.Entities.DynamicBuffer`1<ProjectM.SpawnGroupBuffer>& spawnGroups, System.Int32& targetSpawnGroupIndex)
		ulong local6 = 0
		System.Int32 2 = 2

		..ctor(2) //(Allocator allocator)
		ulong local7 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		      = .

		    if (currentActiveSpawnPoints != 0)
		    endif
            

		    if (local7 >= )
                goto INSN_181C25CF9
            endif

		    .Add()

		    INSN_181C25CF9:
		    local6 += 1
		    local6 += 4

		    System.Int32 length2 = .Length
		endif
        

		System.Int32 length3 = .Length

		if (length3 != 0)
            goto INSN_181C25DE1
        endif

		System.Int32 length4 = .Length

		if (length4 <= 0)
            goto INSN_181C25F28
        endif

		T item2 = .Item
		  = .

		.Add()
		local6 += 1

		System.Int32 length5 = .Length

		INSN_181C25DE1:

		if (local6 == length5)
            goto INSN_181C25F28
        endif

		System.Int32 length6 = .Length

		if (length6 == 0)
            goto INSN_181C25F28
        endif
		Unity.Mathematics.Random random = this.Random
		System.UInt32 local19 = random.state
		System.Single local20 = local7 * 10
		System.UInt32 local21 = random.state
		this.Random = local19

		System.Int32 length7 = local21.Length

		if (length7 <= 0)
            goto INSN_181C25EE1
        endif

		ProjectM.SpawnRegionUpdateSystem/UpdateJob/FreeSpawnGroupRatio item3 = local21.Item

		if (length7 >= 0)
            goto INSN_181C25EE1
        endif
		local6 += 1

		System.Int32 length8 = local21.Length

		INSN_181C25EE1:

		System.Int32 length9 = local21.Length

		System.Int32 length10 = local21.Length
		System.Int32 local30 = length10 - 1

		ProjectM.SpawnRegionUpdateSystem/UpdateJob/FreeSpawnGroupRatio item4 = local21.Item
		local21.m_value = item4
		System.Int64 local32 = 1

		INSN_181C25F28:
		local32.m_value = local30
		ulong local33 = 0
		return local33



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionUpdateSystem/UpdateJob
	System.Void RemoveAvailableSpawnPoint(System.Int32 index, Unity.Collections.NativeList`1<ProjectM.SpawnRegionUpdateSystem/UpdateJob/AvailableSpawnPoint> availableSpawnPoints, System.Single squaredBlockingRadius)

		T item = .Item

		availableSpawnPoints.RemoveAtSwapBack(index) //(Int32 index)
		ulong local6 = 0

		System.Int32 length = availableSpawnPoints.Length

		if (length > 0)

		    T item2 = .Item
		      = .

		    availableSpawnPoints.RemoveAtSwapBack(local6) //(Int32 index)
		    local6 += 1

		    System.Int32 length2 = availableSpawnPoints.Length
		endif
        
		return


