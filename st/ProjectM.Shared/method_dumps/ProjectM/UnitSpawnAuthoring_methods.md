Type: UnitSpawnAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.UnitSpawnAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Exception exception = new System.Exception()

		exception..ctor("Conversion is not supported outside of the editor") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitSpawnAuthoring
	System.Void ProjectM.Shared.IChunkSummaryDataSource.FillTree(ProjectM.Shared.ChunkSummaryBuilder summary)



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitSpawnAuthoring
	System.Void .ctor()
		ProjectM.WeakAssetReference`1<ProjectM.UnitCompositionAuthoring> weakAssetReference = new ProjectM.WeakAssetReference`1<ProjectM.UnitCompositionAuthoring>()

		weakAssetReference..ctor()
		this.UnitCompositionPrefab = weakAssetReference
		ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent> weakAssetReference2 = new ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent>()

		weakAssetReference2..ctor()
		this.SingleSpawnPrefab = weakAssetReference2
		this.RespawnTimeModifier = 1
		this.PatrolSpeed = 1
		this.SpawnProbability = 1

		base..ctor()
		return


