Type: ServerGameManagerGetPlacementResult


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.ServerGameManagerGetPlacementResult
	static System.Void GetPlacementResultsAsync(ProjectM.Scripting.ServerGameManager& game, Unity.Entities.Entity self, ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation placementOperation, ProjectM.Scripting.ServerScriptMapper/OnPlacementResultDelegate callback)
		Unity.Entities.EntityManager _EntityManager = game._EntityManager

		Unity.Entities.World world = .World

		ProjectM.Scripting.ServerScriptMapper existingSystem = world.GetExistingSystem<ProjectM.Scripting.ServerScriptMapper>()

		System.Int32 placementResultFunctionHash = existingSystem.GetPlacementResultFunctionHash(callback) //(OnPlacementResultDelegate function)
		System.Int32 version = placementOperation.TileModelPrefab.Version
		System.Boolean skipNetworkedChildren = placementOperation.SkipNetworkedChildren
		Unity.Transforms.Rotation newRotation = placementOperation.NewRotation

		Unity.Entities.Entity entity = .CreateEntity()

		System.Boolean boolean = .AddComponentData<ProjectM.CastleBuilding.Placement.PlacementOperationRequest>()
		return
		throw new System.NullReferenceException()


