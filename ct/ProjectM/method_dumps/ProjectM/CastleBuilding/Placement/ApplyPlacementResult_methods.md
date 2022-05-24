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
                goto INSN_1822CF8FB
            endif
		    Unity.Entities.Entity castleTeamPrefab = jobData.CastleTeamPrefab

		    Unity.Entities.Entity entity2 = .Instantiate(castleTeamPrefab) //(Entity e)

		    ..ctor(entity2) //(Entity value)

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]
		    ulong local22 = 0

		    ..ctor(entity) //(Entity parent)

		    if ( == local22)
                goto INSN_1822CF863
            endif

		    T value = .Value
		      = .

		    .AddAllies()

		    INSN_1822CF863:

		    [instruction error - managed method being called is null]
		      = .

		    .AssertEntitySpawnedWithinECB(entity2) //(Entity entity)

		    [instruction error - managed method being called is null]

		    INSN_1822CF8FB:
		    ulong local27 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (value == 0)
                goto INSN_1822CFC9C
            endif

		    System.Boolean boolean3 = .HasComponent()

		    if (boolean3 != False)
                goto INSN_1822CF9A8
            endif

		    [instruction error - managed method being called is null]
		      = boolean3.

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    INSN_1822CF9A8:

		    [instruction error - managed method being called is null]
		      = boolean3.

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    System.Boolean boolean4 = .HasComponent(entity) //(Entity entity)

		    if (boolean4 == False)
                goto INSN_1822CFAF5
            endif

		    System.Boolean boolean5 = .HasComponent(entity) //(Entity entity)

		    if (boolean5 != False)
                goto INSN_1822CFAF5
            endif

		    T item2 = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		    item2 += 1

		    .set_Item(entity, entity) //(Entity entity, T value)

		    INSN_1822CFAF5:

		    System.Boolean boolean6 = .HasComponent(entity) //(Entity entity)

		    if (boolean6 == False)
                goto INSN_1822CFBB0
            endif

		    T item3 = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		    item3 += 1

		    .set_Item(entity, entity) //(Entity entity, T value)

		    INSN_1822CFBB0:

		    System.Boolean boolean7 = .HasComponent(entity) //(Entity entity)

		    if (boolean7 == False)
                goto INSN_1822CFC9C
            endif

		    T item4 = .Item
		      = .
		      = .
		      = .
		      = .
		      = .

		    ProjectM.CastleLimited item5 = .Item

		    if (item5 == 3)
                goto INSN_1822CFC44
            endif

		    if (item5 == 2)
                goto INSN_1822CFC3C
            endif

		    if (item5 != 1)
                goto INSN_1822CFC4A
            endif

		    INSN_1822CFC3C:

		    INSN_1822CFC44:

		    INSN_1822CFC4A:

		    .set_Item()

		    INSN_1822CFC9C:

		    System.Boolean boolean8 = .HasComponent(entity) //(Entity entity)

		    System.Boolean boolean9 = .HasComponent(entity) //(Entity entity)
		    System.Int64 local44 = 0

		    System.Boolean boolean10 = .HasComponent(entity) //(Entity entity)

		    if (boolean10 == False)
                goto INSN_1822D00D4
            endif

		    ProjectM.CastleAreaRequirement item6 = .Item

		    if (item6 != 1)
                goto INSN_1822D00D4
            endif
		    ulong local47 = 0

		    System.Boolean isValid = .IsValid()

		    if (isValid != False)
                goto INSN_1822CFE04
            endif

		    if ( != isValid)
                goto INSN_1822CFE04
            endif

		    System.Boolean boolean11 = .HasComponent(local47) //(Entity entity)

		    if (boolean11 == False)
                goto INSN_1822CFD7D
            endif

		    ProjectM.PrefabGUID item7 = .Item

		    INSN_1822CFD7D:
		    ulong local51 = 0

		    [instruction error - managed method being called is null]

		    System.String string = System.String.Format("Invalid CastleArea for TileModel that RequiresCastleAreaOwnership in ApplyPlacementResult! Prefab: {0}, Translation: {1}", item7, item7) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.LogError(string) //(Object message)

		    INSN_1822CFE04:

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    if ( != 0)
                goto INSN_1822CFE65
            endif

		    INSN_1822CFE65:

		    if (local44 == 0)
                goto INSN_1822D0353
            endif
		    ulong local57 = 0
		    Unity.Collections.NativeHashMap`2<ProjectM.CastleBuilding.CastleArea,Unity.Entities.Entity> teamsFromCastleArea = jobData.TeamsFromCastleArea

		    System.Boolean boolean12 = ProjectM.CastleBuilding.CastleArea.TryGetTeamForCastleArea()

		    if (boolean12 != False)
                goto INSN_1822D006F
            endif
		    ulong local60 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean12 == False)
                goto INSN_1822CFF82
            endif

		    System.Boolean boolean13 = .HasComponent(entity) //(Entity entity)

		    if (boolean13 == False)
                goto INSN_1822CFF82
            endif

		    T item8 = .Item

		    System.Boolean boolean14 = .TryGetSyncedEntity(local6) //(Entity& entity)

		    if (boolean14 == False)
                goto INSN_1822CFF82
            endif
		    ulong local66 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean14 == False)
                goto INSN_1822CFF82
            endif

		    INSN_1822CFF82:

		    if ( != 0)
                goto INSN_1822CFFF5
            endif

		    System.String string2 = System.String.Format("Found no team for castle area {0} when creating new TileModel!", boolean14) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string2) //(Object message)

		    INSN_1822CFFF5:

		    T value2 = .Value
		      = .

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    INSN_1822D006F:

		    ..ctor(local6) //(Entity value)

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    INSN_1822D00D4:

		    if (constant153 == 0)
                goto INSN_1822D034E
            endif
		    ulong local75 = 0

		    [instruction error - managed method being called is null]
		    ulong local76 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (value2 == 0)
                goto INSN_1822D019D
            endif

		    System.Boolean boolean15 = .HasComponent()

		    if (boolean15 == False)
                goto INSN_1822D019D
            endif

		    T item9 = .Item

		    System.Boolean boolean16 = .TryGetSyncedEntity(local6) //(Entity& entity)

		    if (boolean16 == False)
                goto INSN_1822D019D
            endif
		    ulong local82 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    INSN_1822D019D:
		    ulong local84 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean16 != False)
                goto INSN_1822D02EE
            endif

		    if ( == boolean16)
                goto INSN_1822D027E
            endif

		    if ( != 2)
                goto INSN_1822D027E
            endif
		    ulong local86 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean16 == False)
                goto INSN_1822D027E
            endif

		    System.Boolean boolean17 = .HasComponent(local6) //(Entity entity)

		    if (boolean17 == False)
                goto INSN_1822D0353
            endif

		    T item10 = .Item
		      = .

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    INSN_1822D027E:

		    T value3 = .Value
		      = .

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    INSN_1822D02EE:

		    ..ctor()

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    INSN_1822D034E:

		    INSN_1822D0353:

		    System.Boolean boolean18 = .HasComponent(entity) //(Entity entity)

		    if (boolean18 == False)
                goto INSN_1822D0499
            endif

		    System.Boolean boolean19 = .HasComponent(entity) //(Entity entity)

		    if (boolean19 != False)
                goto INSN_1822D041E
            endif

		    ProjectM.ControlledBy value4 = .Value

		    [instruction error - managed method being called is null]
		      = value4.

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    INSN_1822D041E:

		    T value5 = .Value

		    [instruction error - managed method being called is null]
		      = .

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    INSN_1822D0499:

		    System.Boolean boolean20 = .HasComponent(entity) //(Entity entity)

		    if (boolean20 == False)
                goto INSN_1822D060B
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
                goto INSN_1822D120E
            endif

		    ProjectM.StaticTransformCompatible item2 = .Item

		    .set_Item()

		    INSN_1822D120E:

		    System.Boolean boolean3 = .HasComponent()

		    if (boolean3 == False)
                goto INSN_1822D1389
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

		    INSN_1822D1389:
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
                        goto INSN_1822D1849
                    endif
		            ulong local20 = 0

		            UnityEngine.Debug.LogError("Child does not exists when cleaning up CastleBuildingAttachments!") //(Object message)

		            INSN_1822D1849:

		            Unity.Entities.DynamicBuffer`1<T> local21 = .Item

		            System.Int32 local22 = .Length

		            if (local22 <= 0)
                        goto INSN_1822D18E2
                    endif

		            T local23 = .Item
		            ulong local24 = 0
		              = .

		            [instruction error - managed method being called is null]

		            if (local23 != 0)
                        goto INSN_1822D18D4
                    endif
		            local4 += 1

		            System.Int32 local25 = .Length

		            INSN_1822D18D4:

		            .RemoveAt(local4) //(Int32 index)

		            INSN_1822D18E2:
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
                    goto INSN_1822D1CF4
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
                    goto INSN_1822D1B6F
                endif
		        ulong local46 = 0

		        [instruction error - managed method being called is null]
		        ulong local47 = 0

		        [instruction error - managed method being called is null]

		        if (local43 != 0)
                    goto INSN_1822D1B6F
                endif

		        local43.Add(local43, local40) //(TKey key, TValue item)

		        local43.Add(local40, local43) //(TKey key, TValue item)
		        ulong local48 = 0

		        Unity.Entities.Entity local49 = .CreateEntity()

		        INSN_1822D1B6F:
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

		        INSN_1822D1CF4:
		        System.Int64 local57 = 2

		        NativeHashMapExtensions.GetUniqueKeyArray<Unity.Entities.Entity, Unity.Entities.Entity>()

		        if ( <= local4)
                    goto INSN_1822D1E2D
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
                goto INSN_1822D0967
            endif

		    INSN_1822D0967:

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)
                goto INSN_1822D0AE6
            endif

		    T item3 = .Item
		      = .

		    System.Boolean boolean3 = .HasComponent()

		    if (boolean3 == False)
                goto INSN_1822D0AE6
            endif

		    T item4 = .Item
		      = .
		      = .
		      = .
		      = .
		      = .

		    System.Boolean boolean4 = .HasComponent()

		    if (boolean4 == False)
                goto INSN_1822D0A35
            endif

		    INSN_1822D0A35:

		    System.Boolean boolean5 = .HasComponent()

		    if (boolean5 == False)
                goto INSN_1822D0A59
            endif

		    INSN_1822D0A59:

		    System.Boolean boolean6 = .HasComponent()

		    if (boolean6 == False)
                goto INSN_1822D0AA8
            endif

		    ProjectM.CastleLimited item5 = .Item

		    if (item5 == 3)
                goto INSN_1822D0AA4
            endif

		    if (item5 == 2)
                goto INSN_1822D0A9E
            endif

		    if (item5 != 1)
                goto INSN_1822D0AA8
            endif

		    INSN_1822D0A9E:

		    INSN_1822D0AA4:

		    INSN_1822D0AA8:

		    .set_Item()

		    INSN_1822D0AE6:

		    if (item5 != 1)
                goto INSN_1822D0B0F
            endif
		    EntityCommandBufferSafe destroyCommandBuffer = jobData.DestroyCommandBuffer

		    ProjectM.Shared.DestroyUtility.Destroy()

		    INSN_1822D0B0F:

		    System.Boolean boolean7 = .HasComponent()

		    if (boolean7 != False)
                goto INSN_1822D0B4B
            endif

		    .AddComponent<ProjectM.DestroyAfterDurationCounter>()

		    INSN_1822D0B4B:
		    local3 += 1
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> tileModelsToDestroy3 = result.TileModelsToDestroy

		    System.Int32 length2 = .Length
		endif
        
		return


