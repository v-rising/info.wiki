Type: <>c__DisplayClass_DoPlacementRequest


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_DoPlacementRequest
	System.Void OriginalLambdaBody()

		ProjectM.CastleBuilding.Placement.PlacementResult result = ProjectM.CastleBuilding.Placement.GetPlacementResult.GetResult()
		System.Boolean has_value = result.UserTeam.has_value
		this.newPlacementResult = constant4
		  = result.
		this.newPlacementResult = has_value
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData> tileModelsToCreate = result.TileModelsToCreate
		this.newPlacementResult = constant4
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData> tileModelsToMove = result.TileModelsToMove
		this.newPlacementResult = tileModelsToCreate
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.BlockedTileModelData> tileModelsToBlock = result.TileModelsToBlock
		this.newPlacementResult = tileModelsToMove
		Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.TileModelBlockReasonData> blockReasonsPerBlockedTileModel = result.BlockReasonsPerBlockedTileModel
		this.newPlacementResult = tileModelsToBlock
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.AttachTileModelData> tileModelsToAttach = result.TileModelsToAttach
		this.newPlacementResult = blockReasonsPerBlockedTileModel
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> tileModelsToDestroy = result.TileModelsToDestroy
		this.newPlacementResult = tileModelsToDestroy
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> tileModelsToDetach = result.TileModelsToDetach
		this.newPlacementResult = tileModelsToAttach
		this.newPlacementResult = tileModelsToDetach
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_DoPlacementRequest
	System.Void ReadFromDisplayClass(ProjectM.UI.BuildMenuMapper/<>c__DisplayClass68_0& displayClass)
		ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation operation = displayClass.operation
		System.Boolean skipNetworkedChildren = displayClass.operation.SkipNetworkedChildren
		System.Int32 version = displayClass.operation.TileModelPrefab.Version
		this.operation = operation
		Unity.Transforms.Rotation newRotation = displayClass.operation.NewRotation
		this. = version
		this. = newRotation
		this. = skipNetworkedChildren
		  = displayClass.
		this.newPlacementResult = constant3
		  = displayClass.
		this.newPlacementResult = version
		  = displayClass.
		this.newPlacementResult = constant3
		  = displayClass.
		this.newPlacementResult = version
		  = displayClass.
		this.newPlacementResult = constant3
		  = displayClass.
		this.newPlacementResult = version
		  = displayClass.
		this.newPlacementResult = constant3
		  = displayClass.
		this.newPlacementResult = constant3
		  = displayClass.
		this.newPlacementResult = version
		this.newPlacementResult = constant3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_DoPlacementRequest
	System.Void WriteToDisplayClass(ProjectM.UI.BuildMenuMapper/<>c__DisplayClass68_0& displayClass)
		  = this.
		  = this.
		displayClass.operation = constant1
		  = this.
		displayClass.operation.TileModelPrefab.Version = 
		displayClass.operation.NewRotation = constant1
		displayClass.operation.SkipNetworkedChildren = 
		displayClass.newPlacementResult = constant1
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

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_DoPlacementRequest
	System.Void Execute()

		this.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_DoPlacementRequest
	System.Void ScheduleTimeInitialize(ProjectM.UI.BuildMenuMapper componentSystem, ProjectM.UI.BuildMenuMapper/<>c__DisplayClass68_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass68_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_DoPlacementRequest
	static System.Void RunWithoutJobSystem(System.Void* jobData)

		ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_DoPlacementRequest/ProjectM.UI.RunWithoutJobSystem_000005C7$BurstDirectCall.Invoke(jobData) //(Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_DoPlacementRequest
	static System.Void RunWithoutJobSystem$BurstManaged(System.Void* jobData)

		[instruction error - managed method being called is null]
		return


