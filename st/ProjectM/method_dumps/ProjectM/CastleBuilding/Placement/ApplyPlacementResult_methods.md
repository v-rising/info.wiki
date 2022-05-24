Type: ApplyPlacementResult


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.ApplyPlacementResult
	static ProjectM.CastleBuilding.Placement.ApplyPlacementResult/ApplyResult Execute(ProjectM.CastleBuilding.Placement.PlacementResult& placementResult, System.Nullable`1<ProjectM.ControlledBy> controlledBy, ProjectM.CastleBuilding.Placement.ApplyPlacementResult/JobData jobData)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 2 = 2

		..ctor(local4, 2) //(Int32 capacity, Allocator allocator)
		  = jobData.

		ProjectM.CastleBuilding.Placement.ApplyPlacementResult.CreateTileModels()

		ProjectM.CastleBuilding.Placement.ApplyPlacementResult.MoveTileModels()

		ProjectM.CastleBuilding.Placement.ApplyPlacementResult.SetupAttachments()

		ProjectM.CastleBuilding.Placement.ApplyPlacementResult.DestroyTileModels()
		  = controlledBy.

		Unity.Collections.NativeArray`1<T> nativeArray = Unity.Collections.NativeList`1.op_Implicit()

		.AddRange()
		  = controlledBy.

		Unity.Collections.NativeArray`1<T> nativeArray2 = Unity.Collections.NativeList`1.op_Implicit()

		.AddRange()
		placementResult.HasResult = local3
		return placementResult



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.ApplyPlacementResult
	static System.Void CreateTileModels(ProjectM.CastleBuilding.Placement.ApplyPlacementResult/JobData& jobData, ProjectM.CastleBuilding.Placement.PlacementResult& result, System.Nullable`1<ProjectM.ControlledBy> controlledBy, Unity.Collections.NativeHashMap`2<System.Int32,Unity.Entities.Entity> entityIdFromCreateDataIndex)
		ulong local5 = 0
		ulong local6 = 0

		System.Int32 length = local6.Length

		if (length > 0)

		    T item = local6.Item
		      = .
		    local6.m_value = constant53
		      = .
		    local6. = 
		      = .
		    local6. = constant53
		      = .
		    local6. = 
		      = .
		    local6. = constant53
		      = .
		    local6. = 
		      = .
		    local6. = constant53
		      = .
		    local6. = 
		      = .
		    local6. = constant53
		      = .
		      = .
		    local6. = 
		      = .
		    local6. = constant53
		    local6. = item
		      = .
		    local6.m_value = constant54
		      = .
		    local6. = 
		      = .
		    local6. = constant54
		      = .
		    local6. = 
		      = .
		    local6. = constant54
		      = .
		    local6. = 
		      = .
		    local6. = constant54
		      = .
		    local6. = 
		      = .
		    local6. = constant54
		      = .
		    local6. = 
		    local6. = constant54
		    local6. = item

		    Unity.Entities.Entity entity = .Instantiate()

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		    if (boolean != False)

		        .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        [instruction error - managed method being called is null]
		    endif
            

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		    if (boolean2 == False)
                goto INSN_184935DEB
            endif
		    Unity.Entities.Entity castleTeamPrefab = jobData.CastleTeamPrefab

		    Unity.Entities.Entity entity2 = .Instantiate(castleTeamPrefab) //(Entity e)

		    ..ctor(entity2) //(Entity value)

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]
		    ulong local22 = 0

		    ..ctor(entity) //(Entity parent)

		    if ( == local22)
                goto INSN_184935D53
            endif

		    T value = .Value
		      = .

		    .AddAllies()

		    INSN_184935D53:

		    [instruction error - managed method being called is null]
		      = .

		    .AssertEntitySpawnedWithinECB(entity2) //(Entity entity)

		    [instruction error - managed method being called is null]

		    INSN_184935DEB:
		    ulong local27 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (value == 0)
                goto INSN_18493618C
            endif

		    System.Boolean boolean3 = .HasComponent()

		    if (boolean3 != False)
                goto INSN_184935E98
            endif

		    [instruction error - managed method being called is null]
		      = boolean3.

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    INSN_184935E98:

		    [instruction error - managed method being called is null]
		      = boolean3.

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    System.Boolean boolean4 = .HasComponent(entity) //(Entity entity)

		    if (boolean4 == False)
                goto INSN_184935FE5
            endif

		    System.Boolean boolean5 = .HasComponent(entity) //(Entity entity)

		    if (boolean5 != False)
                goto INSN_184935FE5
            endif

		    T item2 = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		    item2 += 1

		    .set_Item(entity, entity) //(Entity entity, T value)

		    INSN_184935FE5:

		    System.Boolean boolean6 = .HasComponent(entity) //(Entity entity)

		    if (boolean6 == False)
                goto INSN_1849360A0
            endif

		    T item3 = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		    item3 += 1

		    .set_Item(entity, entity) //(Entity entity, T value)

		    INSN_1849360A0:

		    System.Boolean boolean7 = .HasComponent(entity) //(Entity entity)

		    if (boolean7 == False)
                goto INSN_18493618C
            endif

		    T item4 = .Item
		      = .
		      = .
		      = .
		      = .
		      = .

		    ProjectM.CastleLimited item5 = .Item

		    if (item5 == 3)
                goto INSN_184936134
            endif

		    if (item5 == 2)
                goto INSN_18493612C
            endif

		    if (item5 != 1)
                goto INSN_18493613A
            endif

		    INSN_18493612C:

		    INSN_184936134:

		    INSN_18493613A:

		    .set_Item()

		    INSN_18493618C:

		    System.Boolean boolean8 = .HasComponent(entity) //(Entity entity)

		    System.Boolean boolean9 = .HasComponent(entity) //(Entity entity)
		    System.Int64 local44 = 0

		    System.Boolean boolean10 = .HasComponent(entity) //(Entity entity)

		    if (boolean10 == False)
                goto INSN_1849365C4
            endif

		    ProjectM.CastleAreaRequirement item6 = .Item

		    if (item6 != 1)
                goto INSN_1849365C4
            endif
		    ulong local47 = 0

		    System.Boolean isValid = .IsValid()

		    if (isValid != False)
                goto INSN_1849362F4
            endif

		    if ( != isValid)
                goto INSN_1849362F4
            endif

		    System.Boolean boolean11 = .HasComponent(local47) //(Entity entity)

		    if (boolean11 == False)
                goto INSN_18493626D
            endif

		    ProjectM.PrefabGUID item7 = .Item

		    INSN_18493626D:
		    ulong local51 = 0

		    [instruction error - managed method being called is null]

		    System.String string = System.String.Format("Invalid CastleArea for TileModel that RequiresCastleAreaOwnership in ApplyPlacementResult! Prefab: {0}, Translation: {1}", item7, item7) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.LogError(string) //(Object message)

		    INSN_1849362F4:

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    if ( != 0)
                goto INSN_184936355
            endif

		    INSN_184936355:

		    if (local44 == 0)
                goto INSN_184936843
            endif
		    ulong local57 = 0
		    Unity.Collections.NativeHashMap`2<ProjectM.CastleBuilding.CastleArea,Unity.Entities.Entity> teamsFromCastleArea = jobData.TeamsFromCastleArea

		    System.Boolean boolean12 = ProjectM.CastleBuilding.CastleArea.TryGetTeamForCastleArea()

		    if (boolean12 != False)
                goto INSN_18493655F
            endif
		    ulong local60 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean12 == False)
                goto INSN_184936472
            endif

		    System.Boolean boolean13 = .HasComponent(entity) //(Entity entity)

		    if (boolean13 == False)
                goto INSN_184936472
            endif

		    T item8 = .Item

		    System.Boolean boolean14 = .TryGetSyncedEntity(local6) //(Entity& entity)

		    if (boolean14 == False)
                goto INSN_184936472
            endif
		    ulong local66 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean14 == False)
                goto INSN_184936472
            endif

		    INSN_184936472:

		    if ( != 0)
                goto INSN_1849364E5
            endif

		    System.String string2 = System.String.Format("Found no team for castle area {0} when creating new TileModel!", boolean14) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string2) //(Object message)

		    INSN_1849364E5:

		    T value2 = .Value
		      = .

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    INSN_18493655F:

		    ..ctor(local6) //(Entity value)

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    INSN_1849365C4:

		    if (constant153 == 0)
                goto INSN_18493683E
            endif
		    ulong local75 = 0

		    [instruction error - managed method being called is null]
		    ulong local76 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (value2 == 0)
                goto INSN_18493668D
            endif

		    System.Boolean boolean15 = .HasComponent()

		    if (boolean15 == False)
                goto INSN_18493668D
            endif

		    T item9 = .Item

		    System.Boolean boolean16 = .TryGetSyncedEntity(local6) //(Entity& entity)

		    if (boolean16 == False)
                goto INSN_18493668D
            endif
		    ulong local82 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    INSN_18493668D:
		    ulong local84 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean16 != False)
                goto INSN_1849367DE
            endif

		    if ( == boolean16)
                goto INSN_18493676E
            endif

		    if ( != 2)
                goto INSN_18493676E
            endif
		    ulong local86 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean16 == False)
                goto INSN_18493676E
            endif

		    System.Boolean boolean17 = .HasComponent(local6) //(Entity entity)

		    if (boolean17 == False)
                goto INSN_184936843
            endif

		    T item10 = .Item
		      = .

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    INSN_18493676E:

		    T value3 = .Value
		      = .

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    INSN_1849367DE:

		    ..ctor()

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    INSN_18493683E:

		    INSN_184936843:

		    System.Boolean boolean18 = .HasComponent(entity) //(Entity entity)

		    if (boolean18 == False)
                goto INSN_184936989
            endif

		    System.Boolean boolean19 = .HasComponent(entity) //(Entity entity)

		    if (boolean19 != False)
                goto INSN_18493690E
            endif

		    ProjectM.ControlledBy value4 = .Value

		    [instruction error - managed method being called is null]
		      = value4.

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    INSN_18493690E:

		    T value5 = .Value

		    [instruction error - managed method being called is null]
		      = .

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    INSN_184936989:

		    System.Boolean boolean20 = .HasComponent(entity) //(Entity entity)

		    if (boolean20 == False)
                goto INSN_184936AFB
            endif

		    ProjectM.BlueprintData item11 = .Item
		    Unity.Entities.Entity networkedSequencePrefab = jobData.NetworkedSequencePrefab

		    Unity.Entities.Entity entity3 = .Instantiate(networkedSequencePrefab) //(Entity e)



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.ApplyPlacementResult
	static System.Void MoveTileModels(ProjectM.CastleBuilding.Placement.ApplyPlacementResult/JobData& jobData, ProjectM.CastleBuilding.Placement.PlacementResult& result)
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData> tileModelsToMove = result.TileModelsToMove
		ulong local3 = 0
		ulong local4 = 0

		System.Int32 length = .Length

		if (length > 0)
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData> tileModelsToMove2 = result.TileModelsToMove

		    T item = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		    item. = constant28
		      = .
		    item. = 
		      = .
		    item. = constant28
		      = .
		    item. = 
		      = .
		    item. = constant28
		      = .
		    item. = 
		      = .
		    item. = constant28
		      = .
		    item. = 
		      = .
		    item. = constant28
		    item. = 

		    .set_Item()

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        .set_Item()
		    endif
            

		    .set_Item()

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)
                goto INSN_1849376FE
            endif

		    ProjectM.StaticTransformCompatible item2 = .Item

		    .set_Item()

		    INSN_1849376FE:

		    System.Boolean boolean3 = .HasComponent()

		    if (boolean3 == False)
                goto INSN_184937879
            endif

		    ProjectM.BlueprintData item3 = .Item
		    Unity.Entities.Entity networkedSequencePrefab = jobData.NetworkedSequencePrefab

		    Unity.Entities.Entity entity = .Instantiate(networkedSequencePrefab) //(Entity e)

		    [instruction error - managed method being called is null]
		      = entity.

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    INSN_184937879:
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData> tileModelsToMove3 = result.TileModelsToMove
		    local4 += 1

		    System.Int32 length2 = .Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.ApplyPlacementResult
	static System.Void SetupAttachments(ProjectM.CastleBuilding.Placement.ApplyPlacementResult/JobData& jobData, ProjectM.CastleBuilding.Placement.PlacementResult& result, Unity.Collections.NativeHashMap`2<System.Int32,Unity.Entities.Entity> entityIdFromCreateDataIndex)
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 80 = 80
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> local6 = result.TileModelsToDetach
		ulong local7 = 0

		System.Int32 local8 = .Length

		if (local8 > 0)
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> local9 = result.TileModelsToDetach

		    T local10 = .Item

		    System.Boolean local12 = .HasComponent()

		    if (local12 == False)
		        ulong local13 = 0

		        UnityEngine.Debug.LogError("Parent does not exists when cleaning up CastleBuildingAttachments!") //(Object message)
		    else

		        Unity.Entities.DynamicBuffer`1<T> local14 = .Item

		        System.Int32 local15 = .Length

		        if (local15 > 0)

		            T local16 = .Item
		            ulong local17 = 0
		              = .

		            [instruction error - managed method being called is null]

		            if (local16 == 0)
		                local4 += 1

		                System.Int32 local18 = .Length
		            else

		                .RemoveAt(local4) //(Int32 index)
		            endif
                    

		            System.Boolean local19 = .HasComponent()

		            if (local19 != False)
                        goto INSN_184937D39
                    endif
		            ulong local20 = 0

		            UnityEngine.Debug.LogError("Child does not exists when cleaning up CastleBuildingAttachments!") //(Object message)

		            INSN_184937D39:

		            Unity.Entities.DynamicBuffer`1<T> local21 = .Item

		            System.Int32 local22 = .Length

		            if (local22 <= 0)
                        goto INSN_184937DD2
                    endif

		            T local23 = .Item
		            ulong local24 = 0
		              = .

		            [instruction error - managed method being called is null]

		            if (local23 != 0)
                        goto INSN_184937DC4
                    endif
		            local4 += 1

		            System.Int32 local25 = .Length

		            INSN_184937DC4:

		            .RemoveAt(local4) //(Int32 index)

		            INSN_184937DD2:
		            ulong local26 = 0

		            Unity.Entities.Entity local28 = .CreateEntity()
		            ulong local29 = 0

		            .AssertEntitySpawnedWithinECB(local28) //(Entity entity)

		            [instruction error - managed method being called is null]
		            local4 += 1

		            System.Int32 local30 = .Length
		        endif
                
		        ulong local31 = 0
		        System.Int32 2 = 2

		        ..ctor(local31, 2) //(Int32 capacity, Allocator allocator)
		        ulong local32 = 0
		        System.Int32 2 = 2

		        ..ctor(local32, 2) //(Int32 capacity, Allocator allocator)
		        Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.AttachTileModelData> local33 = result.TileModelsToAttach

		        System.Int32 local34 = .Length

		        if (local34 <= 0)
                    goto INSN_1849381E4
                endif
		        Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.AttachTileModelData> local35 = result.TileModelsToAttach

		        T local36 = .Item
		        ulong local37 = 0
		          = .
		          = .
		          = .
		          = .
		          = .

		        Unity.Entities.Entity local40 = ProjectM.CastleBuilding.Placement.ApplyPlacementResult.GetEntityId()
		        ulong local41 = 0

		        Unity.Entities.Entity local43 = ProjectM.CastleBuilding.Placement.ApplyPlacementResult.GetEntityId()
		        ulong local44 = 0

		        [instruction error - managed method being called is null]
		        ulong local45 = 0

		        [instruction error - managed method being called is null]

		        if (local43 != 0)
                    goto INSN_18493805F
                endif
		        ulong local46 = 0

		        [instruction error - managed method being called is null]
		        ulong local47 = 0

		        [instruction error - managed method being called is null]

		        if (local43 != 0)
                    goto INSN_18493805F
                endif

		        local43.Add(local43, local40) //(TKey key, TValue item)

		        local43.Add(local40, local43) //(TKey key, TValue item)
		        ulong local48 = 0

		        Unity.Entities.Entity local49 = .CreateEntity()

		        INSN_18493805F:
		        System.Int64 local50 = 4
		        System.Object[] local51 = new System.Object[4]
		        local51[0] = local51
		        local51[1] = local51
		        local51[2] = local51
		        local51[3] = local51
		        ulong local52 = 0

		        System.String local53 = System.String.Format("Child or parent was null when trying to attach it to a TileModel! Child: {0},{1}, Parent: {2},{3}", local51) //(String format, Object[] args)
		        ulong local54 = 0

		        UnityEngine.Debug.LogError(local53) //(Object message)
		        local4 += 1
		        System.Object local55 = local51[12]

		        System.Int32 local56 = local53.Length

		        INSN_1849381E4:
		        System.Int64 local57 = 2

		        NativeHashMapExtensions.GetUniqueKeyArray<Unity.Entities.Entity, Unity.Entities.Entity>()

		        if ( <= local4)
                    goto INSN_18493831D
                endif
		        System.Object local59 = local51[local4]

		        Unity.Entities.DynamicBuffer`1<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer> local60 = .AddBuffer<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer>()

		        Unity.Collections.NativeMultiHashMap`2/Enumerator<TKey,TValue> local61 = .GetValuesForKey()
		          = local61.



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.ApplyPlacementResult
	static Unity.Entities.Entity GetEntityId(ProjectM.CastleBuilding.Placement.PlacementEntityId childEntityToAttach, Unity.Collections.NativeHashMap`2<System.Int32,Unity.Entities.Entity> entityIdFromCreateDataIndex)
		ulong local2 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if ( == 0)

		    if ( != null)

		        System.Int32 value = .Value

		        Unity.Entities.Entity item = entityIdFromCreateDataIndex.Item
		        return item
		    endif
            
		    return local7
		endif
        
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor("CreateTileModelDataIndex.HasValue == false") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.ApplyPlacementResult
	static System.Void DestroyTileModels(ProjectM.CastleBuilding.Placement.ApplyPlacementResult/JobData& jobData, ProjectM.CastleBuilding.Placement.PlacementResult& result)
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> tileModelsToDestroy = result.TileModelsToDestroy
		ulong local3 = 0

		System.Int32 length = .Length

		if (length > 0)
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> tileModelsToDestroy2 = result.TileModelsToDestroy

		    T item = .Item

		    .SetComponent<ProjectM.PlacementDestroyData>()
		    ulong local8 = 0

		    if (item != 0)

		        System.Boolean boolean = .HasComponent()

		        if (boolean != False)

		            T item2 = .Item
		            System.Boolean local12 =  == 1

		            .set_Item()
		        endif
                
		    endif
            
		    System.Boolean local13 =  == 1

		    if (local8 == local13)
                goto INSN_184936E57
            endif

		    INSN_184936E57:

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)
                goto INSN_184936FD6
            endif

		    T item3 = .Item
		      = .

		    System.Boolean boolean3 = .HasComponent()

		    if (boolean3 == False)
                goto INSN_184936FD6
            endif

		    T item4 = .Item
		      = .
		      = .
		      = .
		      = .
		      = .

		    System.Boolean boolean4 = .HasComponent()

		    if (boolean4 == False)
                goto INSN_184936F25
            endif

		    INSN_184936F25:

		    System.Boolean boolean5 = .HasComponent()

		    if (boolean5 == False)
                goto INSN_184936F49
            endif

		    INSN_184936F49:

		    System.Boolean boolean6 = .HasComponent()

		    if (boolean6 == False)
                goto INSN_184936F98
            endif

		    ProjectM.CastleLimited item5 = .Item

		    if (item5 == 3)
                goto INSN_184936F94
            endif

		    if (item5 == 2)
                goto INSN_184936F8E
            endif

		    if (item5 != 1)
                goto INSN_184936F98
            endif

		    INSN_184936F8E:

		    INSN_184936F94:

		    INSN_184936F98:

		    .set_Item()

		    INSN_184936FD6:

		    if (item5 != 1)
                goto INSN_184936FFF
            endif
		    EntityCommandBufferSafe destroyCommandBuffer = jobData.DestroyCommandBuffer

		    ProjectM.Shared.DestroyUtility.Destroy()

		    INSN_184936FFF:

		    System.Boolean boolean7 = .HasComponent()

		    if (boolean7 != False)
                goto INSN_18493703B
            endif

		    .AddComponent<ProjectM.DestroyAfterDurationCounter>()

		    INSN_18493703B:
		    local3 += 1
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> tileModelsToDestroy3 = result.TileModelsToDestroy

		    System.Int32 length2 = .Length
		endif
        
		return


