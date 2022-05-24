Type: BuildMenuPlacementOperation


	Generated Pseudocode:

	Declaring Type: ProjectM.BuildMenuPlacementOperation
	System.Void Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BuildMenuPlacementOperation
	System.Void SetNewPlacementResult(ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation operation, ProjectM.CastleBuilding.Placement.PlacementResult result, System.Boolean dismantleBlocked, System.Boolean keepResultAtEndOfFrame, System.Boolean keepOldResult)

		if ( == 0)

		    .Dispose()
		endif
        
		System.Boolean skipNetworkedChildren = operation.SkipNetworkedChildren
		System.Int32 version = operation.TileModelPrefab.Version
		this.DismantleTargetBlocked = dismantleBlocked
		this.LastPlacementOperation = constant3
		Unity.Transforms.Rotation newRotation = operation.NewRotation
		this.LastPlacementOperation.TileModelPrefab.Version = version
		this.LastPlacementOperation.NewRotation = newRotation
		System.Boolean has_value = result.UserTeam.has_value
		this.LastPlacementOperation.SkipNetworkedChildren = skipNetworkedChildren
		this.CurrentPlacementResult = constant6
		this.KeepPlacementResultForNextFrame = 0
		  = result.
		this.CurrentPlacementResult.UserTeam.has_value = has_value
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData> tileModelsToCreate = result.TileModelsToCreate
		this. = constant6
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData> tileModelsToMove = result.TileModelsToMove
		this.CurrentPlacementResult.TileModelsToCreate = tileModelsToCreate
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.BlockedTileModelData> tileModelsToBlock = result.TileModelsToBlock
		this.CurrentPlacementResult.TileModelsToMove = tileModelsToMove
		Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.TileModelBlockReasonData> blockReasonsPerBlockedTileModel = result.BlockReasonsPerBlockedTileModel
		this.CurrentPlacementResult.TileModelsToBlock = tileModelsToBlock
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.AttachTileModelData> tileModelsToAttach = result.TileModelsToAttach
		this.CurrentPlacementResult.BlockReasonsPerBlockedTileModel = blockReasonsPerBlockedTileModel
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> tileModelsToDestroy = result.TileModelsToDestroy
		this.CurrentPlacementResult.TileModelsToDestroy = tileModelsToDestroy
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> tileModelsToDetach = result.TileModelsToDetach
		this.CurrentPlacementResult.TileModelsToAttach = tileModelsToAttach
		this.CurrentPlacementResult.TileModelsToDetach = tileModelsToDetach
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BuildMenuPlacementOperation
	System.Void UpdateAtFrameStart()

		if (this.KeepPlacementResultForNextFrame == False)

		    .Dispose()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BuildMenuPlacementOperation
	System.Void .ctor()

		base..ctor()
		return


