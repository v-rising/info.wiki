Type: RandomizedSpawnChainAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstEntityManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ProjectM.RandomizedSpawnChainSettingsAuthoring defaultConfiguration = this.DefaultConfiguration
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(defaultConfiguration, local7) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.RandomizedSpawnChainSettingsAuthoring defaultConfiguration2 = this.DefaultConfiguration
		    System.String _Guid = defaultConfiguration2._Guid

		    ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString(_Guid) //(String assetGuid)
		    ulong local13 = 0
		    ulong local14 = 0

		    [instruction error - managed method being called is null]

		    System.Boolean boolean2 = .AddComponentData<ProjectM.RandomizedSpawnChain>()

		    System.Boolean boolean3 = .AddComponent<ProjectM.StaticTransformIndex>(entity) //(Entity entity)

		    System.Boolean boolean4 = .AddComponent<ProjectM.DisableWhenNoPlayersInRange>(entity) //(Entity entity)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainAuthoring
	System.Boolean TryGetTileSnappingSettings(ProjectM.TilePivotSettings& pivotSettings, ProjectM.TileSnapType& snapType, System.Nullable`1<ProjectM.HeightPlacementConfig>& heightPlacementConfig)
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor("TryGetTileSnappingSettings for RandomizedSpawnChainAuthoring currently not available in builds.") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainAuthoring
	System.Void ProjectM.Shared.IChunkSummaryDataSource.FillTree(ProjectM.Shared.ChunkSummaryBuilder summary)



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainAuthoring
	System.Void .ctor()

		base..ctor()
		return


