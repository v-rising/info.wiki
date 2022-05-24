Type: CastleBuildingHeightPickingComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingHeightPickingComponent
	ProjectM.HeightPlacementConfig GetConfig()
		ulong local1 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality()

		if (boolean != False)

		    UnityEngine.GameObject gameObject = il2cppMethodInfo.gameObject

		    UnityEngine.Transform transform = gameObject.transform

		    UnityEngine.Vector3 position = gameObject.position

		    UnityEngine.Vector3 position2 = gameObject.position
		    System.Single single = position2.z

		    [instruction error - managed method being called is null]
		      = single.

		    gameObject..ctor(transform) //(T value)
		endif
        
		this. = 
		this.m_CachedPtr = 
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingHeightPickingComponent
	System.Boolean TryGetTileSnappingSettings(ProjectM.TilePivotSettings& pivotSettings, ProjectM.TileSnapType& snapType, System.Nullable`1<ProjectM.HeightPlacementConfig>& heightPlacementConfig)

		UnityEngine.GameObject gameObject = base.gameObject

		System.Boolean boolean = ProjectM.Tiles.TileModelComponent.TryGetStandardTileModelSnappingSettings(gameObject, pivotSettings, snapType, heightPlacementConfig) //(GameObject gameObject, TilePivotSettings& pivotSettings, TileSnapType& snapType, Nullable`1& heightPlacementConfig)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingHeightPickingComponent
	System.Void .ctor()
		this.CollisionFilterFlags = 129

		base..ctor()
		return


