Type: GetPlacementResult


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static ProjectM.CastleBuilding.Placement.PlacementResult GetResult(ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation& operation, ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData& jobData)
		ulong local3 = 0

		if (constant20 != 3)

		    if (constant20 != 4)
		          = jobData.
		        ulong local7 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (constant20 != 0)
		              = jobData.

		            System.Boolean boolean = local7.HasComponent()

		            if (boolean == False)

		                UnityEngine.Debug.LogError("operation.ExistingEntity does not exists (or is missing Translation-component!") //(Object message)
		            endif
                    

		            ProjectM.CastleBuilding.Placement.GetPlacementResult.SetupInternalTileModelsAndDependencies()

		            ProjectM.CastleBuilding.Placement.GetPlacementResult.CalculateInternalTileModelBounds()

		            ProjectM.CastleBuilding.Placement.GetPlacementResult.FetchAllPlacementDatas()
		            ulong local16 = 0

		            if (local16 <= 0)
                        goto INSN_18354FF1C
                    endif
		            ulong local18 = 0
		            System.Int32 1 = 1

		            .LogIfUnreasonable(1, local18) //(BoundsCheckSource source, Int32 guidHash)
		            System.Int32 2 = 2

		            Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainChunk/Intersection> intersectingChunks = ProjectM.Terrain.TerrainChunk.GetIntersectingChunks()

		            if (intersectingChunks <= 0)
                        goto INSN_18354FEE3
                    endif

		            [instruction error - managed method being called is null]

		            ProjectM.CastleBuilding.Placement.GetPlacementResult.TryGetStaticPlacementDataFromChunk()

		            ProjectM.CastleBuilding.Placement.GetPlacementResult.TryGetStaticPlacementDataFromChunk()
		            local3 += 1
		            System.Int32 24 = 24
		            ulong local29 = 0

		            INSN_18354FEE3:
		            throw new System.MissingMethodException()
		             += 44

		            INSN_18354FF1C:

		            ProjectM.CastleBuilding.Placement.GetPlacementResult.GetCastleAreas()

		            ProjectM.CastleBuilding.Placement.GetPlacementResult.GetInternalPlacementResultsAndAttachments()

		            ProjectM.CastleBuilding.Placement.GetPlacementResult.CancelIfOnlyUpgradeableAndNotUpgrading()

		            ProjectM.CastleBuilding.Placement.GetPlacementResult.CanclePlacementsBasedOnDependencyTree()
		            System.Int32 104 = 104

		            System.Int32 length = .Length

		            if (length <= 0)
                        goto INSN_1835502C4
                    endif

		            T item = .Item
		              = .
		              = .
		              = .
		              = .
		              = .

		            if (item == 0)
                        goto INSN_1835502A8
                    endif

		            System.Int32 value = .Value
		            System.Int64 local42 = value * 104

		            if (local42 != constant69)
                        goto INSN_1835502A8
                    endif

		            value.set_Item(local29, local29) //(Int32 index, T value)

		            INSN_1835502A8:
		            local29 += 1

		            System.Int32 length2 = value.Length
		            ulong local44 = 0

		            INSN_1835502C4:

		            ProjectM.CastleBuilding.Placement.GetPlacementResult.CanclePlacementsBasedOnInternalReplacements()

		            ProjectM.CastleBuilding.Placement.GetPlacementResult.CancleAttachments()

		            Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> detachments = ProjectM.CastleBuilding.Placement.GetPlacementResult.GetDetachments()

		            ProjectM.CastleBuilding.Placement.GetPlacementResult.SetupPlacementResult()
		              = jobData.
		              = jobData.
		              = jobData.

		            ProjectM.CastleBuilding.Placement.GetPlacementResult.LogDebug()

		            jobData.Dispose()

		            jobData.Dispose()

		            jobData.Dispose()
		            throw new System.MissingMethodException()

		            jobData.Dispose()

		            jobData.Dispose()

		            jobData.Dispose()

		            jobData.Dispose()
		            throw new System.MissingMethodException()

		            jobData.Dispose()

		            jobData.Dispose()

		            jobData.Dispose()

		            jobData.Dispose()

		            jobData.Dispose()
		        else
		              = jobData.
		              = jobData.
		              = jobData.

		            ProjectM.CastleBuilding.Placement.PlacementResult deadResult = ProjectM.CastleBuilding.Placement.GetPlacementResult.GetDeadResult()
		        else

		            ProjectM.CastleBuilding.Placement.PlacementResult dismantleResult = ProjectM.CastleBuilding.Placement.GetPlacementResult.GetDismantleResult()
		        endif
                
		        System.Boolean has_value = dismantleResult.UserTeam.has_value
		        operation.PlacementOperation = constant93
		          = dismantleResult.
		        operation.TileModelPrefab.Version = has_value
		        Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData> tileModelsToCreate = dismantleResult.TileModelsToCreate
		        operation.NewRotation = constant93
		        Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData> tileModelsToMove = dismantleResult.TileModelsToMove
		        operation.ExistingEntity = tileModelsToCreate
		        Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.BlockedTileModelData> tileModelsToBlock = dismantleResult.TileModelsToBlock
		        operation. = tileModelsToMove
		        Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.TileModelBlockReasonData> blockReasonsPerBlockedTileModel = dismantleResult.BlockReasonsPerBlockedTileModel
		        operation. = tileModelsToBlock
		        Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.AttachTileModelData> tileModelsToAttach = dismantleResult.TileModelsToAttach
		        operation. = blockReasonsPerBlockedTileModel
		        Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> tileModelsToDestroy = dismantleResult.TileModelsToDestroy
		        operation. = tileModelsToDestroy
		        Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> tileModelsToDetach = dismantleResult.TileModelsToDetach
		        operation. = tileModelsToAttach
		        operation. = tileModelsToDetach
		        return operation



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Void LogDebug(ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation operation, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel> internalTileModels, Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelDependency> dependencyTree, Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBounds> internalTileModelsBounds, Unity.Collections.NativeMultiHashMap`2<Unity.Mathematics.int2,ProjectM.CastleBuilding.Placement.GetPlacementResult/TileModelPlacementData> placementDatasPerWorldTile, Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelPlacementResults> internalTileModelsPlacementResults, Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData> internalTileModelBlockReasons, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalDestroyTileModelData> finalReplacements, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalAttachTileModelData> finalAttachments, System.Int32 dependencyTreeIterations, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> detachments)
		. = 18446744073709551614
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 local14 = operation.TileModelPrefab.Version
		Unity.Transforms.Rotation local15 = operation.NewRotation
		System.Boolean local16 = operation.SkipNetworkedChildren

		if ( != local12)
		    ulong local17 = 0

		    UnityEngine.Debug.Log("----------- GetResult -----------") //(Object message)
		    ulong local18 = 0

		    UnityEngine.Debug.Log("--- All internal TileModels ---") //(Object message)

		    System.Int32 local19 = internalTileModels.Length

		    if (local19 > 0)

		        T local20 = .Item
		          = .
		          = .
		          = .
		          = .
		        ulong local24 = 0

		        System.String local25 = System.String.Format()
		        ulong local26 = 0

		        UnityEngine.Debug.Log(local25) //(Object message)
		        local12 += 1

		        System.Int32 local27 = internalTileModels.Length
		    endif
            
		    ulong local29 = 0

		    System.String local30 = System.String.Format()
		    ulong local31 = 0

		    UnityEngine.Debug.Log(local30) //(Object message)
		    System.Int64 local32 = 2

		    Unity.Collections.NativeKeyValueArrays`2<TKey,TValue> local33 = .GetKeyValueArrays()
		    Unity.Collections.NativeArray`1<TValue> local35 = local33.Values

		    while (local12 < )
		        local12 += local12
		        ulong local37 = 0

		        System.String local38 = System.String.Format("InternalTileModelDependency: {0}", local35) //(String format, Object arg0)
		        ulong local39 = 0

		        UnityEngine.Debug.Log(local38) //(Object message)
		        local12 += 1
		    endwhile
            
		    local12 += 1
		    ulong local41 = 0

		    .Dispose()

		    if (constant90 != 0)
                goto INSN_183551746
            endif

		    if (local12 == 0)
                goto INSN_183550CDD
            endif
		    System.Int32 -1 = 4294967295

		    INSN_183550CDD:
		    ulong local43 = 0

		    UnityEngine.Debug.Log("--- All WorldBounds and TilePositions+TileRotations ---") //(Object message)

		    if (constant91 <= 0)
                goto INSN_183550DE2
            endif
		    ulong local47 = 0

		    System.String local48 = System.String.Format("InternalTileModelsBound: index={0}, {1}", local44, local44) //(String format, Object arg0, Object arg1)
		    ulong local49 = 0

		    UnityEngine.Debug.Log(local48) //(Object message)
		    local41 += 1
		     += 44

		    INSN_183550DE2:

		    System.Int32 local50 = .Count()
		    ulong local51 = 0

		    System.String local52 = System.String.Format("--- All WorldTiles and their PlacementDatas and TileConnections (internal and external) Count={0} ---", local50) //(String format, Object arg0)
		    ulong local53 = 0

		    UnityEngine.Debug.Log(local52) //(Object message)
		    System.Int64 local55 = 2

		    Unity.Collections.NativeKeyValueArrays`2<TKey,TValue> local56 = .GetKeyValueArrays()
		    Unity.Collections.NativeArray`1<TValue> local58 = local56.Values

		    while (local41 < )
		        System.Int64 local59 = local41 * 184
		        local58 += local59



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static ProjectM.CastleBuilding.Placement.PlacementResult GetDismantleResult(ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation& operation, ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData& jobData)
		ulong local2 = 0

		if (constant17 == 3)
		      = jobData.

		    System.Nullable`1<ProjectM.Team> nullable = ProjectM.CastleBuilding.Placement.GetPlacementResult.TryGetUserTeam()
		      = nullable.

		    Unity.Collections.Allocator allocator = jobData.GetAllocator()
		    ulong local7 = 0

		    ProjectM.CastleBuilding.Placement.PlacementResult placementResult = ProjectM.CastleBuilding.Placement.GetPlacementResult.CreateEmtpyResult()
		    System.Int32 2 = 2
		    System.Boolean has_value = placementResult.UserTeam.has_value
		    jobData.SpatialLookupParams = constant23
		      = placementResult.
		    jobData. = has_value
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData> tileModelsToCreate = placementResult.TileModelsToCreate
		    jobData. = constant23
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData> tileModelsToMove = placementResult.TileModelsToMove
		    jobData. = tileModelsToCreate
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.BlockedTileModelData> tileModelsToBlock = placementResult.TileModelsToBlock
		    jobData. = tileModelsToMove
		    Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.TileModelBlockReasonData> blockReasonsPerBlockedTileModel = placementResult.BlockReasonsPerBlockedTileModel
		    jobData.ServerDebugSettings = tileModelsToBlock
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.AttachTileModelData> tileModelsToAttach = placementResult.TileModelsToAttach
		    jobData.ServerDebugSettings.AllWaypointsUnlocked = blockReasonsPerBlockedTileModel
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> tileModelsToDestroy = placementResult.TileModelsToDestroy
		    jobData.ServerDebugSettings.EveryoneIsAdmin = tileModelsToDestroy
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> tileModelsToDetach = placementResult.TileModelsToDetach
		    jobData. = tileModelsToAttach
		    jobData.ServerGameBalanceSettings.UnlockedResearch.buffer.offset0016.byte0006 = tileModelsToDetach

		    jobData..ctor(2) //(Allocator allocator)

		    ProjectM.CastleBuilding.Placement.GetPlacementResult.GetOldTranslationAndRotation()
		      = jobData.
		    System.Int32 2 = 2
		    ulong local18 = 0
		      = jobData.
		      = jobData.
		      = jobData.

		    ..ctor(local18, 2) //(Int32 capacity, Allocator allocator)
		    System.Int32 2 = 2
		    ulong local19 = 0

		    ..ctor(local19, 2) //(Int32 capacity, Allocator allocator)
		    ulong local20 = 0
		    System.Int32 1 = 1
		    System.Int32 2 = 2

		    ..ctor(local20, 2, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		    System.Int32 2 = 2
		    ulong local22 = 0

		    ..ctor(local22, 2) //(Int32 capacity, Allocator allocator)

		    ProjectM.CastleBuilding.Placement.GetPlacementResult.CheckSiege()

		    ProjectM.CastleBuilding.Placement.GetPlacementResult.CheckFloorTerritory()
		    ulong local28 = 0

		    System.Boolean boolean = .ContainsKey(local28) //(TKey key)

		    if (boolean == False)
		        System.Int32 2 = 2

		        ..ctor(2) //(Allocator allocator)
		          = jobData.
		        ulong local30 = 0

		        ProjectM.CastleBuilding.Placement.GetPlacementResult.AddDestroyDataRecursive()

		        .Dispose()

		        .Dispose()

		        ProjectM.CastleBuilding.Placement.GetPlacementResult.AddDetachmentsBasedOnDestroyDatas()

		        .Dispose()

		        .Dispose()

		        .Dispose()

		        .Dispose()
		    else
		        ulong local36 = 0
		          = boolean.
		          = boolean.
		          = boolean.
		          = boolean.
		          = boolean.
		          = boolean.
		          = boolean.
		          = boolean.
		          = boolean.

		        ProjectM.CastleBuilding.Placement.GetPlacementResult.SetupPlacementResultBlockReasons(local2, local28, local36, local2) //(NativeMultiHashMap`2 internalTileModelBlockReasons, PlacementResult result, Int32 internalIndex, InternalTileModel internalTileModel)

		        .Dispose()

		        .Dispose()
		    endif
            
		      = boolean.
		    operation.PlacementOperation = constant59
		      = boolean.
		    operation.TileModelPrefab.Version = tileModelsToAttach
		      = boolean.
		    operation.NewRotation = constant59
		      = boolean.
		    operation.ExistingEntity = tileModelsToAttach
		      = boolean.
		    operation. = constant59
		      = boolean.
		    operation. = tileModelsToAttach
		      = boolean.
		    operation. = constant59
		      = boolean.
		    operation. = tileModelsToAttach
		      = boolean.
		    operation. = constant59
		    operation. = tileModelsToAttach
		    return operation
		endif
        
		System.InvalidOperationException invalidOperationException = new System.InvalidOperationException()

		invalidOperationException..ctor("operation.PlacementOperation != PlacementOperation.Dismantle") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Void CheckSiege(ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData& jobData, ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel internalTileModel, System.Int32 internalIndex, Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData>& internalTileModelBlockReasons)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 80 = 80
		  = internalTileModel.
		  = internalTileModel.
		  = internalTileModel.

		System.Boolean boolean = .HasComponent(local5) //(Entity entity)

		if (boolean != False)
		      = internalTileModel.
		      = internalTileModel.
		      = internalTileModel.

		    ProjectM.CastleBuilding.CastleHeartConnection item = .Item
		      = item.

		    Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		    System.Boolean boolean2 = .HasComponent(syncedEntityOrNull) //(Entity entity)

		    if (boolean2 != False)

		        T item2 = .Item

		        System.Boolean boolean3 = .CanBuild()

		        if (boolean3 == False)
		            ulong local16 = 0
		            ulong local17 = 0
		            ulong local18 = 0

		            local17..ctor()

		            ProjectM.CastleBuilding.Placement.GetPlacementResult.AddBlockReason()
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static ProjectM.CastleBuilding.Placement.PlacementResult GetDeadResult(ProjectM.CastleBuilding.Placement.GetPlacementResult/DeadOperation& operation, ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData& jobData)
		ulong local2 = 0

		if (constant8 == 4)
		      = jobData.

		    System.Nullable`1<ProjectM.Team> nullable = ProjectM.CastleBuilding.Placement.GetPlacementResult.TryGetUserTeam()
		      = nullable.

		    [instruction error - managed method being called is null]

		    ProjectM.CastleBuilding.Placement.PlacementResult placementResult = ProjectM.CastleBuilding.Placement.GetPlacementResult.CreateEmtpyResult()
		    System.Boolean has_value = placementResult.UserTeam.has_value
		    jobData.SpatialLookupParams = constant14
		      = placementResult.
		    jobData. = has_value
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData> tileModelsToCreate = placementResult.TileModelsToCreate
		    jobData. = constant14
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData> tileModelsToMove = placementResult.TileModelsToMove
		    jobData. = tileModelsToCreate
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.BlockedTileModelData> tileModelsToBlock = placementResult.TileModelsToBlock
		    jobData. = tileModelsToMove
		    Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.TileModelBlockReasonData> blockReasonsPerBlockedTileModel = placementResult.BlockReasonsPerBlockedTileModel
		    jobData.ServerDebugSettings = tileModelsToBlock
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.AttachTileModelData> tileModelsToAttach = placementResult.TileModelsToAttach
		    jobData.ServerDebugSettings.AllWaypointsUnlocked = blockReasonsPerBlockedTileModel
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> tileModelsToDestroy = placementResult.TileModelsToDestroy
		    jobData.ServerDebugSettings.EveryoneIsAdmin = tileModelsToDestroy
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> tileModelsToDetach = placementResult.TileModelsToDetach
		    jobData. = tileModelsToAttach
		    jobData.ServerGameBalanceSettings.UnlockedResearch.buffer.offset0016.byte0006 = tileModelsToDetach

		    ..ctor(2) //(Allocator allocator)

		    ..ctor(2) //(Allocator allocator)
		      = jobData.
		    ulong local17 = 0

		    ProjectM.CastleBuilding.Placement.GetPlacementResult.AddDestroyDataRecursive()

		    .Dispose()

		    .Dispose()
		      = placementResult.

		    ProjectM.CastleBuilding.Placement.GetPlacementResult.AddDetachmentsBasedOnDestroyDatas()
		    System.Boolean has_value2 = placementResult.UserTeam.has_value
		    operation.PlacementOperation = constant26
		      = placementResult.
		    operation.ExistingEntity.Version = has_value2
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData> tileModelsToCreate2 = placementResult.TileModelsToCreate
		    operation. = constant26
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData> tileModelsToMove2 = placementResult.TileModelsToMove
		    operation. = tileModelsToCreate2
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.BlockedTileModelData> tileModelsToBlock2 = placementResult.TileModelsToBlock
		    operation. = tileModelsToMove2
		    Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.TileModelBlockReasonData> blockReasonsPerBlockedTileModel2 = placementResult.BlockReasonsPerBlockedTileModel
		    operation. = tileModelsToBlock2
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> tileModelsToDestroy2 = placementResult.TileModelsToDestroy
		    operation. = blockReasonsPerBlockedTileModel2
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.AttachTileModelData> tileModelsToAttach2 = placementResult.TileModelsToAttach
		    operation. = tileModelsToDestroy2
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> tileModelsToDetach2 = placementResult.TileModelsToDetach
		    operation. = tileModelsToAttach2
		    operation. = tileModelsToDetach2
		    return operation
		endif
        
		System.InvalidOperationException invalidOperationException = new System.InvalidOperationException()

		invalidOperationException..ctor("operation.PlacementOperation != PlacementOperation.Dead") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Nullable`1<ProjectM.Team> TryGetUserTeam(ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData& jobData, Unity.Entities.Entity characterEntity)
		ulong local2 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if ("CharacterEntity {0} does not have a Team-Component in TryGetUserTeam" == 0)

		    System.Boolean boolean = il2cppMethodInfo.HasComponent()

		    if (boolean != False)

		        T item = il2cppMethodInfo.Item
		          = .

		        il2cppMethodInfo..ctor()
		    else

		        System.String string = System.String.Format("CharacterEntity {0} does not have a Team-Component in TryGetUserTeam", boolean) //(String format, Object arg0)

		        UnityEngine.Debug.LogError(string) //(Object message)
		    endif
            
		endif
        
		jobData.SpatialLookupParams = 
		jobData. = 
		return jobData



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Void SetupInternalTileModelsAndDependencies(ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation& operation, ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData& jobData, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel>& internalTileModels, Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelDependency>& dependencyTree, Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,System.Int32>& isInternalEntityMap)
		ulong local5 = 0
		System.Int32 2 = 2

		..ctor(2) //(Allocator allocator)
		ulong local6 = 0
		ulong local7 = 0
		internalTileModels.m_ListData = 
		System.Int32 2 = 2

		..ctor(local7, 2) //(Int32 capacity, Allocator allocator)
		ulong local9 = 0
		dependencyTree.m_MultiHashMapData = local6
		System.Int32 2 = 2

		..ctor(local9, 2) //(Int32 capacity, Allocator allocator)
		ulong local10 = 0

		ProjectM.CastleBuilding.Placement.GetPlacementResult.GetOldTranslationAndRotation()
		  = operation.
		Unity.Entities.Entity existingEntity = operation.ExistingEntity
		Unity.Entities.Entity tileModelPrefab = operation.TileModelPrefab

		System.Int32 length = .Length

		.Add()

		if (operation.SkipNetworkedChildren == local10)

		    if (constant25 == local10)
		          = operation.

		        ProjectM.CastleBuilding.Placement.GetPlacementResult.AddInternalTileModelNetworkedChildren()
		    endif
            

		    if (constant29 != 1)
                goto INSN_183551ACA
            endif

		    ..ctor()
		      = operation.

		    ProjectM.CastleBuilding.Placement.GetPlacementResult.AddInternalTileModelAttachedChildren()

		    existingEntity.Dispose()

		    INSN_183551ACA:

		    System.Int32 length2 = internalTileModels.Length

		    if (length2 <= 0)
                goto INSN_183551B49
            endif

		    T item = internalTileModels.Item
		    ulong local26 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (item == 0)
                goto INSN_183551B34
            endif

		    local26.Add(item, local10) //(TKey key, TValue item)

		    INSN_183551B34:
		    local10 += 1

		    System.Int32 length3 = internalTileModels.Length

		    INSN_183551B49:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Void GetOldTranslationAndRotation(ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation& operation, ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData& jobData, Unity.Transforms.Translation& oldTranslation, Unity.Transforms.Rotation& oldRotation)
		Unity.Entities.Entity existingEntity = operation.ExistingEntity
		ulong local5 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if ( == 0)
		      = operation.
		    oldTranslation. = 
		    Unity.Transforms.Rotation newRotation = operation.NewRotation
		    oldRotation.Value = newRotation
		else
		    Unity.Entities.Entity existingEntity2 = operation.ExistingEntity

		    System.Boolean boolean = .HasComponent(existingEntity2) //(Entity entity)

		    if (boolean != False)

		        T item = .Item
		          = .
		        oldTranslation. = 0

		        T item2 = .Item
		        oldRotation.Value = constant16
		    else
		        ulong local14 = 0
		        oldTranslation.Value = local14
		        oldTranslation. = local14
		        oldRotation.Value = local14
		        oldRotation. = local14
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Int32 AddInternalTileModel(Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel> internalTileModels, Unity.Entities.Entity tileModelPrefab, Unity.Entities.Entity existingEntity, Unity.Transforms.Translation oldTranslation, Unity.Transforms.Rotation oldRotation, Unity.Transforms.Translation newTranslation, Unity.Transforms.Rotation newRotation, ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelSource source)
		  = oldTranslation.

		System.Int32 length = internalTileModels.Length

		internalTileModels.Add()
		return length



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Void AddInternalTileModelNetworkedChildren(ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData& jobData, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel> internalTileModels, Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelDependency> dependencyTree, Unity.Entities.Entity parentPrefabEntity, System.Int32 parentInternalIndex, Unity.Transforms.Translation parentTranslation, Unity.Transforms.Rotation parentRotation)
		ulong local7 = 0
		ulong local8 = 0

		System.Boolean boolean = .HasComponent(parentPrefabEntity) //(Entity entity)

		if (boolean != False)

		    ProjectM.Tiles.NetworkedPrefabChildren item = .Item

		    ProjectM.Tiles.NetworkedPrefabChildrenData value = .Value

		    if ( > local8)

		        ProjectM.Tiles.NetworkedPrefabData item2 = value.Item
		        Unity.Mathematics.quaternion rotationOffset = item2.RotationOffset

		        Unity.Entities.Entity item3 = .Item
		          = rotationOffset * .
		        ulong local17 = 0
		          = rotationOffset * .
		          = rotationOffset * .
		          = rotationOffset * .
		          = rotationOffset * .
		          = rotationOffset * .
		          = rotationOffset * .
		          = rotationOffset * .
		          = rotationOffset * .
		          = rotationOffset * .
		        System.Single local18 = rotationOffset * -1
		          = rotationOffset * .
		          = rotationOffset * .

		        [instruction error - managed method being called is null]

		        System.Int32 length = .Length

		        .Add()

		        ProjectM.Tiles.NetworkedPrefabChildrenData value2 = .Value
		        System.Int32 local24 = item3.Index

		        dependencyTree.Add()
		        ulong local25 = 0

		        ProjectM.CastleBuilding.Placement.GetPlacementResult.AddInternalTileModelNetworkedChildren()
		        local8 += 1
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Void AddInternalTileModelAttachedChildren(ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData& jobData, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel> internalTileModels, Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelDependency> dependencyTree, Unity.Entities.Entity parentEntity, System.Int32 parentInternalIndex, Unity.Transforms.Translation oldTranslation, Unity.Transforms.Rotation oldRotation, Unity.Transforms.Translation newTranslation, Unity.Transforms.Rotation newRotation, Unity.Collections.NativeHashSet`1<Unity.Entities.Entity> checkedEntities)
		ulong local10 = 0

		System.Boolean boolean = .Contains(parentEntity) //(T item)

		if (boolean == False)

		    System.Boolean boolean2 = .Add(parentEntity) //(T item)
		      = boolean2.

		    ProjectM.Tiles.TileRotation tileRotationFromQuaternion = ProjectM.Tiles.TileUtility.GetTileRotationFromQuaternion()

		    ProjectM.Tiles.TileRotation tileRotationFromQuaternion2 = ProjectM.Tiles.TileUtility.GetTileRotationFromQuaternion()
		    tileRotationFromQuaternion2 -= tileRotationFromQuaternion

		    ProjectM.Tiles.TileRotation tileRotation = ProjectM.Tiles.TileUtility.TileRotationFromInt()

		    System.Boolean boolean3 = .HasComponent(parentEntity) //(Entity entity)

		    if (boolean3 != False)

		        Unity.Entities.DynamicBuffer`1<T> item = .Item
		        ulong local23 = 0

		        System.Int32 length = .Length

		        if (length > 0)

		            T item2 = .Item
		              = .

		            System.Boolean boolean4 = .TryGetSyncedEntity(local10) //(Entity& entity)

		            if (boolean4 != False)

		                ProjectM.CastleBuilding.CastleBuildingAttachSettings castleBuildingAttachSettings = ProjectM.CastleBuilding.CastleBuildingAttachSettings.Default()

		                System.Boolean boolean5 = .HasComponent(local10) //(Entity entity)

		                if (boolean5 != False)

		                    T item3 = .Item
		                endif
                        

		                T item4 = .Item
		                  = .

		                System.Single eulerRotationFromTileRotation = ProjectM.Tiles.TileUtility.GetEulerRotationFromTileRotation()

		                [instruction error - managed method being called is null]
		                  = .

		                T item5 = .Item

		                ProjectM.Tiles.TileRotation tileRotationFromQuaternion3 = ProjectM.Tiles.TileUtility.GetTileRotationFromQuaternion()
		                tileRotationFromQuaternion3 += constant37

		                ProjectM.Tiles.TileRotation tileRotation2 = ProjectM.Tiles.TileUtility.TileRotationFromInt()

		                System.Single eulerRotationFromTileRotation2 = ProjectM.Tiles.TileUtility.GetEulerRotationFromTileRotation(tileRotation2) //(TileRotation tileRotation)
		                eulerRotationFromTileRotation = eulerRotationFromTileRotation2

		                ProjectM.PrefabGUID item6 = .Item
		                System.Int32 local53 = item6.GuidHash

		                Unity.Entities.Entity item7 = .Item

		                System.Int32 length2 = .Length

		                .Add()

		                dependencyTree.Add()

		                ProjectM.CastleBuilding.Placement.GetPlacementResult.AddInternalTileModelAttachedChildren()
		            endif
                    
		            local23 += 1

		            System.Int32 length3 = .Length
		        endif
                
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Void CalculateInternalTileModelBounds(ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData& jobData, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel> internalTileModels, Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBounds>& internalTileModelsBounds)
		ulong local3 = 0
		ulong local4 = 0

		System.Int32 length = internalTileModels.Length
		ulong local6 = 0
		System.Int32 1 = 1
		System.Int32 2 = 2

		..ctor(length, 2, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		internalTileModelsBounds.m_Buffer = local6

		System.Int32 length2 = internalTileModels.Length

		if (length2 > 0)

		    ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel item = internalTileModels.Item
		      = item.
		      = item.
		      = item.

		    ProjectM.BoundsMinMax mergedLocalBounds = ProjectM.CastleBuilding.Placement.GetPlacementResult.GetMergedLocalBounds()

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Tiles.NetworkedPrefabChildren item2 = .Item

		        ProjectM.Tiles.NetworkedPrefabChildrenData value = .Value

		        if (value.OnlySpawnChildren != False)
                    goto INSN_183541E62
                endif
		    endif
            

		    System.Int32 totalTiles = .GetTotalTiles()

		    if (totalTiles != 0)
                goto INSN_183541E62
            endif
		    ulong local18 = 0

		    [instruction error - managed method being called is null]

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)
                goto INSN_183541E10
            endif

		    ProjectM.PrefabGUID item3 = .Item
		    System.Int32 local21 = item3.GuidHash

		    INSN_183541E10:

		    System.String string = System.String.Format("TileModel prefab '{0}' had no placement bounds. All TileModels need to have some kind of painted tiles.", item3) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string) //(Object message)

		    INSN_183541E62:

		    ProjectM.TileData item4 = .Item

		    ProjectM.TileBlob value2 = .Value
		    System.Single single = value2.PivotSettings.CustomPivotPoint.y

		    Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile()

		    ProjectM.Tiles.TileRotation tileRotationFromQuaternion = ProjectM.Tiles.TileUtility.GetTileRotationFromQuaternion()

		    ProjectM.BoundsMinMax boundsMinMax = .Rotate()
		     += int2
		    boundsMinMax += int2

		    [instruction error - managed method being called is null]
		    local4 += 1
		    local4.m_value = local12
		    local4. = constant26
		    local4 += 44

		    System.Int32 length3 = internalTileModels.Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static ProjectM.BoundsMinMax GetMergedLocalBounds(ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData& jobData, Unity.Entities.Entity prefabEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    [instruction error - managed method being called is null]

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        ProjectM.TileData item = .Item

		        ProjectM.TileBlob value = .Value
		    endif
            

		    System.Boolean boolean3 = .HasComponent()

		    if (boolean3 == False)
                goto INSN_18354EA33
            endif

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		    ulong local11 = 0

		    System.Int32 length = .Length

		    if (length <= 0)
                goto INSN_18354E9FD
            endif

		    Unity.Entities.LinkedEntityGroup item3 = .Item

		    [instruction error - managed method being called is null]

		    if (item3 != 0)
                goto INSN_18354E9D2
            endif

		    System.Boolean boolean4 = item3.HasComponent()

		    if (boolean4 == False)
                goto INSN_18354E9D2
            endif

		    System.Boolean boolean5 = item3.HasComponent()

		    if (boolean5 == False)
                goto INSN_18354E9D2
            endif

		    T item4 = item3.Item
		      = .
		      = .
		      = .

		    ProjectM.TileData item5 = item3.Item

		    ProjectM.TileBlob value2 = item3.Value

		    ProjectM.TileBlob value3 = item3.Value
		      = value3.

		    ProjectM.TileBlob value4 = item3.Value
		    ProjectM.BoundsMinMax localBounds = value2.PlacementTiles.LocalBounds
		    System.Single single = value2.PivotSettings.CustomPivotPoint.y

		    ProjectM.BoundsMinMax boundsMinMax = ProjectM.Tiles.TileUtility.TransformLocalBounds()

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boundsMinMax != 0)
                goto INSN_18354E9CF
            endif

		    ProjectM.BoundsMinMax boundsMinMax2 = ProjectM.BoundsMinMax.Combine()

		    INSN_18354E9CF:

		    INSN_18354E9D2:
		    local11 += 1

		    System.Int32 length2 = .Length

		    INSN_18354E9FD:
		    jobData.SpatialLookupParams = constant46
		    return jobData

		    INSN_18354EA33:
		    jobData.SpatialLookupParams = 0
		endif
        
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor("Entity must be a PrefabEntity") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Void FetchAllPlacementDatas(ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData& jobData, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel> internalTileModels, Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,System.Int32> isInternalEntityMap, Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBounds> internalTileModelsBounds, Unity.Collections.NativeMultiHashMap`2<Unity.Mathematics.int2,ProjectM.CastleBuilding.Placement.GetPlacementResult/TileModelPlacementData>& placementDatasPerWorldTile, Unity.Collections.NativeMultiHashMap`2<System.Int32,Unity.Entities.Entity>& attachedExternalEntitiesInNewBoundsByInternalIndex, Unity.Collections.NativeMultiHashMap`2<System.Int32,Unity.Entities.Entity>& attachedExternalEntitiesInOldBoundsByInternalIndex)
		ulong local7 = 0
		ulong local8 = 0
		System.Int64 local9 = 184
		ulong local10 = 0
		ulong local11 = 0
		System.Int64 local12 = 184
		ulong local13 = 0
		ulong local14 = 0
		System.Int32 2 = 2

		..ctor(local14, 2) //(Int32 capacity, Allocator allocator)
		ulong local15 = 0
		local13.m_value = local13
		System.Int32 2 = 2

		..ctor(local15, 2) //(Int32 capacity, Allocator allocator)
		ulong local16 = 0

		System.Int32 local17 = internalTileModels.Length

		if (local17 > 0)

		    ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel local18 = internalTileModels.Item
		    Unity.Transforms.Translation local19 = local18.OldTranslation
		      = local18.
		      = local18.
		      = local18.
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE

		    .Clear()
		    ulong local20 = 0

		    ProjectM.CastleBuilding.Placement.GetPlacementResult/MergedPlacementJobData local21 = ProjectM.CastleBuilding.Placement.GetPlacementResult.GetMergedPlacementJobData(local7) //(JobData& jobData)
		      = local21.
		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> local25 = local21.GetTileData
		    Unity.Entities.LookupCache local26 = local21.GetTileData.m_Cache
		    Unity.Entities.BufferFromEntity`1<Unity.Entities.LinkedEntityGroup> local27 = local21.GetLinkedEntityGroup
		      = local21.



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Void TryGetStaticPlacementData(ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData& jobData, Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBounds> internalTileModelsBounds, Unity.Collections.NativeMultiHashMap`2<Unity.Mathematics.int2,ProjectM.CastleBuilding.Placement.GetPlacementResult/TileModelPlacementData> placementDatasPerWorldTile)
		System.Int32 m_Length = internalTileModelsBounds.m_Length
		ulong local4 = 0

		if (m_Length > 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local6 = 0
		    System.Int32 1 = 1

		    .LogIfUnreasonable(1, local6) //(BoundsCheckSource source, Int32 guidHash)
		    System.Int32 2 = 2

		    Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainChunk/Intersection> intersectingChunks = ProjectM.Terrain.TerrainChunk.GetIntersectingChunks()
		    ulong local9 = 0

		    if (intersectingChunks > 0)

		        [instruction error - managed method being called is null]

		        ProjectM.CastleBuilding.Placement.GetPlacementResult.TryGetStaticPlacementDataFromChunk()

		        ProjectM.CastleBuilding.Placement.GetPlacementResult.TryGetStaticPlacementDataFromChunk()
		        local9 += 1
		        System.Int32 24 = 24
		    endif
            
		    throw new System.MissingMethodException()
		     += 44

		    if (local9 == )
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Void TryGetStaticPlacementDataFromChunk(ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData& jobData, Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBounds> internalTileModelsBounds, Unity.Collections.NativeMultiHashMap`2<Unity.Mathematics.int2,ProjectM.CastleBuilding.Placement.GetPlacementResult/TileModelPlacementData> placementDatasPerWorldTile, ProjectM.Terrain.TerrainChunk terrainChunk, ProjectM.BoundsMinMax intersectedChunkBounds, Unity.Mathematics.int2 chunkTileOffset, ProjectM.Terrain.ChunkSceneType sceneType)
		ulong local7 = 0

		ProjectM.Terrain.ChunkSceneId chunkSceneId = ProjectM.Terrain.ChunkSceneId.Create()
		ProjectM.Terrain.ChunkSceneType sceneType = chunkSceneId.SceneType

		System.Boolean boolean = .TryGetChunk()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<T> item = .Item

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		        ProjectM.Tiles.BakedPlacementTiles item3 = .Item
		          = item3.
		          = item3.
		        ulong local19 = 0

		        ProjectM.TilePosition tilePosition = ProjectM.TilePosition.GetTilePosition()
		        ProjectM.Tiles.TileRotation tileRotation = tilePosition.TileRotation
		         -= constant32
		         -= constant30
		        local7 -= constant30
		        local7 -= constant32
		        ulong local25 = 0

		        ProjectM.Tiles.TileRotation tileRotation2 = ProjectM.Tiles.TileUtility.SubtractTileRotation(local25, tileRotation) //(TileRotation sourceTileRotation, TileRotation tileRotationToSubtract)

		        ProjectM.BoundsMinMax boundsMinMax = local25.Rotate()
		        ulong local29 = 0

		        System.Int32 length = local25.Length

		        if (length > 0)

		            T item4 = local25.Item

		            ProjectM.BoundsMinMax boundsMinMax2 = ProjectM.BoundsMinMax.Intersection()

		            System.Boolean isEmpty = local25.IsEmpty()

		            if (isEmpty == False)
		                ulong local38 = 0

		                ProjectM.Tiles.TileRotation tileRotation3 = ProjectM.Tiles.TileUtility.AddTileRotation(local38, tileRotation) //(TileRotation sourceTileRotation, TileRotation tileRotationToAdd)

		                ProjectM.BoundsMinMax boundsMinMax3 = local38.Rotate(tileRotation) //(TileRotation tileRotation)
		                System.Int32 0 = 0
		                local38 += constant32
		                System.Int32 0 = 0
		                local38 += constant32

		                T item5 = local38.Item

		                ProjectM.Tiles.TileRotation tileRotation4 = ProjectM.Tiles.TileUtility.AddTileRotation(local38, tileRotation) //(TileRotation sourceTileRotation, TileRotation tileRotationToAdd)

		                Unity.Mathematics.int2 int2 = ProjectM.Tiles.TileUtility.RotateTilePosition(local38, tileRotation) //(int2 tile, TileRotation tileRotation)
		                int2 += constant30
		                int2 += constant32

		                ProjectM.Tiles.TileDatas2dArray`1<ProjectM.PlacementData> value = local38.Value

		                ProjectM.CastleBuilding.Placement.GetPlacementResult.WritePlacement()
		            endif
                    
		            local29 += 1

		            System.Int32 length2 = local25.Length
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Void WritePlacement(Unity.Entities.Entity chunkEntity, ProjectM.TilePosition tilePosition, ProjectM.Tiles.TileDatas2dArray`1<ProjectM.PlacementData>& placementTiles, ProjectM.BoundsMinMax bounds, Unity.Mathematics.int2 chunkTileOffset, Unity.Collections.NativeMultiHashMap`2<Unity.Mathematics.int2,ProjectM.CastleBuilding.Placement.GetPlacementResult/TileModelPlacementData> placementDatasPerWorldTile)
		ulong local8 = 0

		if ( > local8)

		    System.Boolean item = .Item

		    if (constant10 != 0)

		        ProjectM.PlacementData item2 = placementTiles.Item
		          = item2.

		        Unity.Mathematics.int2 worldTileFromLocalIndex = .GetWorldTileFromLocalIndex(local8) //(Int32 localIndex)
		        ProjectM.Tiles.TileRotation tileRotation = tilePosition.TileRotation

		        Unity.Mathematics.int2 int2 = ProjectM.Tiles.TileUtility.RotateTilePosition(worldTileFromLocalIndex, tileRotation) //(int2 tile, TileRotation tileRotation)
		         += int2
		         += int2

		        System.Boolean boolean = bounds.Contains()

		        if (boolean != False)

		            ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId internalOrExternalEntityId = ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId.FromExternalEntity()
		        endif
                
		        local8 += 1
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Void GetCastleAreas(ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData& jobData, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel> internalTileModels, Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,System.Int32> isInternalEntityMap, Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBounds> internalTileModelsBounds, Unity.Collections.NativeHashMap`2<Unity.Mathematics.int2,ProjectM.CastleBuilding.Placement.GetPlacementResult/TileCastleAreaData>& castleAreaPerWorldTile)
		ulong local5 = 0
		ulong local6 = 0
		System.Int64 local7 = 200
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 2 = 2

		..ctor(local9, 2) //(Int32 capacity, Allocator allocator)
		ulong local10 = 0
		System.Int32 2 = 2

		..ctor(local10, 2) //(Int32 capacity, Allocator allocator)
		System.Int32 local11 = internalTileModelsBounds.m_Length
		ulong local12 = 0

		if (local11 > 0)

		    T local14 = .Item
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    System.Int64 local15 = 128

		    Unity.Collections.NativeList`1<Unity.Entities.Entity> local18 = ProjectM.Tiles.TileModelSpatialLookupShared.GetEntities()

		    System.Int32 local20 = .Length
		    local11 = local20
		    System.Int32 local21 = local20 - 1

		    Unity.Entities.Entity local22 = .Item

		    System.Boolean local23 = .ContainsKey(local22) //(TKey key)

		    if (local23 == False)

		        System.Boolean local24 = .HasComponent(local22) //(Entity entity)

		        if (local24 == False)
                    goto INSN_183549A7C
                endif
		    endif
            

		    .RemoveAtSwapBack(local21) //(Int32 index)

		    INSN_183549A7C:

		    if (local11 == 0)
                goto INSN_183549CB1
            endif
		    ulong local25 = 0

		    if (local11 <= 0)
                goto INSN_183549CB1
            endif

		    Unity.Entities.Entity local26 = .Item

		    T local27 = .Item
		      = .

		    .Clear()
		    ulong local28 = 0

		    ProjectM.CastleBuilding.Placement.GetPlacementResult/MergedCastleAreasJobData local29 = ProjectM.CastleBuilding.Placement.GetPlacementResult.GetMergedCastleAreasJobData(local8) //(JobData& jobData)
		      = local29.
		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileCastleAreaTag> local34 = local29.GetCastleAreaTag
		    Unity.Entities.LookupCache local35 = local29.GetCastleAreaTag.m_Cache
		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> local36 = local29.GetTileData
		    Unity.Entities.LookupCache local37 = local29.GetTileData.m_Cache
		    Unity.Entities.BufferFromEntity`1<Unity.Entities.LinkedEntityGroup> local38 = local29.GetLinkedEntityGroup
		      = local29.



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Void TryGetCastleAreasFromChunk(ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData& jobData, ProjectM.Terrain.TerrainChunk terrainChunk, ProjectM.BoundsMinMax intersectedChunkBounds, Unity.Collections.NativeHashMap`2<Unity.Mathematics.int2,ProjectM.CastleBuilding.Placement.GetPlacementResult/TileCastleAreaData> castleAreaPerWorldTile, ProjectM.Terrain.ChunkSceneType sceneType)

		ProjectM.Terrain.ChunkSceneId chunkSceneId = ProjectM.Terrain.ChunkSceneId.Create()
		ProjectM.Terrain.ChunkSceneType sceneType = chunkSceneId.SceneType

		System.Boolean boolean = .TryGetChunk()

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    if (local12 < sceneType)

		        if (jobData < intersectedChunkBounds)

		            [instruction error - managed method being called is null]
		            sceneType += constant7

		            System.Int32 int32 = ProjectM.Tiles.SpaceConversion.ChunkTileToIndex()

		            ProjectM.Terrain.ControllableAreaIdBuffer item2 = jobData.Item

		            if (item2 != 0)

		                castleAreaPerWorldTile.set_Item()
		            endif
                    
		            jobData += 1
		        endif
                
		        local12 += 1
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static ProjectM.CastleBuilding.Placement.GetPlacementResult/MergedPlacementJobData GetMergedPlacementJobData(ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData& jobData)
		jobData.SpatialLookupParams = 
		jobData. = 
		jobData. = 
		jobData. = 
		jobData. = 
		jobData.ServerDebugSettings = 
		jobData.ServerDebugSettings.AllWaypointsUnlocked = 
		jobData.ServerDebugSettings.EveryoneIsAdmin = 
		jobData. = 
		jobData.ServerGameBalanceSettings.UnlockedResearch.buffer.offset0016.byte0006 = 
		jobData.ServerGameBalanceSettings.UnlockedResearch.buffer.offset0032.byte0006 = 0
		return jobData



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static ProjectM.CastleBuilding.Placement.GetPlacementResult/MergedPlacementJobData GetMergedPlacementJobData(Unity.Entities.SystemBase systemBase)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePlacementTag> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.TilePlacementTag>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.TileData>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache

		Unity.Entities.BufferFromEntity`1<Unity.Entities.LinkedEntityGroup> bufferFromEntity = .GetBufferFromEntity<Unity.Entities.LinkedEntityGroup>()
		  = bufferFromEntity.

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.TilePosition>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.LocalToWorld> componentDataFromEntity4 = .GetComponentDataFromEntity<Unity.Transforms.LocalToWorld>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		systemBase. = constant29
		systemBase.m_StatePtr = m_Cache4
		systemBase. = constant29
		systemBase. = m_Cache4
		systemBase. = constant29
		systemBase. = m_Cache4
		systemBase. = constant29
		systemBase. = constant29
		systemBase. = m_Cache4
		systemBase. = constant29
		systemBase. = local3
		return systemBase
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Void GetMergedPlacementDatas(ProjectM.CastleBuilding.Placement.GetPlacementResult/MergedPlacementJobData jobData, Unity.Collections.NativeHashMap`2<Unity.Mathematics.int2,ProjectM.PlacementData> mergedPlacementDatas, Unity.Entities.Entity parentEntity, Unity.Mathematics.int2 parentTilePosition, ProjectM.Tiles.TileRotation parentTileRotation, System.Boolean isPrefabEntity, System.Boolean checkChildren)
		ulong local7 = 0
		ulong local8 = 0
		System.Int64 local9 = 160
		ulong local10 = 0

		System.Boolean local11 = jobData.HasComponent(parentEntity) //(Entity entity)

		if (local11 != False)

		    ProjectM.TileData local12 = .Item

		    ProjectM.TileBlob local13 = .Value
		    ulong local14 = 0
		    System.Single local15 = local13.PivotSettings.CustomPivotPoint.y

		    System.Boolean local16 = .Item

		    if (constant30 != 0)

		        ProjectM.PlacementData local17 = .Item
		        ulong local18 = 0
		          = local17.
		        local13.PlacementTiles = constant33
		        ProjectM.Tiles.PlacementTypeData local19 = local17.Requirements
		        local13.PlacementTiles = 
		        ProjectM.Tiles.PlacementTypeFloorFlags local20 = local17.Requirements.FloorFlags
		        local13.PlacementTiles = local19
		        ProjectM.Tiles.PlacementTypeData local21 = local17.Restrictions
		        local13.PlacementTiles = local20
		        ProjectM.Tiles.PlacementTypeFloorFlags local22 = local17.Restrictions.FloorFlags
		        local13.PlacementTiles = local21
		        ProjectM.Tiles.PlacementTypeData local23 = local17.Replaces
		        local13.PlacementTiles = local22
		        ProjectM.Tiles.PlacementTypeFloorFlags local24 = local17.Replaces.FloorFlags
		        local13.PlacementTiles = local23
		        ProjectM.Tiles.PlacementTypeData local25 = local17.AttachesTo
		        local13.PlacementTiles = local24
		        ProjectM.Tiles.PlacementTypeFloorFlags local26 = local17.AttachesTo.FloorFlags
		        local13.PlacementTiles = local25
		        local13.PlacementTiles = local26

		        Unity.Mathematics.int2 local27 = .GetWorldTileFromLocalIndex(local14) //(Int32 localIndex)

		        if (parentEntity == 0)
		            ulong local28 = 0

		            Unity.Mathematics.int2 local29 = ProjectM.Tiles.TileUtility.RotateTilePosition(local27, local14) //(int2 tile, TileRotation tileRotation)
		        else

		            ProjectM.Tiles.TileUtility.RotateTilePosition()
		        endif
                
		        local27 += parentTilePosition

		        System.Boolean local32 = mergedPlacementDatas.TryGetValue()
		          = local32.

		        if (local32 != False)
                    goto INSN_18354EE29
                endif
		        mergedPlacementDatas.m_HashMapData = constant41
		          = local32.
		        mergedPlacementDatas. = local26
		          = local32.
		        mergedPlacementDatas. = constant41
		          = local32.
		        mergedPlacementDatas. = local26
		          = local32.
		        mergedPlacementDatas. = constant41
		          = local32.
		        mergedPlacementDatas. = local26
		          = local32.
		        mergedPlacementDatas. = constant41
		          = local32.
		        mergedPlacementDatas. = local26
		          = local32.
		        mergedPlacementDatas. = constant41
		        mergedPlacementDatas. = local26

		        INSN_18354EE29:
		        ulong local33 = 0
		        mergedPlacementDatas.m_HashMapData = constant41
		          = local32.
		        mergedPlacementDatas. = local26
		          = local32.
		        mergedPlacementDatas. = constant41
		          = local32.
		        mergedPlacementDatas. = local26
		          = local32.
		        mergedPlacementDatas. = constant41
		          = local32.
		        mergedPlacementDatas. = local26
		          = local32.
		        mergedPlacementDatas. = constant41
		          = local32.
		        mergedPlacementDatas. = local26
		          = local32.
		        mergedPlacementDatas. = constant41
		        mergedPlacementDatas. = local26

		        mergedPlacementDatas.Merge()
		          = local32.
		        mergedPlacementDatas.m_HashMapData = constant44
		          = local32.
		        mergedPlacementDatas. = local26
		          = local32.
		        mergedPlacementDatas. = constant44
		          = local32.
		        mergedPlacementDatas. = local26
		          = local32.
		        mergedPlacementDatas. = constant44
		          = local32.
		        mergedPlacementDatas. = local26
		          = local32.
		        mergedPlacementDatas. = constant44
		          = local32.
		        mergedPlacementDatas. = local26
		          = local32.
		        mergedPlacementDatas. = constant44
		        mergedPlacementDatas. = local26
		    endif
            
		    local14 += 1
		endif
        

		System.Boolean local34 = .HasComponent(parentEntity) //(Entity entity)

		if (local34 == False)
            goto INSN_18354F2B5
        endif

		Unity.Entities.DynamicBuffer`1<T> local35 = .Item
		ulong local36 = 0

		System.Int32 local37 = .Length

		if (local37 <= 0)
            goto INSN_18354F2B5
        endif

		Unity.Entities.LinkedEntityGroup local38 = .Item
		ulong local39 = 0

		[instruction error - managed method being called is null]

		if (local38 != 0)
            goto INSN_18354F299
        endif

		System.Boolean local40 = jobData.HasComponent()

		if (local40 == False)
            goto INSN_18354F299
        endif

		System.Boolean local41 = .HasComponent()

		if (local41 == False)
            goto INSN_18354F299
        endif

		T local42 = .Item
		ulong local43 = 0
		  = .
		  = .
		  = .

		Unity.Mathematics.float3 local44 = .Position
		ulong local45 = 0
		System.Single local46 = local44.z

		Unity.Mathematics.int2 local47 = ProjectM.Tiles.SpaceConversion.LocalToTile()
		ulong local48 = 0

		Unity.Mathematics.quaternion local49 = .Rotation
		ulong local50 = 0

		ProjectM.Tiles.TileRotation local51 = ProjectM.Tiles.TileUtility.GetTileRotationFromQuaternion()
		ulong local52 = 0

		Unity.Mathematics.int2 local53 = ProjectM.Tiles.TileUtility.RotateTilePosition(local47, local50) //(int2 tile, TileRotation tileRotation)
		ulong local54 = 0
		local53 += parentTilePosition
		parentTilePosition += local51

		ProjectM.Tiles.TileRotation local55 = ProjectM.Tiles.TileUtility.TileRotationFromInt()
		  = jobData.



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static ProjectM.CastleBuilding.Placement.GetPlacementResult/MergedCastleAreasJobData GetMergedCastleAreasJobData(ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData& jobData)
		jobData.SpatialLookupParams = 
		jobData. = 
		jobData. = 
		jobData. = 
		jobData. = 
		jobData.ServerDebugSettings = 
		jobData.ServerDebugSettings.AllWaypointsUnlocked = 
		jobData. = 
		jobData.SpatialLookupParams = 
		jobData. = 
		jobData. = 
		jobData. = 
		jobData. = 0
		return jobData



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Void GetMergedCastleAreasForTileModel(ProjectM.CastleBuilding.Placement.GetPlacementResult/MergedCastleAreasJobData& jobData, Unity.Collections.NativeHashMap`2<Unity.Mathematics.int2,ProjectM.CastleBuilding.Placement.GetPlacementResult/TileCastleAreaData> mergedCastleAreaTileDatas, Unity.Entities.Entity parentEntity, ProjectM.TilePosition parentTilePosition, System.Boolean isPrefabEntity, System.Boolean includeCastleHeartAreas, System.Boolean checkChildren)
		ulong local8 = 0

		System.Boolean boolean = jobData.HasComponent(parentEntity) //(Entity entity)

		System.Boolean boolean2 = .HasComponent(parentEntity) //(Entity entity)

		if (boolean2 != False)
		    System.Int64 local11 = 1

		    if (local11 != 0)

		        if (boolean == False)
		        else

		            T item = .Item
		              = .

		            Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()
		        endif
                

		        ProjectM.TileData item2 = .Item

		        ProjectM.TileBlob value = .Value

		        ProjectM.TileBlob value2 = .Value

		        if ( <= local8)
                    goto INSN_18354E210
                endif

		        ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.CastleAreaTileData> item3 = .Item

		        if (local8 != 0)
                    goto INSN_18354E13B
                endif

		        Unity.Mathematics.int2 int2 = ProjectM.Tiles.TileUtility.RotateTilePosition()

		        INSN_18354E13B:

		        ProjectM.Tiles.TileUtility.RotateTilePosition()
		         += int2
		        int2 += constant35

		        ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId internalOrExternalEntityId = ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId.FromExternalEntity()

		        parentEntity.set_Item()
		        local8 += 1

		        INSN_18354E210:
		    endif
            

		    System.Boolean boolean3 = .HasComponent(parentEntity) //(Entity entity)

		    if (boolean3 == False)
                goto INSN_18354E4EF
            endif

		    Unity.Entities.DynamicBuffer`1<T> item4 = .Item

		    System.Int32 length = .Length

		    if (length <= 0)
                goto INSN_18354E4EF
            endif

		    Unity.Entities.LinkedEntityGroup item5 = .Item

		    [instruction error - managed method being called is null]

		    if (item5 != 0)
                goto INSN_18354E4CF
            endif

		    System.Boolean boolean4 = .HasComponent()

		    if (boolean4 == False)
                goto INSN_18354E4CF
            endif

		    System.Boolean boolean5 = .HasComponent()

		    if (boolean5 == False)
                goto INSN_18354E4CF
            endif

		    T item6 = .Item
		      = .
		      = .
		      = .

		    ProjectM.TileData item7 = .Item

		    ProjectM.TileBlob value3 = .Value

		    ProjectM.TileBlob value4 = .Value
		      = value4.

		    Unity.Mathematics.int2 int22 = ProjectM.Tiles.SpaceConversion.LocalToTile()

		    Unity.Mathematics.quaternion rotation = .Rotation

		    ProjectM.Tiles.TileRotation tileRotationFromQuaternion = ProjectM.Tiles.TileUtility.GetTileRotationFromQuaternion()
		    ProjectM.Tiles.TileRotation tileRotation = parentTilePosition.TileRotation

		    Unity.Mathematics.int2 int23 = ProjectM.Tiles.TileUtility.RotateTilePosition(int22, tileRotation) //(int2 tile, TileRotation tileRotation)
		     += int23
		     += int23
		    ulong local53 = 0
		    ProjectM.Tiles.TileRotation tileRotation2 = parentTilePosition.TileRotation
		    tileRotation2 += tileRotationFromQuaternion

		    ProjectM.Tiles.TileRotation tileRotation3 = ProjectM.Tiles.TileUtility.TileRotationFromInt()

		    System.Boolean boolean6 = .HasComponent(local53) //(Entity entity)

		    if (boolean6 == False)
                goto INSN_18354E4CF
            endif

		    T item8 = .Item
		      = .

		    ProjectM.CastleBuilding.Placement.GetPlacementResult.GetMergedCastleAreasForTileModel()

		    INSN_18354E4CF:
		    local8 += 1

		    System.Int32 length2 = jobData.Length

		    INSN_18354E4EF:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Void GetInternalPlacementResultsAndAttachments(ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation& operation, ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData& jobData, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel> internalTileModels, Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBounds> internalTileModelsBounds, Unity.Collections.NativeMultiHashMap`2<Unity.Mathematics.int2,ProjectM.CastleBuilding.Placement.GetPlacementResult/TileModelPlacementData> placementDatasPerWorldTile, Unity.Collections.NativeHashMap`2<Unity.Mathematics.int2,ProjectM.CastleBuilding.Placement.GetPlacementResult/TileCastleAreaData> castleAreaPerWorldTile, Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelDependency> dependencyTree, Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelPlacementResults>& internalTileModelsPlacementResults, Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData>& internalTileModelBlockReasons, Unity.Collections.NativeHashMap`2<System.Int32,Unity.Entities.Entity>& newCastleHeartConnections, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalDestroyTileModelData>& finalReplacements, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalAttachTileModelData>& finalAttachments)
		System.Int64 local12 = 0x17A0
		ulong local13 = 0
		ulong local14 = 0
		ulong local15 = 0
		System.Int32 104 = 104
		ulong local16 = 0
		System.Int32 80 = 80
		ulong local17 = 0
		System.Int32 80 = 80
		ulong local18 = 0
		ulong local19 = 0
		System.Int32 80 = 80
		ulong local20 = 0
		ulong local21 = 0
		System.Int64 local22 = 160
		ulong local23 = 0
		ulong local24 = 0
		System.Int64 local25 = 232
		ulong local26 = 0
		System.Int64 local27 = 160
		ulong local28 = 0
		ulong local29 = 0
		System.Int32 80 = 80
		ulong local30 = 0
		System.Int32 80 = 80
		ulong local31 = 0
		ulong local32 = 0
		System.Int32 80 = 80
		ulong local33 = 0
		System.Int32 104 = 104
		ulong local34 = 0
		System.Int32 112 = 112
		ulong local35 = 0
		System.Int32 112 = 112
		ulong local36 = 0
		System.Int32 80 = 80
		Unity.Entities.Entity local37 = operation.CharacterEntity
		ulong local38 = 0
		ulong local39 = 0

		System.Nullable`1<ProjectM.Team> local40 = ProjectM.CastleBuilding.Placement.GetPlacementResult.TryGetUserTeam()
		  = local40.

		System.Int32 local41 = internalTileModels.Length
		ulong local42 = 0
		System.Int32 1 = 1
		System.Int32 2 = 2

		..ctor(local41, 2, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		System.Int32 2 = 2
		ulong local44 = 0
		local41.m_value = constant81
		ulong local45 = 0

		..ctor(local44, 2) //(Int32 capacity, Allocator allocator)
		ulong local46 = 0
		ulong local47 = 0
		System.Int32 2 = 2

		..ctor(local47, 2) //(Int32 capacity, Allocator allocator)
		System.Int32 2 = 2
		local46.m_value = constant81
		ulong local48 = 0

		..ctor(2) //(Allocator allocator)
		System.Int32 2 = 2
		local48.m_value = constant81
		ulong local49 = 0

		..ctor(2) //(Allocator allocator)
		System.Int32 2 = 2
		local49.m_value = constant81

		..ctor(2) //(Allocator allocator)
		System.Int32 2 = 2

		..ctor(2) //(Allocator allocator)
		System.Int32 2 = 2
		ulong local50 = 0

		..ctor(local50, 2) //(Int32 capacity, Allocator allocator)

		System.Int32 local51 = internalTileModels.Length

		if (local51 > 0)
		    ulong local52 = 0
		    ulong local53 = 0

		    ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId local54 = ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId.FromInternalEntity()

		    ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel local55 = internalTileModels.Item
		    System.Int64 local56 =  * 44
		    Unity.Transforms.Translation local57 = local55.OldTranslation
		      = local55.
		      = local55.
		      = local55.

		    System.Boolean local58 = .HasComponent()

		    if (local58 == False)
		    else

		        ProjectM.CastleAreaRequirement local59 = .Item
		    endif
            

		    System.Boolean local60 = .HasComponent()

		    if (local60 == False)
                goto INSN_18354BE9A
            endif

		    ProjectM.Tiles.NetworkedPrefabChildren local61 = .Item

		    ProjectM.Tiles.NetworkedPrefabChildrenData local62 = .Value

		    if (local62.OnlySpawnChildren == local14)
                goto INSN_18354BE9A
            endif
		    ulong local63 = 0
		    ulong local64 = 0
		    System.Int64 local65 = 4

		    local64..ctor()
		    System.Int64 local69 = 1

		    ProjectM.CastleBuilding.Placement.GetPlacementResult.AddBlockReason(local63, local14, local14, local69) //(NativeMultiHashMap`2 internalTileModelBlockReasons, Int32 internalIndex, InternalTileModelBlockReasonData blockReasonData, Boolean avoidDuplicates)

		    INSN_18354BE9A:
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Boolean local70 = .HasComponent(local14) //(Entity entity)

		    if (local70 == False)
                goto INSN_18354C0C1
            endif

		    System.Boolean local71 = .HasComponent()

		    if (local71 == False)
                goto INSN_18354BF05
            endif

		    ProjectM.CastleBuilding.CastleBuildingMaxRange local72 = .Item

		    INSN_18354BF05:

		    if (jobData.IsServer == local14)
                goto INSN_18354BF13
            endif

		    INSN_18354BF13:
		    //UNKNOWN CLASS OFFSET READ HERE

		    ProjectM.CastleBuilding.CastleBuildingMaxRange local73 = .Item
		    local14 -= local73
		    ulong local74 = 0
		    ulong local75 = 0
		    System.Int64 local76 = 25

		    local75..ctor()
		    System.Int64 local80 = 1

		    ProjectM.CastleBuilding.Placement.GetPlacementResult.AddBlockReason(local74, local14, local14, local80) //(NativeMultiHashMap`2 internalTileModelBlockReasons, Int32 internalIndex, InternalTileModelBlockReasonData blockReasonData, Boolean avoidDuplicates)

		    INSN_18354C0C1:

		    System.Boolean local81 = .HasComponent()

		    if (local81 != False)
                goto INSN_18354C0EB
            endif
		    ulong local82 = 0

		    ProjectM.CastleBuilding.CastleBuildingAttachSettings local83 = ProjectM.CastleBuilding.CastleBuildingAttachSettings.Default()

		    INSN_18354C0EB:

		    T local84 = .Item
		      = .

		    System.Boolean local85 = .HasComponent()

		    if (local85 == False)
                goto INSN_18354C2BE
            endif
		    ulong local86 = 0
		    //UNKNOWN CLASS OFFSET READ HERE

		    [instruction error - managed method being called is null]

		    if (local85 == False)
                goto INSN_18354C2BE
            endif

		    Unity.Entities.DynamicBuffer`1<T> local87 = .Item

		    System.Int32 local88 = .Length

		    if (local88 <= 0)
                goto INSN_18354C2BE
            endif
		    ulong local89 = 0
		    ulong local90 = 0
		    System.Int64 local91 = 8

		    local90..ctor()
		    System.Int64 local95 = 1

		    ProjectM.CastleBuilding.Placement.GetPlacementResult.AddBlockReason(local89, local14, local14, local95) //(NativeMultiHashMap`2 internalTileModelBlockReasons, Int32 internalIndex, InternalTileModelBlockReasonData blockReasonData, Boolean avoidDuplicates)

		    INSN_18354C2BE:

		    .Clear()
		    ulong local96 = 0

		    ProjectM.CastleBuilding.Placement.GetPlacementResult/MergedPlacementJobData local97 = ProjectM.CastleBuilding.Placement.GetPlacementResult.GetMergedPlacementJobData(local89) //(JobData& jobData)
		      = local97.
		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> local101 = local97.GetTileData
		    Unity.Entities.LookupCache local102 = local97.GetTileData.m_Cache
		    Unity.Entities.BufferFromEntity`1<Unity.Entities.LinkedEntityGroup> local103 = local97.GetLinkedEntityGroup
		      = local97.



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Void CheckCastleAreas(ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation& operation, ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData& jobData, Unity.Collections.NativeKeyValueArrays`2<Unity.Mathematics.int2,ProjectM.PlacementData> mergedPlacementKeyValuePair, Unity.Collections.NativeHashMap`2<Unity.Mathematics.int2,ProjectM.CastleBuilding.Placement.GetPlacementResult/TileCastleAreaData> castleAreaPerWorldTile, System.Int32 internalIndex, ProjectM.CastleAreaRequirement& castleAreaRequirement, Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData>& internalTileModelBlockReasons, Unity.Collections.NativeHashMap`2<System.Int32,Unity.Entities.Entity>& newCastleHeartConnections, ProjectM.CastleBuilding.CastleArea& inCastleArea)
		ulong local10 = 0
		System.Int32 80 = 80
		ulong local12 = 0
		System.Int32 80 = 80
		System.Int32 80 = 80
		System.Int32 80 = 80
		ulong local16 = 0
		System.Int32 80 = 80
		ulong local18 = 0
		System.Int32 80 = 80
		ulong local19 = 0
		local16.m_value = local19
		local16. = local19
		local16. = local19
		local16. = local19

		if ( != local19)

		    System.Boolean isCreated = .IsCreated

		    if (isCreated != False)

		        if (get_IsCreated != 1)

		            if (get_IsCreated != 3)
		            else
		                Unity.Entities.Entity characterEntity = operation.CharacterEntity

		                System.Boolean boolean = .HasComponent(characterEntity) //(Entity entity)

		                if (boolean == False)
                            goto INSN_1835442AA
                        endif
		                Unity.Entities.Entity characterEntity2 = operation.CharacterEntity

		                System.Boolean boolean2 = .HasComponent(characterEntity2) //(Entity entity)

		                if (boolean2 == False)
                            goto INSN_1835442AA
                        endif

		                T item = .Item
		                Unity.Entities.Entity characterEntity3 = operation.CharacterEntity
		                  = .

		                ProjectM.ControlledBy item2 = .Item
		            endif
                    

		            if (constant50 == 0)
                        goto INSN_183543A60
                    endif

		            if (constant50 == 0)
                        goto INSN_183543A59
                    endif

		            if (constant50 == 1)
                        goto INSN_183543A59
                    endif
		            ulong local30 = 0

		            System.String string = System.String.Format("NotImplementedError {0}", item2) //(String format, Object arg0)

		            UnityEngine.Debug.LogError(string) //(Object message)

		            INSN_183543A59:

		            INSN_183543A60:

		            if ( <= local10)
                        goto INSN_18354429B
                    endif

		            System.Boolean boolean3 = string.TryGetValue()

		            if ( != local10)
                        goto INSN_183543ACF
                    endif
		            ulong local35 = 0

		            System.Boolean isRoad = string.IsRoad()

		            if (isRoad == False)
                        goto INSN_183543ACF
                    endif
		            ulong local38 = 0

		            INSN_183543ACF:

		            if (local38 != 0)
                        goto INSN_183543C52
                    endif

		            System.Boolean boolean4 = string.TryGetValue(local35, local30) //(TKey key, TValue& item)

		            if (boolean4 != False)
                        goto INSN_183543BD9
                    endif
		            Unity.Entities.Entity existingEntity = operation.ExistingEntity

		            System.Boolean boolean5 = .HasComponent(existingEntity) //(Entity entity)

		            if (boolean5 == False)
                        goto INSN_183543C52
                    endif

		            T item3 = .Item
		              = .

		            System.Boolean boolean6 = .TryGetSyncedEntity()

		            if (boolean6 == False)
                        goto INSN_183543C52
                    endif
		            ulong local47 = 0

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (boolean6 == False)
                        goto INSN_183543C52
                    endif

		            ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId internalOrExternalEntityId = ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId.FromExternalEntity()

		            INSN_183543BD9:
		            ulong local53 = 0

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (internalOrExternalEntityId == 0)
                        goto INSN_183543C52
                    endif
		            System.Int64 local57 = 1

		            ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId internalOrExternalEntityId2 = ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId.FromExternalEntity()

		            INSN_183543C52:

		            System.Boolean boolean7 = .HasComponent()

		            if (boolean7 == False)
                        goto INSN_183543C9A
                    endif

		            ProjectM.UserOwner item4 = .Item
		              = item4.

		            INSN_183543C9A:

		            [instruction error - managed method being called is null]
		              = item4.

		            if (local57 == 0)
                        goto INSN_183544126
                    endif

		            System.Boolean isValid = .IsValid()

		            if (isValid == False)
                        goto INSN_183544122
                    endif
		            Unity.Entities.LookupCache m_Cache = jobData.GetTeam.m_Cache
		            Unity.Collections.NativeHashMap`2<ProjectM.CastleBuilding.CastleArea,Unity.Entities.Entity> teamsFromCastleArea = jobData.TeamsFromCastleArea

		            System.Boolean boolean8 = ProjectM.CastleBuilding.CastleArea.TryGetTeamForCastleArea()

		            if (boolean8 != False)
                        goto INSN_183543DB5
                    endif
		            ulong local71 = 0

		            UnityEngine.Debug.LogWarning("Did not find a team for CastleArea in GetPlacementResult!") //(Object message)

		            INSN_183543DB5:
		            ulong local72 = 0
		            boolean8.m_value = teamsFromCastleArea
		            boolean8. = m_Cache

		            ..ctor(local71) //(Entity value)

		            if (boolean8 == True)
                        goto INSN_183543FD3
                    endif

		            if (boolean8 == True)
                        goto INSN_183543F58
                    endif

		            if (boolean8 != True)
                        goto INSN_183544122
                    endif
		            System.Int64 local74 = 1

		            System.Boolean isAllies = .IsAllies(local71, local72) //(Team team, Team targetTeam)

		            System.Boolean boolean9 = .HasComponent()

		            if (boolean9 == False)
                        goto INSN_183544122
                    endif

		            [instruction error - managed method being called is null]

		            if (boolean9 == False)
                        goto INSN_183544122
                    endif

		            Unity.Entities.DynamicBuffer`1<T> item5 = local74.Item

		            System.Int32 length = local74.Length

		            if (length <= 0)
                        goto INSN_18354411F
                    endif

		            T item6 = local74.Item

		            Unity.Entities.Entity syncedEntityOrNull = local74.GetSyncedEntityOrNull()

		            [instruction error - managed method being called is null]

		            if (syncedEntityOrNull == 0)
                        goto INSN_183543F3A
                    endif

		            if (syncedEntityOrNull != 2)
                        goto INSN_183544122
                    endif

		            INSN_183543F3A:
		            local10 += 1

		            System.Int32 length2 = syncedEntityOrNull.Length

		            INSN_183543F58:

		            System.Boolean boolean10 = .HasTeamAllies()

		            if (boolean10 == False)
                        goto INSN_183543FAC
                    endif

		            Unity.Entities.DynamicBuffer`1<ProjectM.TeamAllies> teamAllies = .GetTeamAllies()

		            System.Int32 length3 = .Length
		            System.Boolean local90 = length3 == 0

		            INSN_183543FAC:
		            ulong local91 = 0

		            System.Boolean boolean11 = .HasUserTeam()

		            if (boolean11 == False)
                        goto INSN_183544126
                    endif

		            INSN_183543FD3:
		            System.Int64 local95 = 1

		            System.Boolean isAllies2 = .IsAllies(local10, local91) //(Team team, Team targetTeam)

		            System.Boolean boolean12 = .HasComponent()

		            if (boolean12 == False)
                        goto INSN_183544122
                    endif

		            [instruction error - managed method being called is null]

		            if (boolean12 == False)
                        goto INSN_183544122
                    endif

		            Unity.Entities.DynamicBuffer`1<T> item7 = local95.Item

		            System.Int32 length4 = local95.Length

		            if (length4 <= 0)
                        goto INSN_18354411F
                    endif

		            T item8 = local95.Item

		            Unity.Entities.Entity syncedEntityOrNull2 = local95.GetSyncedEntityOrNull()

		            [instruction error - managed method being called is null]

		            if (syncedEntityOrNull2 == 0)
                        goto INSN_183544106
                    endif

		            if (syncedEntityOrNull2 != 2)
                        goto INSN_183544122
                    endif

		            INSN_183544106:
		            local10 += 1

		            System.Int32 length5 = syncedEntityOrNull2.Length

		            INSN_18354411F:
		            ulong local106 = 0

		            INSN_183544122:

		            INSN_183544126:

		            if (length5 == -3)
                        goto INSN_1835442DB
                    endif

		            if (constant140 != 2)
                        goto INSN_183544262
                    endif

		            if (local106 != 0)
                        goto INSN_183544262
                    endif
		            ulong local107 = 0
		            ulong local108 = 0
		            System.Int64 local109 = 13

		            local108..ctor()
		            System.Int64 local113 = 1

		            ProjectM.CastleBuilding.Placement.GetPlacementResult.AddBlockReason(local107, local109, local10, local113) //(NativeMultiHashMap`2 internalTileModelBlockReasons, Int32 internalIndex, InternalTileModelBlockReasonData blockReasonData, Boolean avoidDuplicates)

		            INSN_183544262:
		            local10 += 1
		             += 8

		            INSN_18354429B:

		            local57.Dispose()

		            INSN_1835442AA:
		        endif
                
		        return

		        INSN_1835442DB:

		        if ( != local10)
                    goto INSN_183544262
                endif

		        if (operation != 0)
                    goto INSN_1835444D9
                endif
		        ulong local114 = 0
		        ulong local115 = 0

		        if (local18 != 0)
                    goto INSN_18354440D
                endif

		        local115..ctor()

		        ProjectM.CastleBuilding.Placement.GetPlacementResult.AddBlockReason()

		        INSN_18354440D:

		        ..ctor()

		        ProjectM.CastleBuilding.Placement.GetPlacementResult.AddBlockReason()

		        INSN_1835444D9:

		        System.Boolean boolean13 = .HasComponent()

		        if (boolean13 == False)
                    goto INSN_183544663
                endif

		        ProjectM.CastleBuilding.CastleHeart item9 = .Item

		        System.Boolean boolean14 = .CanBuild()

		        if (boolean14 != False)
                    goto INSN_183544663
                endif
		        ulong local129 = 0
		        ulong local130 = 0

		        local130..ctor()

		        ProjectM.CastleBuilding.Placement.GetPlacementResult.AddBlockReason()

		        INSN_183544663:
		        ulong local137 = 0

		        System.Boolean isValid2 = .IsValid()

		        if (isValid2 == False)
                    goto INSN_18354483B
                endif

		        ..ctor(local137) //(Entity value)
		        ulong local141 = 0
		        ulong local142 = 0

		        ..ctor(local137) //(Entity value)

		        System.Boolean isAllies3 = .IsAllies(local137, local142) //(Team team, Team targetTeam)

		        if (isAllies3 != False)
                    goto INSN_18354483B
                endif
		        ulong local145 = 0
		        ulong local146 = 0

		        local146..ctor()

		        ProjectM.CastleBuilding.Placement.GetPlacementResult.AddBlockReason()

		        INSN_18354483B:

		        if (constant176 != 1)
                    goto INSN_183544269
                endif
		        Unity.Entities.Entity existingEntity2 = operation.ExistingEntity

		        System.Boolean boolean15 = .HasComponent(existingEntity2) //(Entity entity)

		        if (boolean15 == False)
                    goto INSN_183544269
                endif

		        T item10 = .Item
		          = .

		        System.Boolean isValid3 = .IsValid()

		        if (isValid3 == False)
                    goto INSN_183544269
                endif



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Void AddBlockReason(Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData> internalTileModelBlockReasons, System.Int32 internalIndex, ProjectM.CastleBuilding.Placement.BlockReason blockReason, System.Boolean avoidDuplicates)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 80 = 80

		internalTileModelBlockReasons..ctor()

		ProjectM.CastleBuilding.Placement.GetPlacementResult.AddBlockReason()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Void AddBlockReason(Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData> internalTileModelBlockReasons, System.Int32 internalIndex, ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData blockReasonData, System.Boolean avoidDuplicates)
		ulong local4 = 0
		System.Int32 120 = 120
		ulong local5 = 0
		System.Int32 80 = 80

		if (avoidDuplicates != False)

		    Unity.Collections.NativeMultiHashMap`2/Enumerator<TKey,TValue> local6 = .GetValuesForKey(internalTileModelBlockReasons) //(TKey key)
		      = local6.



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Void CheckRestrictionAreas(ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation& operation, ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData& jobData, Unity.Collections.NativeKeyValueArrays`2<Unity.Mathematics.int2,ProjectM.PlacementData> mergedPlacementKeyValuePair, ProjectM.BoundsMinMax worldBounds, Unity.Mathematics.int2 tilePosition, System.Int32 internalIndex, Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData>& internalTileModelBlockReasons)
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 80 = 80
		ulong local9 = 0
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 80 = 80

		if ( == local10)
		    Unity.Entities.Entity local12 = operation.CharacterEntity

		    System.Boolean local13 = .HasComponent(local12) //(Entity entity)

		    if (local13 == False)
		        ulong local14 = 0

		        [instruction error - managed method being called is null]
		        ulong local15 = 0

		        ..ctor()
		    else
		        Unity.Entities.Entity local16 = operation.CharacterEntity

		        T local17 = .Item
		          = .
		    endif
            
		    ulong local19 = 0
		    System.Int64 local20 = 64

		    Unity.Collections.NativeList`1<Unity.Entities.Entity> local22 = ProjectM.Tiles.TileModelSpatialLookupShared.GetEntities()
		    ulong local23 = 0
		    Unity.Entities.Entity local24 = operation.CharacterEntity

		    ProjectM.CastleBuilding.Placement.BlockReason local27 = ProjectM.CastleBuilding.Placement.GetPlacementResult.CheckIfInRestrictionArea()

		    if (local27 == constant19)
                goto INSN_183547CA4
            endif

		    ..ctor()
		    System.Int64 local31 = 1

		    ProjectM.CastleBuilding.Placement.GetPlacementResult.AddBlockReason()

		    INSN_183547CA4:
		      = mergedPlacementKeyValuePair.

		    if (local10 <= 0)
                goto INSN_183547E9B
            endif
		    Unity.Collections.NativeArray`1<TValue> local32 = mergedPlacementKeyValuePair.Values



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Void CheckMapZoneRestrictions(ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation& operation, ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData& jobData, Unity.Collections.NativeKeyValueArrays`2<Unity.Mathematics.int2,ProjectM.PlacementData> mergedPlacementKeyValuePair, ProjectM.BoundsMinMax worldBounds, System.Int32 internalIndex, Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData>& internalTileModelBlockReasons)
		ulong local6 = 0
		System.Int32 84 = 84
		System.Int32 80 = 80

		if ( == 0)
		    Unity.Entities.Entity tileModelPrefab = operation.TileModelPrefab

		    System.Boolean boolean = .HasComponent(tileModelPrefab) //(Entity entity)

		    if (boolean != False)

		        Unity.Collections.NativeList`1<Unity.Entities.Entity> entities = ProjectM.Tiles.TileModelSpatialLookupShared.GetEntities()
		        ulong local15 = 0

		        System.Int32 length = .Length

		        if (length > 0)

		            Unity.Entities.Entity item = .Item

		            System.Boolean boolean2 = .HasComponent(item) //(Entity entity)

		            if (boolean2 != False)

		                System.Boolean boolean3 = .HasComponent(item) //(Entity entity)

		                if (boolean3 != False)

		                    Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		                    ulong local22 = 0
		                      = mergedPlacementKeyValuePair.

		                    if (item2 > 0)
		                        //UNKNOWN CLASS OFFSET READ HERE

		                        Unity.Mathematics.float2 float2 = ProjectM.Tiles.SpaceConversion.TileToWorld()

		                        Unity.Entities.DynamicBuffer`1<Unity.Mathematics.float2> dynamicBuffer = .Reinterpret<Unity.Mathematics.float2>()

		                        Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		                        System.Boolean isInPolygon = ProjectM.Terrain.PolygonUtilities.IsInPolygon()

		                        if (isInPolygon != False)

		                            T item3 = .Item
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

		                            if (item3 != 3)
                                        goto INSN_183546ED4
                                    endif
		                        endif
                                
		                        local22 += 1
		                         += 8
		                    endif
                            
		                endif
                        
		                local15 += 1

		                System.Int32 length2 = .Length

		                INSN_183546ED4:
		                ulong local33 = 0

		                System.Int32 length3 = .get_Length()
		                  = length3.
		                ulong local36 = 0

		                ..ctor()
		                ulong local39 = 0
		                System.Int64 local40 = 17

		                ..ctor()
		                System.Int64 local42 = 1

		                ProjectM.CastleBuilding.Placement.GetPlacementResult.AddBlockReason(local36, local40, local39, local42) //(NativeMultiHashMap`2 internalTileModelBlockReasons, Int32 internalIndex, InternalTileModelBlockReasonData blockReasonData, Boolean avoidDuplicates)
		            endif
                    
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static ProjectM.CastleBuilding.Placement.BlockReason CheckIfInRestrictionArea(Unity.Entities.Entity characterEntity, ProjectM.Team characterTeam, ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation& operation, ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData& jobData, Unity.Collections.NativeList`1<Unity.Entities.Entity> restrictionAreas, Unity.Mathematics.int2 tilePosition, ProjectM.Tiles.PlacementTypeData placementTypes)
		ulong local7 = 0

		Unity.Mathematics.float2 float2 = ProjectM.Tiles.SpaceConversion.TileToWorld()
		Unity.Entities.Entity characterEntity = operation.CharacterEntity
		ulong local11 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		ulong local13 = 0

		System.Int32 length = characterEntity.Length

		if (length > 0)

		    Unity.Entities.Entity item = characterEntity.Item

		    System.Boolean boolean = .HasComponent(item) //(Entity entity)

		    if (boolean != False)

		        System.Boolean boolean2 = .HasComponent(item) //(Entity entity)

		        if (boolean2 != False)

		            System.Boolean boolean3 = .HasComponent(item) //(Entity entity)

		            if (boolean3 == False)

		                T item2 = .Item
		                  = .
		                  = .
		                  = .

		                Unity.Mathematics.float3 position = .Position
		                System.Single single = position.z

		                T item3 = .Item
		                  = .
		                  = .
		                  = .
		                  = .

		                if (item3 != 0)
		                endif
                        
		                  = .

		                if (constant37 != 0)
                            goto INSN_1835469EF
                        endif
		                //UNKNOWN CLASS OFFSET READ HERE
		                //UNKNOWN CLASS OFFSET READ HERE

		                System.Boolean boolean4 = .CheckAnyOrAll()

		                if (boolean4 == False)
                            goto INSN_183546B45
                        endif

		                INSN_1835469EF:
		                ulong local28 = 0

		                if (local28 == 0)
                            goto INSN_183546B45
                        endif

		                if ( == 0)
                            goto INSN_183546BA8
                        endif
		                Unity.Entities.Entity tileModelPrefab = operation.TileModelPrefab

		                System.Boolean boolean5 = .HasComponent(tileModelPrefab) //(Entity entity)

		                if (boolean5 == False)
                            goto INSN_183546A74
                        endif
		                Unity.Entities.Entity tileModelPrefab2 = operation.TileModelPrefab

		                ProjectM.CastleAreaRequirement item4 = .Item

		                if (item4 == 0)
                            goto INSN_183546B45
                        endif

		                INSN_183546A74:

		                System.Boolean boolean6 = .HasComponent(item) //(Entity entity)

		                if (boolean6 != False)
                            goto INSN_183546AA7
                        endif
		                ulong local34 = 0

		                [instruction error - managed method being called is null]

		                ..ctor()

		                INSN_183546AA7:

		                T item5 = .Item
		                  = .
		                ulong local38 = 0

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]

		                if (item5 == 0)
                            goto INSN_183546B45
                        endif
		                  = characterTeam.

		                System.Boolean isAllies = .IsAllies()

		                if (isAllies == False)
                            goto INSN_183546BA4
                        endif
		            endif
                    
		        endif
                
		        local13 += 1

		        System.Int32 length2 = item.Length
		    endif
            
		    ulong local43 = 0
		    return local43

		    INSN_183546BA4:

		    INSN_183546BA8:



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Void CheckPlacementHistory(ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation& operation, ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData& jobData, Unity.Collections.NativeKeyValueArrays`2<Unity.Mathematics.int2,ProjectM.PlacementData> mergedPlacementKeyValuePair, ProjectM.BoundsMinMax worldBounds, System.Int32 internalIndex, Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData>& internalTileModelBlockReasons)
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 80 = 80
		ulong local9 = 0

		System.Int32 local10 = .Length

		if (local10 == 0)

		    System.Int32 local11 = .Length

		    if (local11 == 0)
                goto INSN_1835479D7
            endif
		endif
        
		ulong local12 = 0
		System.Int32 2 = 2

		..ctor(local12, 2) //(Int32 capacity, Allocator allocator)
		ulong local13 = 0
		ulong local14 = 0
		System.Int32 2 = 2

		..ctor(local14, 2) //(Int32 capacity, Allocator allocator)

		System.Int32 local15 = .Length

		if (local9 >= local15)
            goto INSN_1835474DB
        endif

		T local16 = .Item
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
		  = .
		  = .
		ulong local19 = 0

		ProjectM.BoundsMinMax local20 = ProjectM.BoundsMinMax.Intersection()
		ulong local22 = 0

		System.Boolean local23 = .IsEmpty()

		if (local23 != False)
            goto INSN_1835474D3
        endif

		.Clear()
		ulong local24 = 0

		Unity.Mathematics.int2 local25 = ProjectM.Tiles.SpaceConversion.WorldToTile(local13) //(float2 pos)
		ulong local27 = 0

		ProjectM.Tiles.TileRotation local28 = ProjectM.Tiles.TileUtility.GetTileRotationFromQuaternion()
		ulong local29 = 0

		ProjectM.CastleBuilding.Placement.GetPlacementResult/MergedPlacementJobData local30 = ProjectM.CastleBuilding.Placement.GetPlacementResult.GetMergedPlacementJobData()
		  = local30.
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> local31 = local30.GetTileData
		Unity.Entities.LookupCache local32 = local30.GetTileData.m_Cache
		Unity.Entities.BufferFromEntity`1<Unity.Entities.LinkedEntityGroup> local33 = local30.GetLinkedEntityGroup
		  = local30.



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Boolean ContainsAttachment(Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalAttachTileModelData> attachments, ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId child, ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId parent)
		ulong local3 = 0

		System.Int32 length = attachments.Length

		if (length > 0)

		    T item = .Item
		      = .

		    System.Boolean boolean = ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId.op_Equality()

		    if (boolean != False)

		        System.Boolean boolean2 = ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId.op_Equality()

		        if (boolean2 != False)
                    goto INSN_183548277
                endif
		    endif
            
		    local3 += 1

		    System.Int32 length2 = attachments.Length
		endif
        
		ulong local15 = 0
		return local15

		INSN_183548277:



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Void CancelIfOnlyUpgradeableAndNotUpgrading(ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation& operation, ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData& jobData, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel> internalTileModels, Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelPlacementResults> internalTileModelsPlacementResults, Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData> internalTileModelBlockReasons)
		ulong local5 = 0
		System.Int32 80 = 80
		ulong local7 = 0

		if (constant10 == local7)

		    System.Int32 length = internalTileModels.Length

		    if (length > 0)

		        ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel item = internalTileModels.Item
		        //UNKNOWN CLASS OFFSET READ HERE
		        //UNKNOWN CLASS OFFSET READ HERE
		        //UNKNOWN CLASS OFFSET READ HERE
		        //UNKNOWN CLASS OFFSET READ HERE
		        //UNKNOWN CLASS OFFSET READ HERE

		        System.Boolean boolean = .HasComponent()

		        if (boolean != False)

		            ProjectM.UpgradeableFromTileModel item2 = .Item

		            ProjectM.UpgradeableFromTileModelData value = .Value

		            if (constant23 != local5)
		                ulong local13 = 0
		                ulong local14 = 0

		                local14..ctor()
		                System.Int64 local16 = 1

		                ProjectM.CastleBuilding.Placement.GetPlacementResult.AddBlockReason(local14, local5, local5, local16) //(NativeMultiHashMap`2 internalTileModelBlockReasons, Int32 internalIndex, InternalTileModelBlockReasonData blockReasonData, Boolean avoidDuplicates)
		            endif
                    
		            local5 += 1
		             += 104

		            System.Int32 length2 = internalTileModels.Length
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Void CanclePlacementsBasedOnDependencyTree(Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel> internalTileModels, Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelDependency> dependencyTree, Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelPlacementResults> internalTileModelsPlacementResults, Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData> internalTileModelBlockReasons, System.Int32& dependencyTreeIterations)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 80 = 80
		ulong local7 = 0
		ulong local8 = 0
		ulong local9 = 0

		System.Int32 local10 = internalTileModels.Length

		if (local10 > 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Boolean local11 = dependencyTree.ContainsKey(local9) //(TKey key)

		    if (local11 != False)

		        Unity.Collections.NativeMultiHashMap`2/Enumerator<System.Int32,ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelDependency> local12 = dependencyTree.GetValuesForKey()
		        System.Boolean local13 = local12.isFirst



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Void CancleReplacements(Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelPlacementResults> internalTileModelsPlacementResults, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalDestroyTileModelData> finalReplacements)
		System.Int32 104 = 104
		ulong local3 = 0

		System.Int32 length = finalReplacements.Length

		if (length > 0)

		    ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalDestroyTileModelData item = finalReplacements.Item
		    ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId entityCausedDestruction = item.EntityCausedDestruction
		    ProjectM.Tiles.PlacementTypeData placementTypes = item.PlacementTypes
		    ProjectM.Tiles.PlacementTypeFloorFlags floorFlags = item.PlacementTypes.FloorFlags
		    ProjectM.Tiles.PlacementTypeData replaces = item.Replaces
		    ProjectM.Tiles.PlacementTypeFloorFlags floorFlags2 = item.Replaces.FloorFlags

		    if (entityCausedDestruction != 0)

		        System.Int32 value = .Value
		        System.Int64 local13 = value * 104

		        if (constant20 == 0)

		            finalReplacements.set_Item(local3, local3) //(Int32 index, T value)
		        endif
                
		        local3 += 1

		        System.Int32 length2 = finalReplacements.Length
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Void CanclePlacementsBasedOnInternalReplacements(Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelPlacementResults> internalTileModelsPlacementResults, Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData> internalTileModelBlockReasons, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalDestroyTileModelData> finalReplacements)
		System.Int32 104 = 104
		System.Int32 80 = 80
		ulong local5 = 0
		ulong local6 = 0

		System.Int32 length = finalReplacements.Length

		if (length > 0)

		    ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalDestroyTileModelData item = finalReplacements.Item
		    ProjectM.Tiles.PlacementTypeData replaces = item.Replaces

		    if (item != 0)

		        System.Int32 value = finalReplacements.Value
		        System.Int64 local15 = value * 104

		        if (constant19 != local6)
		            ulong local16 = 0
		            local15.m_value = replaces
		            local15. = 
		            local15. = 
		            local15. = 
		            local15. = 
		            local15. = 
		            ulong local17 = 0

		            local17..ctor()

		            ProjectM.CastleBuilding.Placement.GetPlacementResult.AddBlockReason(local17, value, local6, True) //(NativeMultiHashMap`2 internalTileModelBlockReasons, Int32 internalIndex, InternalTileModelBlockReasonData blockReasonData, Boolean avoidDuplicates)
		        endif
                
		        local6 += 1

		        System.Int32 length2 = finalReplacements.Length
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Void CancleAttachments(ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData& jobData, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel> internalTileModels, Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelPlacementResults> internalTileModelsPlacementResults, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalDestroyTileModelData> finalReplacements, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalAttachTileModelData> finalAttachments)
		System.Int32 112 = 112
		ulong local6 = 0
		ulong local7 = 0

		System.Int32 length = local7.Length

		if (length > 0)

		    T item = local7.Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    if (item != 0)

		        System.Int32 value = local7.Value
		        System.Int64 local12 = value * 104

		        if (constant30 == 0)

		            value.set_Item(local7, local7) //(Int32 index, T value)
		        endif
                
		    endif
            

		    System.Boolean boolean = ProjectM.CastleBuilding.Placement.GetPlacementResult.TryGetExistingEntity()

		    if (boolean == False)
                goto INSN_183542A08
            endif

		    System.Boolean boolean2 = ProjectM.CastleBuilding.Placement.GetPlacementResult.TryGetExistingEntity()

		    if (boolean2 == False)
                goto INSN_183542A08
            endif

		    System.Boolean boolean3 = .HasComponent()

		    if (boolean3 != False)
                goto INSN_1835428CA
            endif

		    System.Boolean boolean4 = .HasComponent()

		    if (boolean4 == False)
                goto INSN_1835426BF
            endif

		    ProjectM.PrefabGUID item2 = .Item

		    INSN_1835426BF:
		    ulong local24 = 0

		    [instruction error - managed method being called is null]
		    System.Int32 local25 = item2.GuidHash

		    System.Boolean boolean5 = .HasComponent()

		    if (boolean5 == False)
                goto INSN_1835426F2
            endif

		    ProjectM.PrefabGUID item3 = .Item

		    INSN_1835426F2:
		    ulong local28 = 0

		    [instruction error - managed method being called is null]
		    System.Int32 local29 = item3.GuidHash
		    System.Object[] local32 = new System.Object[4]
		    local32[0] = local32
		    local32[1] = local30
		    local32[2] = local30
		    local32[3] = local31

		    System.String string = System.String.Format("GetPlacement Error - We are attempting to attach a child to a parent, but the child isn't attachable. This causes undefined behaviour so we're triggering a crash. Child was: {0} (Internal? {1}), Parent was: {2} (Internal? {3})", local32) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)

		    Unity.Entities.DynamicBuffer`1<T> item4 = string.Item
		    ulong local37 = 0
		    ulong local38 = 0

		    string.set_Item(local37, internalTileModelsPlacementResults) //(Int32 index, T value)

		    INSN_1835428CA:

		    Unity.Entities.DynamicBuffer`1<T> item5 = string.Item
		    ulong local40 = 0

		    System.Int32 length2 = string.Length

		    if (length2 <= 0)
                goto INSN_1835429F3
            endif
		    System.Int32 1 = 1

		    T item6 = string.Item
		      = .

		    System.Boolean boolean6 = .TryGetSyncedEntity()

		    if (boolean6 == False)
                goto INSN_183542966
            endif
		    ulong local45 = 0

		    [instruction error - managed method being called is null]

		    INSN_183542966:
		    local40 += 1

		    System.Int32 length3 = .Length

		    if (1 == 0)
                goto INSN_1835429F3
            endif

		    local29.set_Item(local7, local45) //(Int32 index, T value)

		    INSN_1835429F3:

		    INSN_183542A08:
		    ulong local47 = 0

		    System.Boolean boolean7 = ProjectM.CastleBuilding.Placement.GetPlacementResult.ContainsReplaceData()

		    if (boolean7 == False)
                goto INSN_183542AA4
            endif

		    local29.set_Item(local7, local47) //(Int32 index, T value)

		    INSN_183542AA4:
		    ulong local50 = 0

		    System.Boolean boolean8 = ProjectM.CastleBuilding.Placement.GetPlacementResult.ContainsReplaceData()

		    if (boolean8 == False)
                goto INSN_183542B3F
            endif

		    local29.set_Item(local7, local50) //(Int32 index, T value)

		    INSN_183542B3F:
		    local7 += 1

		    System.Int32 length4 = local29.Length
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Boolean TryGetExistingEntity(ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId id, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel> internalTileModels, Unity.Entities.Entity& resultEntity)

		if ( != 0)

		    System.Int32 value = id.Value

		    T item = .Item
		    ulong local5 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (item != 0)
                goto INSN_18355391F
            endif
		    resultEntity.Index = 0
		else
		    ulong local9 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if ( == 0)
		        resultEntity.Index = 0
		    else
		        ulong local13 = 0

		        [instruction error - managed method being called is null]
		        resultEntity.Index = 
		        ulong local14 = 0
		    endif
            
		    return local14



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> GetDetachments(ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData& jobData, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel> internalTileModels, Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelPlacementResults> internalTileModelsPlacementResults, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalAttachTileModelData> finalAttachments, Unity.Collections.NativeMultiHashMap`2<System.Int32,Unity.Entities.Entity> attachedExternalEntitiesInNewBoundsByInternalIndex, Unity.Collections.NativeMultiHashMap`2<System.Int32,Unity.Entities.Entity> attachedExternalEntitiesInOldBoundsByInternalIndex, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData>& detachments)
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 112 = 112
		ulong local9 = 0
		ulong local10 = 0
		System.Int32 112 = 112
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 112 = 112
		ulong local13 = 0
		ulong local14 = 0
		System.Int32 2 = 2

		..ctor(local14, 2) //(Int32 initialCapacity, Allocator allocator)
		ulong local15 = 0
		local13.m_value = local13

		System.Int32 local16 = internalTileModelsPlacementResults.Length

		if (local16 > 0)
		    ulong local17 = 0

		    ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelPlacementResults local18 = internalTileModelsPlacementResults.Item
		    ulong local19 = 0
		    ProjectM.Tiles.PlacementTypeObjectFlags local20 = local18.MatchingFlags.ObjectFlags
		    ProjectM.Tiles.PlacementTypeUnitFlags local21 = local18.MatchingFlags.UnitFlags
		    ProjectM.Tiles.PlacementTypeObjectFlags local22 = local18.AllExistingFlags.ObjectFlags
		    ProjectM.Tiles.PlacementTypeUnitFlags local23 = local18.AllExistingFlags.UnitFlags

		    [instruction error - managed method being called is null]
		    ulong local24 = 0

		    [instruction error - managed method being called is null]

		    if (local18 == 0)
		        //UNKNOWN CLASS OFFSET READ HERE
		        //UNKNOWN CLASS OFFSET READ HERE
		        //UNKNOWN CLASS OFFSET READ HERE
		        //UNKNOWN CLASS OFFSET READ HERE
		        //UNKNOWN CLASS OFFSET READ HERE

		        if (constant32 != 0)



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Void SetupPlacementResult(ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation& operation, ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData& jobData, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel> internalTileModels, Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBounds> internalTileModelBounds, Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelPlacementResults> internalTileModelsPlacementResults, Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData> internalTileModelBlockReasons, Unity.Collections.NativeHashMap`2<System.Int32,Unity.Entities.Entity> newCastleHeartConnections, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalDestroyTileModelData> finalReplacements, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalAttachTileModelData> finalAttachments, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> detachments, ProjectM.CastleBuilding.Placement.PlacementResult& result)
		ulong local11 = 0
		ulong local16 = 0
		System.Int32 104 = 104
		System.Int32 112 = 112
		System.Int32 104 = 104

		System.Nullable`1<ProjectM.Team> nullable = ProjectM.CastleBuilding.Placement.GetPlacementResult.TryGetUserTeam()
		System.Boolean keepTeamDuringTransform = operation.KeepTeamDuringTransform
		  = nullable.

		Unity.Collections.Allocator allocator = operation.GetAllocator()

		ProjectM.CastleBuilding.Placement.PlacementResult placementResult = ProjectM.CastleBuilding.Placement.GetPlacementResult.CreateEmtpyResult()
		System.Boolean has_value = placementResult.UserTeam.has_value
		operation.PlacementOperation = constant38
		  = placementResult.
		operation.TileModelPrefab.Version = has_value
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData> tileModelsToCreate = placementResult.TileModelsToCreate
		operation.NewRotation = constant38
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData> tileModelsToMove = placementResult.TileModelsToMove
		operation.ExistingEntity = tileModelsToCreate
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.BlockedTileModelData> tileModelsToBlock = placementResult.TileModelsToBlock
		operation. = tileModelsToMove
		Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.TileModelBlockReasonData> blockReasonsPerBlockedTileModel = placementResult.BlockReasonsPerBlockedTileModel
		operation. = tileModelsToBlock
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.AttachTileModelData> tileModelsToAttach = placementResult.TileModelsToAttach
		operation. = blockReasonsPerBlockedTileModel
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> tileModelsToDestroy = placementResult.TileModelsToDestroy
		operation. = tileModelsToDestroy
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> tileModelsToDetach = placementResult.TileModelsToDetach
		operation. = tileModelsToAttach
		operation. = tileModelsToDetach
		System.Boolean has_value2 = placementResult.UserTeam.has_value
		keepTeamDuringTransform.m_value = constant39
		  = placementResult.
		keepTeamDuringTransform. = has_value2
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData> tileModelsToCreate2 = placementResult.TileModelsToCreate
		keepTeamDuringTransform. = constant39
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData> tileModelsToMove2 = placementResult.TileModelsToMove
		keepTeamDuringTransform. = tileModelsToCreate2
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.BlockedTileModelData> tileModelsToBlock2 = placementResult.TileModelsToBlock
		keepTeamDuringTransform. = tileModelsToMove2
		Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.TileModelBlockReasonData> blockReasonsPerBlockedTileModel2 = placementResult.BlockReasonsPerBlockedTileModel
		keepTeamDuringTransform. = tileModelsToBlock2
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> tileModelsToDestroy2 = placementResult.TileModelsToDestroy
		keepTeamDuringTransform. = blockReasonsPerBlockedTileModel2
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.AttachTileModelData> tileModelsToAttach2 = placementResult.TileModelsToAttach
		keepTeamDuringTransform. = tileModelsToDestroy2
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> tileModelsToDetach2 = placementResult.TileModelsToDetach
		keepTeamDuringTransform. = tileModelsToAttach2
		keepTeamDuringTransform. = tileModelsToDetach2

		Unity.Collections.NativeArray`1<T> nativeArray = Unity.Collections.NativeList`1.op_Implicit()

		operation.AddRange()
		System.Int32 2 = 2

		operation..ctor(2) //(Allocator allocator)
		System.Int32 2 = 2
		ulong local48 = 0

		..ctor(local48, 2) //(Int32 capacity, Allocator allocator)

		System.Int32 length = internalTileModels.Length

		if (length > 0)

		    ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel item = internalTileModels.Item
		      = item.
		      = item.
		    //UNKNOWN CLASS OFFSET READ HERE
		      = item.
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		      = item.
		      = item.
		      = keepTeamDuringTransform.
		      = item.
		    item.PrefabEntity = constant59
		      = keepTeamDuringTransform.
		    item.OldTranslation = tileModelsToDetach2
		      = keepTeamDuringTransform.
		    item. = constant59
		      = keepTeamDuringTransform.
		    item. = tileModelsToDetach2
		      = keepTeamDuringTransform.
		    item. = constant59
		      = keepTeamDuringTransform.
		    item. = tileModelsToDetach2
		      = keepTeamDuringTransform.
		    item. = constant59
		      = keepTeamDuringTransform.
		    item. = tileModelsToDetach2
		      = keepTeamDuringTransform.
		    item. = constant59
		    item. = tileModelsToDetach2

		    ProjectM.CastleBuilding.Placement.GetPlacementResult.SetupPlacementResultBlockReasons()

		    if (constant62 == 1)
                goto INSN_183552D0B
            endif

		    if (constant62 == 0)
                goto INSN_183552C02
            endif

		    if (constant62 == 2)

		        System.Int32 length2 = .Length

		        .Add(local16, length2) //(TKey key, TValue item)

		        System.Boolean boolean = .TryGetValue()

		        .Add(local16) //(T& value)
		        Unity.Entities.Entity existingEntity = operation.ExistingEntity
		        ulong local57 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (boolean != False)
		            Unity.Entities.Entity existingEntity2 = operation.ExistingEntity

		            System.Boolean boolean2 = existingEntity.HasComponent(existingEntity2) //(Entity entity)

		            if (boolean2 == False)

		                existingEntity.Clear()

		                existingEntity.Clear()
		                Unity.Entities.Entity existingEntity3 = operation.ExistingEntity
		                ulong local63 = 0
		                  = existingEntity.
		                  = existingEntity.

		                existingEntity..ctor()

		                ProjectM.CastleBuilding.Placement.GetPlacementResult.AddDestroyDataRecursive()
		            endif
                    
		        endif
                
		        local16 += 1
		         += 44
		         += 104

		        System.Int32 length3 = .Length
		    endif
            

		    System.Int32 length4 = local16.Length

		    if (length4 <= 0)
                goto INSN_18355299F
            endif

		    T item2 = local16.Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    if ( != local16)
                goto INSN_18355297D
            endif

		    if (item2 != 0)
                goto INSN_18355297D
            endif

		    if (item2 == 0)
                goto INSN_183552883
            endif

		    System.Int32 value = local16.Value

		    T item3 = local16.Item
		    ulong local75 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (item3 != 0)
                goto INSN_183552883
            endif

		    System.Boolean boolean3 = .ContainsKey(value) //(TKey key)

		    if (boolean3 == False)
                goto INSN_183552DD2
            endif

		    System.Int32 item4 = .Item

		    INSN_183552883:
		    value = item4

		    System.Int32 item5 = .Item

		    .Clear()
		      = item5.
		      = item5.
		    ulong local81 = 0

		    ..ctor()

		    ProjectM.CastleBuilding.Placement.GetPlacementResult.AddDestroyDataRecursive()

		    INSN_18355297D:
		    local16 += 1

		    System.Int32 length5 = local16.Length

		    INSN_18355299F:
		      = local16.
		    local16.m_value = constant105
		      = local16.
		    local16. = tileModelsToDetach2
		      = local16.
		    local16. = constant105
		      = local16.
		    local16. = tileModelsToDetach2
		      = local16.
		    local16. = constant105
		      = local16.
		    local16. = tileModelsToDetach2
		      = local16.
		    local16. = constant105
		      = local16.
		    local16. = tileModelsToDetach2
		      = local16.
		    local16. = constant105
		    local16. = tileModelsToDetach2

		    ProjectM.CastleBuilding.Placement.GetPlacementResult.AddDetachmentsBasedOnDestroyDatas()

		    System.Int32 length6 = local16.Length

		    if (length6 <= 0)
                goto INSN_183553019
            endif

		    T item6 = local16.Item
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
		      = .
		      = .

		    if (local16 != 0)
                goto INSN_183552FFA
            endif
		      = .

		    if (item6 == 0)
                goto INSN_183552E8F
            endif

		    System.Int32 value2 = local16.Value

		    T item7 = local16.Item
		    ulong local90 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (item7 != 0)
                goto INSN_183552E88
            endif

		    System.Boolean boolean4 = .ContainsKey(value2) //(TKey key)

		    if (boolean4 == False)
                goto INSN_183552E2D
            endif

		    System.Int32 item8 = .Item

		    INSN_183552C02:

		    System.Int32 length7 = .Length

		    .Add(local16, length7) //(TKey key, TValue item)
		    ulong local95 = 0

		    [instruction error - managed method being called is null]

		    System.Boolean boolean5 = local95.TryGetValue()

		    local95.Add(local16) //(T& value)

		    INSN_183552D0B:

		    local95.Add(local16) //(T& value)

		    INSN_183552DD2:

		    System.String string = System.String.Format("GetResult Error - Internal TileModel will not be created (EntityCausedDestruction). This Replacement/Destroy-data should therefore been canceled in a previous step but was somehow not canceled! InternalIndex:{0}", local97) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string) //(Object message)

		    INSN_183552E2D:

		    System.String string2 = System.String.Format("GetResult Error - Internal TileModel will not be created (ChildEntityToAttach). This Attach-data should therefore been canceled in a previous step but was somehow not canceled! InternalIndex:{0}", local101) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string2) //(Object message)

		    INSN_183552E88:

		    INSN_183552E8F:

		    if ( == 0)
                goto INSN_183552F50
            endif

		    System.Int32 value3 = string2.Value
		    value2 = value3

		    T item9 = string2.Item
		    ulong local107 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (item9 != 0)
                goto INSN_183552F49
            endif

		    System.Boolean boolean6 = .ContainsKey(value2) //(TKey key)

		    if (boolean6 == False)
                goto INSN_183552F24
            endif

		    System.Int32 item10 = .Item

		    INSN_183552F24:

		    INSN_183552F49:

		    INSN_183552F50:
		    value2 = item8

		    ProjectM.CastleBuilding.Placement.PlacementEntityId placementEntityId = ProjectM.CastleBuilding.Placement.PlacementEntityId.FromNewOrExistingEntity()

		    ProjectM.CastleBuilding.Placement.PlacementEntityId placementEntityId2 = ProjectM.CastleBuilding.Placement.PlacementEntityId.FromNewOrExistingEntity()
		    System.Int32 128 = 128

		    .Add()

		    INSN_183552FFA:
		    local16 += 1

		    System.Int32 length8 = .Length

		    INSN_183553019:

		    .Dispose()

		    .Dispose()
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Void SetupPlacementResultBlockReasons(Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData> internalTileModelBlockReasons, ProjectM.CastleBuilding.Placement.PlacementResult result, System.Int32 internalIndex, ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel internalTileModel)
		ulong local4 = 0
		System.Int32 120 = 120
		ulong local5 = 0
		Unity.Transforms.Translation local6 = internalTileModel.OldTranslation
		Unity.Transforms.Translation local7 = internalTileModel.OldTranslation
		  = internalTileModel.
		  = internalTileModel.
		  = internalTileModel.
		Unity.Transforms.Translation local10 = internalTileModel.OldTranslation
		  = internalTileModel.
		  = internalTileModel.
		  = internalTileModel.
		Unity.Transforms.Translation local14 = internalTileModel.OldTranslation
		  = internalTileModel.
		  = internalTileModel.
		  = internalTileModel.
		  = internalTileModel.
		  = internalTileModel.
		  = internalTileModel.
		Unity.Transforms.Translation local21 = internalTileModel.OldTranslation
		  = internalTileModel.
		  = internalTileModel.
		Unity.Transforms.Translation local25 = internalTileModel.OldTranslation
		  = internalTileModel.
		  = internalTileModel.
		  = internalTileModel.

		.Add(local4) //(T& value)

		System.Int32 local30 = .Length

		Unity.Collections.NativeMultiHashMap`2/Enumerator<TKey,TValue> local31 = .GetValuesForKey(internalTileModelBlockReasons) //(TKey key)
		  = local31.



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static ProjectM.CastleBuilding.Placement.PlacementResult CreateEmtpyResult(ProjectM.CastleBuilding.Placement.PlacementOperation placementOperation, System.Nullable`1<ProjectM.Team> userTeam, System.Boolean keepTeamDuringTransform, Unity.Collections.Allocator allocator)
		ProjectM.Team local4 = userTeam.value
		ulong local5 = 0
		  = keepTeamDuringTransform.

		..ctor()
		ulong local6 = 0

		..ctor()
		ulong local7 = 0

		..ctor()
		ulong local8 = 0

		..ctor()
		ulong local10 = 0

		..ctor()
		ulong local11 = 0

		..ctor()
		ulong local12 = 0

		..ctor()
		  = local12.
		placementOperation.value__ = constant25
		  = local12.
		placementOperation. = 
		  = local12.
		placementOperation. = constant25
		  = local12.
		placementOperation. = 
		  = local12.
		placementOperation. = constant25
		  = local12.
		placementOperation. = 
		  = local12.
		placementOperation. = constant25
		  = local12.
		placementOperation. = constant25
		  = local12.
		placementOperation. = 
		placementOperation. = constant25
		return placementOperation



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Void AddDetachmentsBasedOnDestroyDatas(ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData& jobData, ProjectM.CastleBuilding.Placement.PlacementResult result)
		ulong local2 = 0
		ulong local3 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		        ulong local8 = 0

		        System.Int32 length2 = .Length

		        if (length2 > 0)

		            T item3 = .Item
		              = .

		            System.Boolean boolean2 = .TryGetSyncedEntity(local3) //(Entity& entity)

		            if (boolean2 != False)

		                System.Boolean boolean3 = .HasComponent(local3) //(Entity entity)

		                if (boolean3 != False)
		                    System.Boolean has_value = result.UserTeam.has_value
		                    jobData.GetPrefabGUID = constant43
		                      = result.
		                    jobData.GetPrefabGUID = has_value
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData> tileModelsToCreate = result.TileModelsToCreate
		                    jobData.GetPrefabGUID = constant43
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData> tileModelsToMove = result.TileModelsToMove
		                    jobData.GetPrefabGUID = tileModelsToCreate
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.BlockedTileModelData> tileModelsToBlock = result.TileModelsToBlock
		                    jobData.GetPrefabGUID = tileModelsToMove
		                    Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.TileModelBlockReasonData> blockReasonsPerBlockedTileModel = result.BlockReasonsPerBlockedTileModel
		                    jobData.GetPrefabGUID = tileModelsToBlock
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> tileModelsToDestroy = result.TileModelsToDestroy
		                    jobData.GetPrefabGUID = blockReasonsPerBlockedTileModel
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.AttachTileModelData> tileModelsToAttach = result.TileModelsToAttach
		                    jobData.GetPrefabGUID = tileModelsToDestroy
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> tileModelsToDetach = result.TileModelsToDetach
		                    jobData.GetPrefabGUID = tileModelsToAttach
		                    jobData.GetPrefabGUID = tileModelsToDetach

		                    System.Boolean boolean4 = ProjectM.CastleBuilding.Placement.GetPlacementResult.ContainsDestroyData()

		                    if (boolean4 != False)
                                goto INSN_183540A45
                            endif
		                    System.Boolean has_value2 = result.UserTeam.has_value
		                    jobData.GetPrefabGUID = constant45
		                      = result.
		                    jobData.GetPrefabGUID = has_value2
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData> tileModelsToCreate2 = result.TileModelsToCreate
		                    jobData.GetPrefabGUID = constant45
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData> tileModelsToMove2 = result.TileModelsToMove
		                    jobData.GetPrefabGUID = tileModelsToCreate2
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.BlockedTileModelData> tileModelsToBlock2 = result.TileModelsToBlock
		                    jobData.GetPrefabGUID = tileModelsToMove2
		                    Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.TileModelBlockReasonData> blockReasonsPerBlockedTileModel2 = result.BlockReasonsPerBlockedTileModel
		                    jobData.GetPrefabGUID = tileModelsToBlock2
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> tileModelsToDestroy2 = result.TileModelsToDestroy
		                    jobData.GetPrefabGUID = blockReasonsPerBlockedTileModel2
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.AttachTileModelData> tileModelsToAttach2 = result.TileModelsToAttach
		                    jobData.GetPrefabGUID = tileModelsToDestroy2
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> tileModelsToDetach2 = result.TileModelsToDetach
		                    jobData.GetPrefabGUID = tileModelsToAttach2
		                    jobData.GetPrefabGUID = tileModelsToDetach2

		                    System.Boolean boolean5 = ProjectM.CastleBuilding.Placement.GetPlacementResult.ContainsDetachData()

		                    if (boolean5 != False)
                                goto INSN_183540A45
                            endif

		                    .Add(local2) //(T& value)
		                else

		                    System.String string = System.String.Format("Entity stored in CastleBuildingAttachToParentsBuffer does no longer exists! parentEntity: {0}, {1}", local35, local36) //(String format, Object arg0, Object arg1)

		                    UnityEngine.Debug.LogError(string) //(Object message)
		                endif
                        
		                local8 += 1

		                System.Int32 length3 = .Length
		            endif
                    

		            System.Boolean boolean6 = .HasComponent()

		            if (boolean6 == False)
                        goto INSN_183540D0D
                    endif

		            Unity.Entities.DynamicBuffer`1<T> item4 = .Item
		            ulong local43 = 0

		            System.Int32 length4 = .Length

		            if (length4 <= 0)
                        goto INSN_183540D0D
                    endif

		            T item5 = .Item
		              = .

		            System.Boolean boolean7 = .TryGetSyncedEntity(local3) //(Entity& entity)

		            if (boolean7 == False)
                        goto INSN_183540CEC
                    endif

		            System.Boolean boolean8 = .HasComponent(local3) //(Entity entity)

		            if (boolean8 == False)
                        goto INSN_183540C6E
                    endif
		            System.Boolean has_value3 = result.UserTeam.has_value
		            jobData.GetPrefabGUID = constant74
		              = result.
		            jobData.GetPrefabGUID = has_value3
		            Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData> tileModelsToCreate3 = result.TileModelsToCreate
		            jobData.GetPrefabGUID = constant74
		            Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData> tileModelsToMove3 = result.TileModelsToMove
		            jobData.GetPrefabGUID = tileModelsToCreate3
		            Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.BlockedTileModelData> tileModelsToBlock3 = result.TileModelsToBlock
		            jobData.GetPrefabGUID = tileModelsToMove3
		            Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.TileModelBlockReasonData> blockReasonsPerBlockedTileModel3 = result.BlockReasonsPerBlockedTileModel
		            jobData.GetPrefabGUID = tileModelsToBlock3
		            Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> tileModelsToDestroy3 = result.TileModelsToDestroy
		            jobData.GetPrefabGUID = blockReasonsPerBlockedTileModel3
		            Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.AttachTileModelData> tileModelsToAttach3 = result.TileModelsToAttach
		            jobData.GetPrefabGUID = tileModelsToDestroy3
		            Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> tileModelsToDetach3 = result.TileModelsToDetach
		            jobData.GetPrefabGUID = tileModelsToAttach3
		            jobData.GetPrefabGUID = tileModelsToDetach3

		            System.Boolean boolean9 = ProjectM.CastleBuilding.Placement.GetPlacementResult.ContainsDestroyData()

		            if (boolean9 != False)
                        goto INSN_183540CEC
                    endif
		            System.Boolean has_value4 = result.UserTeam.has_value
		            jobData.GetPrefabGUID = constant76
		              = result.
		            jobData.GetPrefabGUID = has_value4
		            Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData> tileModelsToCreate4 = result.TileModelsToCreate
		            jobData.GetPrefabGUID = constant76
		            Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData> tileModelsToMove4 = result.TileModelsToMove
		            jobData.GetPrefabGUID = tileModelsToCreate4
		            Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.BlockedTileModelData> tileModelsToBlock4 = result.TileModelsToBlock
		            jobData.GetPrefabGUID = tileModelsToMove4
		            Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.TileModelBlockReasonData> blockReasonsPerBlockedTileModel4 = result.BlockReasonsPerBlockedTileModel
		            jobData.GetPrefabGUID = tileModelsToBlock4
		            Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> tileModelsToDestroy4 = result.TileModelsToDestroy
		            jobData.GetPrefabGUID = blockReasonsPerBlockedTileModel4
		            Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.AttachTileModelData> tileModelsToAttach4 = result.TileModelsToAttach
		            jobData.GetPrefabGUID = tileModelsToDestroy4
		            Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> tileModelsToDetach4 = result.TileModelsToDetach
		            jobData.GetPrefabGUID = tileModelsToAttach4
		            jobData.GetPrefabGUID = tileModelsToDetach4

		            System.Boolean boolean10 = ProjectM.CastleBuilding.Placement.GetPlacementResult.ContainsDetachData()

		            if (boolean10 != False)
                        goto INSN_183540CEC
                    endif

		            .Add(local3) //(T& value)

		            INSN_183540C6E:

		            System.String string2 = System.String.Format("Entity stored in CastleBuildingAttachedChildrenBuffer does no longer exists! childEntity: {0}, {1}", local69, local70) //(String format, Object arg0, Object arg1)

		            UnityEngine.Debug.LogError(string2) //(Object message)

		            INSN_183540CEC:
		            local43 += 1

		            System.Int32 length5 = string2.Length

		            INSN_183540D0D:
		            local3 += 1

		            System.Int32 length6 = .Length
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Boolean ContainsReplaceData(Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalDestroyTileModelData> finalReplacements, ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId entity)
		ulong local2 = 0

		System.Int32 length = finalReplacements.Length

		if (length > 0)

		    T item = .Item

		    System.Boolean boolean = ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId.op_Equality()

		    if (boolean != False)
                goto INSN_18354853C
            endif
		    local2 += 1

		    System.Int32 length2 = finalReplacements.Length
		endif
        
		ulong local10 = 0
		return local10

		INSN_18354853C:



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Boolean ContainsDestroyData(Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> tileModelsToDestroy, Unity.Entities.Entity entity)
		ulong local2 = 0

		System.Int32 length = tileModelsToDestroy.Length

		if (length > 0)

		    T item = .Item

		    [instruction error - managed method being called is null]

		    if (item != 0)
                goto INSN_18354833C
            endif
		    local2 += 1

		    System.Int32 length2 = tileModelsToDestroy.Length
		endif
        
		ulong local8 = 0
		return local8

		INSN_18354833C:
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Boolean ContainsDetachData(Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> tileModelsToDetach, ProjectM.CastleBuilding.Placement.DetachTileModelData detachData)
		ulong local2 = 0

		System.Int32 length = tileModelsToDetach.Length

		if (length > 0)

		    T item = .Item

		    [instruction error - managed method being called is null]

		    if (item != 0)

		        T item2 = .Item

		        [instruction error - managed method being called is null]

		        if (item2 != 0)
                    goto INSN_183548464
                endif
		    endif
            
		    local2 += 1

		    System.Int32 length2 = tileModelsToDetach.Length
		endif
        
		ulong local13 = 0
		return local13

		INSN_183548464:



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Void AddDestroyDataRecursive(ProjectM.CastleBuilding.Placement.PlacementOperation placementOperation, ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData& jobData, Unity.Collections.NativeList`1<Unity.Entities.Entity> checkedEntities, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> tileModelsToDestroy, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> tileModelsToDetach, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalAttachTileModelData> finalAttachments, Unity.Entities.Entity currentEntity, System.Boolean isFromDismantle, ProjectM.CastleBuilding.Placement.TileModelDestroyReason destroyReason, System.Nullable`1<ProjectM.CastleBuilding.Placement.PlacementEntityId> entityCausedDestruction)
		ulong local10 = 0
		ulong local11 = 0
		ulong local12 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (local10 == 0)

		    System.Boolean boolean = .HasComponent(local10) //(Entity entity)

		    if (boolean != False)

		        System.Boolean boolean2 = Unity.Collections.NativeArrayExtensions.Contains<Unity.Entities.Entity, Unity.Entities.Entity>()

		        if (boolean2 == False)

		            checkedEntities.Add(local10) //(T& value)

		            System.Boolean boolean3 = ProjectM.CastleBuilding.Placement.GetPlacementResult.ContainsDestroyData()

		            if (boolean3 == False)
		                System.Int64 local20 = 1
		                ulong local21 = 0

		                System.Boolean boolean4 = .HasComponent(local10) //(Entity entity)

		                if (boolean4 != False)

		                    Unity.Entities.DynamicBuffer`1<T> item = .Item

		                    System.Int32 length = .Length

		                    if (length > 0)
		                        System.Int32 1 = 1

		                        T item2 = .Item
		                          = .

		                        System.Boolean boolean5 = .TryGetSyncedEntity()

		                        if (boolean5 != False)
		                            ulong local28 = 0
		                            ulong local29 = 0

		                            System.Int32 length2 = jobData.Length

		                            if (length2 > 0)

		                                T item3 = jobData.Item

		                                ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId internalOrExternalEntityId = ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId.FromExternalEntity()

		                                System.Boolean boolean6 = ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId.op_Equality()

		                                if (boolean6 != False)

		                                    T item4 = jobData.Item
		                                      = .

		                                    ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId internalOrExternalEntityId2 = ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId.FromExternalEntity()

		                                    System.Boolean boolean7 = ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId.op_Inequality()
		                                endif
                                        
		                                local29 += 1

		                                System.Int32 length3 = jobData.Length
		                            endif
                                    
		                            ulong local45 = 0

		                            System.Int32 length4 = tileModelsToDestroy.Length

		                            if (length4 <= 0)
                                        goto INSN_183540571
                                    endif
		                            System.Int32 1 = 1

		                            ProjectM.CastleBuilding.Placement.DestroyTileModelData item5 = tileModelsToDestroy.Item
		                              = item5.

		                            [instruction error - managed method being called is null]
		                            local45 += 1

		                            System.Int32 length5 = tileModelsToDestroy.Length

		                            if (1 == 0)
                                        goto INSN_183540571
                                    endif

		                            if (local28 != 0)
                                        goto INSN_183540571
                                    endif
		                        endif
                                
		                        local11 += 1

		                        System.Int32 length6 = .Length
		                    endif
                            
		                    ulong local54 = 0

		                    ProjectM.CastleBuilding.CastleBuildingAttachSettings castleBuildingAttachSettings = ProjectM.CastleBuilding.CastleBuildingAttachSettings.Default()
		                    local11 += 2416
		                    System.Boolean restrictDismantleWhenAttached = castleBuildingAttachSettings.RestrictDismantleWhenAttached

		                    System.Boolean boolean8 = local11.HasComponent(local54) //(Entity entity)

		                    if (boolean8 == False)
                                goto INSN_183540108
                            endif

		                    ProjectM.CastleBuilding.CastleBuildingAttachSettings item6 = local11.Item
		                    System.Boolean restrictDismantleWhenAttached2 = item6.RestrictDismantleWhenAttached

		                    INSN_183540108:

		                    if (local21 == 0)
                                goto INSN_183540125
                            endif

		                    if ( == null)
                                goto INSN_183540125
                            endif

		                    if (constant39 != 2)
                                goto INSN_183540549
                            endif

		                    INSN_183540125:

		                    if (local20 == 0)
                                goto INSN_183540549
                            endif
		                    System.Boolean local62 = constant39 != 6
		                      = restrictDismantleWhenAttached2.

		                    tileModelsToDestroy.Add(local11) //(T& value)

		                    if (local21 == 0)
                                goto INSN_183540337
                            endif

		                    if ( == 0)
                                goto INSN_183540337
                            endif
		                    local11 += 2448

		                    Unity.Entities.DynamicBuffer`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> item7 = tileModelsToDestroy.Item
		                    ulong local64 = 0

		                    System.Int32 length7 = tileModelsToDestroy.Length

		                    if (length7 <= 0)
                                goto INSN_183540337
                            endif

		                    ProjectM.CastleBuilding.Placement.DestroyTileModelData item8 = tileModelsToDestroy.Item

		                    System.Boolean boolean9 = tileModelsToDestroy.TryGetSyncedEntity()

		                    if (boolean9 == False)
                                goto INSN_183540319
                            endif

		                    if (constant39 == 1)
                                goto INSN_183540319
                            endif

		                    System.Int32 length8 = tileModelsToDestroy.get_Length()

		                    tileModelsToDestroy..ctor()
		                    ulong local74 = 0

		                    ProjectM.CastleBuilding.Placement.GetPlacementResult.AddDestroyDataRecursive()

		                    INSN_183540319:
		                    local64 += 1

		                    System.Int32 length9 = tileModelsToDestroy.Length

		                    INSN_183540337:

		                    System.Boolean boolean10 = tileModelsToDestroy.HasComponent()

		                    if (boolean10 == False)
                                goto INSN_183540538
                            endif

		                    Unity.Entities.DynamicBuffer`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> item9 = tileModelsToDestroy.Item
		                    ulong local83 = 0

		                    System.Int32 length10 = tileModelsToDestroy.Length

		                    if (length10 <= 0)
                                goto INSN_183540538
                            endif

		                    T item10 = .Item
		                      = .

		                    System.Boolean boolean11 = .TryGetSyncedEntity()

		                    if (boolean11 == False)
                                goto INSN_18354051E
                            endif
		                    ulong local88 = 0

		                    ProjectM.CastleBuilding.CastleBuildingAttachSettings castleBuildingAttachSettings2 = ProjectM.CastleBuilding.CastleBuildingAttachSettings.Default()

		                    System.Boolean boolean12 = local11.HasComponent(local88) //(Entity entity)

		                    if (boolean12 == False)
                                goto INSN_183540425
                            endif

		                    ProjectM.CastleBuilding.CastleBuildingAttachSettings item11 = local11.Item

		                    INSN_183540425:

		                    if ( == 0)
                                goto INSN_18354051E
                            endif

		                    ProjectM.CastleBuilding.Placement.PlacementEntityId placementEntityId = ProjectM.CastleBuilding.Placement.PlacementEntityId.FromExistingEntity()

		                    ..ctor(local11) //(T value)
		                    ulong local97 = 0

		                    ProjectM.CastleBuilding.Placement.GetPlacementResult.AddDestroyDataRecursive()

		                    INSN_18354051E:
		                    local83 += 1

		                    System.Int32 length11 = .Length

		                    INSN_183540538:

		                    INSN_183540549:
		                endif
                        
		                return

		                INSN_183540571:

		                if (local11 == )
                            goto INSN_183540099
                        endif
		            endif
                    

		            UnityEngine.Debug.LogWarning("AddDestroyDataRecursive received a destroyed entity") //(Object message)
		            return
		        endif
                

		        UnityEngine.Debug.LogError("AddDestroyDataRecursive received Entity.Null") //(Object message)
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Void CheckFloorTerritory(ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation& operation, ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData& jobData, Unity.Collections.NativeKeyValueArrays`2<Unity.Mathematics.int2,ProjectM.PlacementData> mergedPlacementKeyValuePair, Unity.Collections.NativeMultiHashMap`2<Unity.Mathematics.int2,ProjectM.CastleBuilding.Placement.GetPlacementResult/TileModelPlacementData> placementDatasPerWorldTile, System.Nullable`1<ProjectM.Team> userTeam, ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel internalTileModel, System.Int32 internalIndex, Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData>& internalTileModelBlockReasons, Unity.Collections.NativeHashMap`2<System.Int32,Unity.Entities.Entity>& newCastleHeartConnections)
		ulong local9 = 0
		ulong local12 = 0
		System.Int32 80 = 80
		System.Int32 80 = 80
		Unity.Entities.Entity tileModelPrefab = operation.TileModelPrefab

		if (constant37 == 0xFFFFFFFD)
		    Unity.Entities.Entity existingEntity = operation.ExistingEntity
		endif
        

		if ( != local12)
            goto INSN_1835466C4
        endif

		if ( != local12)
            goto INSN_1835466C4
        endif

		System.Boolean boolean = .HasComponent(tileModelPrefab) //(Entity entity)

		if (boolean == False)
            goto INSN_183544FBB
        endif

		T item = .Item
		  = .

		if (constant47 != 3)
            goto INSN_183544F87
        endif

		if (constant45 == 0)
            goto INSN_183544FBB
        endif

		ProjectM.CastleBuilding.Placement.GetPlacementResult.AddBlockReason()

		INSN_183544F87:

		if (constant53 != 1)
            goto INSN_183544FBB
        endif

		ProjectM.CastleBuilding.Placement.GetPlacementResult.AddBlockReason()

		INSN_183544FBB:

		System.Boolean boolean2 = .HasComponent(tileModelPrefab) //(Entity entity)

		if (boolean2 == False)
            goto INSN_183546103
        endif

		System.Boolean boolean3 = .HasComponent(tileModelPrefab) //(Entity entity)
		  = boolean3.
		  = boolean3.

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile()

		[instruction error - managed method being called is null]
		  = jobData.
		  = int2.
		  = jobData.
		  = jobData.
		  = jobData.

		Unity.Collections.NativeList`1<Unity.Entities.Entity> neighbourFloorsAndNearbyCastleFloors = ProjectM.CastleBuilding.Placement.GetPlacementResult.GetNeighbourFloorsAndNearbyCastleFloors()

		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.RoomUtility/NeighbourFloorsResult> nativeList = ProjectM.CastleBuilding.RoomUtility.FilterNeighbourFloors()
		ulong local40 = 0

		[instruction error - managed method being called is null]

		System.Int32 length = local40.Length

		if (length <= 0)
            goto INSN_1835452F8
        endif

		Unity.Entities.Entity item2 = local40.Item

		System.Boolean boolean4 = .HasComponent(item2) //(Entity entity)

		if (boolean4 == False)
            goto INSN_1835452D5
        endif

		T item3 = .Item
		  = .

		System.Boolean boolean5 = .TryGetSyncedEntity()

		if (boolean5 == False)
            goto INSN_1835452D5
        endif
		ulong local48 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (boolean5 != False)
            goto INSN_1835452D5
        endif

		[instruction error - managed method being called is null]

		if (boolean5 != False)
            goto INSN_183545371
        endif
		ulong local51 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (boolean5 == False)
            goto INSN_1835452D1
        endif

		[instruction error - managed method being called is null]

		if (boolean5 != False)
            goto INSN_183545371
        endif

		INSN_1835452D1:

		INSN_1835452D5:
		item2 += 1

		System.Int32 length2 = nativeList.Length

		INSN_1835452F8:
		ulong local56 = 0

		[instruction error - managed method being called is null]

		System.Int32 length3 = .Length

		if (length3 <= 0)
            goto INSN_1835453BD
        endif

		T item4 = .Item

		if ( == 4)
            goto INSN_183545376
        endif
		local12 += 1

		System.Int32 length4 = .Length

		INSN_183545371:

		INSN_183545376:

		T item5 = .Item
		  = .

		.RemoveAtSwapBack(local12) //(Int32 index)

		INSN_1835453BD:

		if (constant102 == 0)
            goto INSN_183545BB1
        endif

		if (constant102 == 3)
            goto INSN_18354599F
        endif

		if (constant102 != 1)
            goto INSN_1835466A4
        endif
		ulong local61 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (constant102 != 0)
            goto INSN_18354587C
        endif

		if (0x1000000 == 0)
            goto INSN_18354543D
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		ProjectM.CastleBuilding.Placement.GetPlacementResult.AddBlockReason()

		INSN_18354543D:
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean boolean6 = .HasComponent()

		if (boolean6 == False)
            goto INSN_1835466A4
        endif

		T item6 = .Item
		  = .
		  = .
		  = .

		Unity.Entities.Entity neighbourFloor = .GetNeighbourFloor(local12) //(CardinalDirection direction)
		ulong local68 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (neighbourFloor == 0)
            goto INSN_1835455B6
        endif
		local12 += 1

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1835466A4
        endif

		T item7 = .Item
		  = .

		[instruction error - managed method being called is null]

		if (item7 == 0)
            goto INSN_183545581
        endif
		local12 += 1

		INSN_183545581:
		local12 += 1

		System.Int32 length6 = .Length

		if (local12 <= 0)
            goto INSN_1835466A4
        endif

		INSN_1835455B6:

		System.Int32 length7 = .Length
		System.Boolean local75 = length7 == 0

		System.Int32 length8 = .Length

		if (length8 != 1)
            goto INSN_183545629
        endif

		T item8 = .Item
		  = .

		[instruction error - managed method being called is null]

		INSN_183545629:

		System.Int32 length9 = .Length

		if (length9 <= 0)
            goto INSN_18354572B
        endif

		T item9 = .Item
		  = .

		[instruction error - managed method being called is null]

		if (item9 != 0)
            goto INSN_183545702
        endif
		ulong local83 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean7 = ProjectM.CastleBuilding.Placement.GetPlacementResult.TryFindCastleHeartForFloor()

		if (boolean7 == False)
            goto INSN_18354586B
        endif

		[instruction error - managed method being called is null]

		if (boolean7 != False)
            goto INSN_18354586B
        endif

		INSN_183545702:
		local12 += 1

		System.Int32 length10 = .Length

		INSN_18354572B:

		Unity.Entities.Entity neighbourFloor2 = .GetNeighbourFloor(local12) //(CardinalDirection direction)
		ulong local89 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (neighbourFloor2 != 0)
            goto INSN_183545810
        endif

		System.Int32 length11 = .Length

		if (length11 <= 0)
            goto INSN_183545810
        endif

		T item10 = .Item
		  = .

		[instruction error - managed method being called is null]

		if (item10 != 0)
            goto INSN_1835457F3
        endif

		System.Boolean boolean8 = ProjectM.CastleBuilding.Placement.GetPlacementResult.TryFindConnectedFloor()

		if (boolean8 == False)
            goto INSN_183545877
        endif

		INSN_1835457F3:
		local12 += 1

		System.Int32 length12 = .Length

		INSN_183545810:
		local12 += 1

		ProjectM.CastleBuilding.Placement.GetPlacementResult.AddBlockReason()

		if (1 != 0)
            goto INSN_1835466A4
        endif

		INSN_18354586B:

		INSN_183545877:
		ulong local97 = 0

		INSN_18354587C:
		ulong local98 = 0

		..ctor(local97) //(T value)
		ulong local99 = 0

		..ctor(1, local12, local99, local98, local98) //(BlockReason blockReason, Nullable`1 dependencyBlockerIndex, Nullable`1 blockReasonEntity, Nullable`1 blockRequirements, Nullable`1 mapZoneId)

		ProjectM.CastleBuilding.Placement.GetPlacementResult.AddBlockReason()

		INSN_18354599F:
		  = local98.
		  = local98.
		  = local98.
		  = local98.

		System.Boolean boolean9 = .HasComponent()

		if (boolean9 == False)
            goto INSN_1835466A4
        endif

		T item11 = .Item
		  = .
		  = .
		  = .

		Unity.Entities.Entity neighbourFloor3 = .GetNeighbourFloor(local12) //(CardinalDirection direction)
		ulong local105 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (neighbourFloor3 != 0)
            goto INSN_183545ACA
        endif
		  = local12.

		System.Boolean boolean10 = ProjectM.CastleBuilding.Placement.GetPlacementResult.TryFindCastleHeartForFloor()

		if (boolean10 == False)
            goto INSN_183545ADC
        endif

		INSN_183545ACA:
		local12 += 1

		INSN_183545ADC:

		System.Boolean boolean11 = neighbourFloor3.HasComponent(neighbourFloor3) //(Entity entity)

		if (boolean11 == False)
            goto INSN_1835466A4
        endif

		T item12 = neighbourFloor3.Item
		  = .
		  = .
		  = .

		Unity.Entities.Entity neighbourFloor4 = neighbourFloor3.GetNeighbourFloor(local12) //(CardinalDirection direction)
		ulong local112 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (neighbourFloor4 == 0)
            goto INSN_183545B99
        endif
		local12 += 1

		INSN_183545B99:

		INSN_183545BB1:

		if (local12 == 0)
            goto INSN_183545BE2
        endif
		System.Int32 local114 = neighbourFloor4.Index

		ProjectM.CastleBuilding.Placement.GetPlacementResult.AddBlockReason()

		INSN_183545BE2:
		ulong local116 = 0

		[instruction error - managed method being called is null]

		System.Int32 length13 = .Length

		if (length13 <= 0)
            goto INSN_183545DFC
        endif

		T item13 = .Item
		System.Int32 0x7D0 = 2000
		  = .

		System.Boolean boolean12 = .HasComponent()

		if (boolean12 == False)
            goto INSN_183545D2C
        endif
		System.Int32 0x1000000 = 2000

		T item14 = .Item
		  = .

		T value = .Value
		System.Int32 0xC68 = 3176
		  = .

		System.Boolean isAllies = .IsAllies()
		System.Int32 0xA88 = 2696

		INSN_183545D2C:
		ulong local124 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean13 = ProjectM.CastleBuilding.Placement.GetPlacementResult.TryFindCastleHeartForFloor()

		if (boolean13 == False)
            goto INSN_183545DD2
        endif
		ulong local126 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (boolean13 == False)
            goto INSN_183545DD2
        endif
		ulong local128 = 0

		System.Globalization.CultureData cultureData = System.Globalization.CultureData.GetCultureData(local128, boolean13) //(Int32 culture, Boolean bUseUserOverride)

		[instruction error - managed method being called is null]

		if (cultureData != 0)
            goto INSN_183545DCE
        endif

		[instruction error - managed method being called is null]

		if (cultureData == 0)
            goto INSN_183545DD2
        endif

		INSN_183545DCE:

		INSN_183545DD2:
		local12 += 1

		System.Int32 length14 = .Length

		INSN_183545DFC:

		.set_Item()

		ProjectM.CastleBuilding.Placement.GetPlacementResult.AddBlockReason()
		ulong local134 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (length14 == 0)
            goto INSN_1835466A4
        endif

		if ( != local12)
            goto INSN_1835466A4
        endif
		ulong local136 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (length14 == 0)
            goto INSN_1835466A4
        endif
		System.Int32 0xAC8 = 2760

		T item15 = local100.Item
		System.Int32 0x540 = 1344
		  = .

		T item16 = local100.Item



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static Unity.Collections.NativeList`1<Unity.Entities.Entity> GetNeighbourFloorsAndNearbyCastleFloors(Unity.Mathematics.int2 tile, System.Int32 distanceInFloors, Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> getTilePosition, Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> getCastleFloor, ProjectM.Tiles.SpatialLookupParams spatialLookupParams, Unity.Collections.Allocator allocator)
		Unity.Entities.EntityComponentStore* local6 = getTilePosition.m_EntityComponentStore
		System.Int64 local8 = 2
		ulong local10 = 0
		//Looks like there should be an integer division here but the divisor couldn't be resolved.
		local11 += local11
		local11 -= local6
		System.UInt64 local13 = (System.UInt64) distanceInFloors / 10
		local11 += local6
		local13 += local13
		local13 -= local6
		local13 += local13
		local13 += local13
		System.UInt64 local15 = local11 + 1
		local15 += 1
		System.UInt64 local16 = local11 + 1
		local11 += local11
		local16 += local16

		[instruction error - managed method being called is null]

		Unity.Collections.NativeList`1<Unity.Entities.Entity> entities = ProjectM.Tiles.TileModelSpatialLookupShared.GetEntities()

		System.Int32 length = local11.Length

		if (length > 0)

		    Unity.Entities.Entity item = local11.Item

		    System.Boolean boolean = getCastleFloor.HasComponent(item) //(Entity entity)

		    if (boolean != False)

		        System.Boolean boolean2 = getCastleFloor.HasComponent(item) //(Entity entity)

		        if (boolean2 != False)

		            ProjectM.CastleBuilding.CastleFloor item2 = getCastleFloor.Item
		            Unity.Entities.EntityComponentStore* local26 = getCastleFloor.m_EntityComponentStore
		            local26 += local26
		            System.UInt64 local28 = (System.UInt64) getCastleFloor / 10
		            getCastleFloor += getCastleFloor
		            local28 += local28
		            local28 += local28

		            [instruction error - managed method being called is null]

		            System.Boolean boolean3 = ProjectM.BoundsMinMax.Intersects()
		            System.Boolean local31 = boolean3 == False

		            if (local31 == False)
                        goto INSN_18354F8A3
                    endif
		        endif
                

		        getCastleFloor.RemoveAtSwapBack(local10) //(Int32 index)

		        INSN_18354F8A3:
		        local10 += 1

		        System.Int32 length2 = getCastleFloor.Length
		    endif
            
		    tile.x = constant13
		    return tile



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Boolean TryFindConnectedFloor(Unity.Entities.Entity floorToSearchFrom, Unity.Entities.Entity floorToFind, Unity.Entities.Entity floorEntityToExclude, Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> getCastleFloor)
		ulong local4 = 0
		System.Int32 2 = 2

		..ctor(2) //(Allocator allocator)

		.Add()
		Unity.Entities.LookupCache m_Cache = getCastleFloor.m_Cache

		System.Boolean boolean = ProjectM.CastleBuilding.Placement.GetPlacementResult.TryFindConnectedFloorNested()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Boolean TryFindConnectedFloorNested(Unity.Entities.Entity floorEntity, Unity.Entities.Entity floorToFind, Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> getCastleFloor, Unity.Collections.NativeList`1<Unity.Entities.Entity> searchedFloors)

		[instruction error - managed method being called is null]

		if ( == 0)

		    System.Boolean boolean = Unity.Collections.NativeArrayExtensions.Contains<Unity.Entities.Entity, Unity.Entities.Entity>()

		    if (boolean == False)

		        searchedFloors.Add()

		        System.Boolean boolean2 = getCastleFloor.HasComponent()

		        if (boolean2 != False)

		            T item = .Item
		            ulong local9 = 0
		              = .
		              = .
		              = .

		            Unity.Entities.Entity neighbourFloor = .GetNeighbourFloor(local9) //(CardinalDirection direction)
		            Unity.Entities.LookupCache m_Cache = getCastleFloor.m_Cache

		            System.Boolean boolean3 = ProjectM.CastleBuilding.Placement.GetPlacementResult.TryFindConnectedFloorNested()

		            if (boolean3 != False)
                        goto INSN_183553512
                    endif
		            local9 += 1
		        endif
                
		    else
		    endif
            
		    return True



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Boolean TryFindCastleHeartForFloor(Unity.Entities.Entity floorEntity, Unity.Entities.Entity floorEntityToExclude, Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> getCastleFloor, Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleHeart> getCastleHeart, Unity.Entities.Entity& castleHeart)
		ulong local5 = 0
		System.Int32 0x1000000 = 2

		..ctor(0x1000000) //(Allocator allocator)
		ulong local6 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (local5 != 0)

		    .Add()
		endif
        
		Unity.Entities.LookupCache m_Cache = getCastleHeart.m_Cache
		Unity.Entities.LookupCache m_Cache2 = getCastleFloor.m_Cache

		System.Boolean boolean = ProjectM.CastleBuilding.Placement.GetPlacementResult.TryFindCastleHeartForFloorNested()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult
	static System.Boolean TryFindCastleHeartForFloorNested(Unity.Entities.Entity floorEntity, Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> getCastleFloor, Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleHeart> getCastleHeart, Unity.Collections.NativeList`1<Unity.Entities.Entity> searchedFloors, Unity.Entities.Entity& castleHeart)

		System.Boolean boolean = Unity.Collections.NativeArrayExtensions.Contains<Unity.Entities.Entity, Unity.Entities.Entity>()

		if (boolean == False)

		    searchedFloors.Add()

		    System.Boolean boolean2 = getCastleFloor.HasComponent()

		    if (boolean2 != False)

		        System.Boolean boolean3 = getCastleHeart.HasComponent()

		        if (boolean3 != False)
                    goto INSN_183553252
                endif

		        ProjectM.CastleBuilding.CastleHeart item = getCastleHeart.Item
		        ulong local11 = 0
		          = item.
		          = item.

		        Unity.Entities.Entity neighbourFloor = getCastleHeart.GetNeighbourFloor(local11) //(CardinalDirection direction)
		        ulong local15 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (neighbourFloor == 0)
		            Unity.Entities.LookupCache m_Cache = getCastleHeart.m_Cache
		            Unity.Entities.LookupCache m_Cache2 = getCastleFloor.m_Cache

		            System.Boolean boolean4 = ProjectM.CastleBuilding.Placement.GetPlacementResult.TryFindCastleHeartForFloorNested()

		            if (boolean4 != False)
                        goto INSN_183553259
                    endif
		        endif
                
		        local11 += 1
		    endif
            
		    ulong local23 = 0
		    return local23

		    INSN_183553252:

		    INSN_183553259:


