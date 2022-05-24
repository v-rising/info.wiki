Type: <>c__DisplayClass_DoPlacementRequest


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem/ProjectM.CastleBuilding.Placement.<>c__DisplayClass_DoPlacementRequest
	System.Void OriginalLambdaBody()

		ProjectM.CastleBuilding.Placement.PlacementResult result = ProjectM.CastleBuilding.Placement.GetPlacementResult.GetResult()
		System.Boolean has_value = result.UserTeam.has_value
		this.placementResult = constant4
		  = result.
		this.placementResult = has_value
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData> tileModelsToCreate = result.TileModelsToCreate
		this.placementResult = constant4
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData> tileModelsToMove = result.TileModelsToMove
		this.placementResult = tileModelsToCreate
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.BlockedTileModelData> tileModelsToBlock = result.TileModelsToBlock
		this.placementResult = tileModelsToMove
		Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.TileModelBlockReasonData> blockReasonsPerBlockedTileModel = result.BlockReasonsPerBlockedTileModel
		this.placementResult = tileModelsToBlock
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.AttachTileModelData> tileModelsToAttach = result.TileModelsToAttach
		this.placementResult = blockReasonsPerBlockedTileModel
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> tileModelsToDestroy = result.TileModelsToDestroy
		this.placementResult = tileModelsToDestroy
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> tileModelsToDetach = result.TileModelsToDetach
		this.placementResult = tileModelsToAttach
		this.placementResult = tileModelsToDetach
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem/ProjectM.CastleBuilding.Placement.<>c__DisplayClass_DoPlacementRequest
	System.Void ReadFromDisplayClass(ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem/<>c__DisplayClass7_1& displayClass)
		ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation operation = displayClass.operation
		System.Boolean skipNetworkedChildren = displayClass.operation.SkipNetworkedChildren
		System.Int32 version = displayClass.operation.TileModelPrefab.Version
		this.operation = operation
		Unity.Transforms.Rotation newRotation = displayClass.operation.NewRotation
		this. = version
		this. = newRotation
		this. = skipNetworkedChildren
		  = displayClass.
		this.placementResult = constant3
		  = displayClass.
		this.placementResult = version
		  = displayClass.
		this.placementResult = constant3
		  = displayClass.
		this.placementResult = version
		  = displayClass.
		this.placementResult = constant3
		  = displayClass.
		this.placementResult = version
		  = displayClass.
		this.placementResult = constant3
		  = displayClass.
		this.placementResult = constant3
		  = displayClass.
		this.placementResult = version
		this.placementResult = constant3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem/ProjectM.CastleBuilding.Placement.<>c__DisplayClass_DoPlacementRequest
	System.Void WriteToDisplayClass(ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem/<>c__DisplayClass7_1& displayClass)
		  = this.
		  = this.
		displayClass.operation = constant1
		  = this.
		displayClass.operation.TileModelPrefab.Version = 
		displayClass.operation.NewRotation = constant1
		displayClass.operation.SkipNetworkedChildren = 
		displayClass.placementResult = constant1
		displayClass. = 
		displayClass. = constant1
		displayClass. = 
		displayClass. = constant1
		displayClass. = 
		displayClass. = constant1
		displayClass. = constant1
		displayClass. = 
		displayClass. = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem/ProjectM.CastleBuilding.Placement.<>c__DisplayClass_DoPlacementRequest
	System.Void Execute()

		this.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem/ProjectM.CastleBuilding.Placement.<>c__DisplayClass_DoPlacementRequest
	System.Void ScheduleTimeInitialize(ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem componentSystem, ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem/<>c__DisplayClass7_1& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_1& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem/ProjectM.CastleBuilding.Placement.<>c__DisplayClass_DoPlacementRequest
	static System.Void RunWithoutJobSystem(System.Void* jobData)

		ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem/ProjectM.CastleBuilding.Placement.<>c__DisplayClass_DoPlacementRequest/ProjectM.CastleBuilding.Placement.RunWithoutJobSystem_00002751$BurstDirectCall.Invoke(jobData) //(Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem/ProjectM.CastleBuilding.Placement.<>c__DisplayClass_DoPlacementRequest
	static System.Void RunWithoutJobSystem$BurstManaged(System.Void* jobData)

		[instruction error - managed method being called is null]
		return


