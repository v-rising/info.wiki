Type: TileModelComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponent<ProjectM.Tiles.TileModel>(entity) //(Entity entity)

		if (this.RunCastleCleanupOnDeath != False)

		    System.Boolean boolean2 = .AddComponent<ProjectM.Tiles.RunCastleCleanupOnDeath>(entity) //(Entity entity)
		endif
        

		System.Boolean boolean3 = .AddComponent<ProjectM.TilePosition>(entity) //(Entity entity)

		System.Boolean boolean4 = .AddComponent<ProjectM.TileModelSpatialData>(entity) //(Entity entity)

		System.Boolean boolean5 = .AddComponent<ProjectM.PlacementDestroyData>(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<Unity.Transforms.Translation>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<Unity.Transforms.Rotation>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.Tiles.TileModel>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelComponent
	ProjectM.ContentTesting.TestGroupFlags get_TestGroups()
		return 6



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelComponent
	System.Void Test(ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject> context, System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> outIssues)
		  = context.

		ProjectM.Hybrid.HybridModelTransformComponent componentInChildren = .GetComponentInChildren<ProjectM.Hybrid.HybridModelTransformComponent>(True) //(Boolean includeInactive)
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(componentInChildren, local5) //(Object x, Object y)

		if (boolean != False)
		    ulong local8 = 0
		    System.Int32 1 = 1

		    ProjectM.ContentTesting.ContentIssue contentIssue = ProjectM.ContentTesting.ContentIssue.CreateError(1, "TileModel has one or more hybrid models as children. This is no longer necessary so remove it.", local8) //(IssueCategory category, String title, Object asset)

		    outIssues.Add(contentIssue) //(T item)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelComponent
	System.Boolean TryGetTileSnappingSettings(ProjectM.TilePivotSettings& pivotSettings, ProjectM.TileSnapType& snapType, System.Nullable`1<ProjectM.HeightPlacementConfig>& heightPlacementConfig)

		UnityEngine.GameObject gameObject = base.gameObject

		System.Boolean boolean = ProjectM.Tiles.TileModelComponent.TryGetStandardTileModelSnappingSettings(gameObject, pivotSettings, snapType, heightPlacementConfig) //(GameObject gameObject, TilePivotSettings& pivotSettings, TileSnapType& snapType, Nullable`1& heightPlacementConfig)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelComponent
	static System.Boolean TryGetStandardTileModelSnappingSettings(UnityEngine.GameObject gameObject, ProjectM.TilePivotSettings& pivotSettings, ProjectM.TileSnapType& snapType, System.Nullable`1<ProjectM.HeightPlacementConfig>& heightPlacementConfig)
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(gameObject, local5) //(Object x, Object y)

		if (boolean == False)
		    ulong local7 = 0
		    pivotSettings.PivotType = local7
		    pivotSettings.CustomPivotPoint.y = local7
		    snapType.value__ = local7

		    ProjectM.CastleBuilding.CastleBuildingHeightPickingComponent component = gameObject.GetComponent<ProjectM.CastleBuilding.CastleBuildingHeightPickingComponent>()
		    ulong local10 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(component, local10) //(Object x, Object y)

		    if (boolean2 == False)

		        ProjectM.HeightPlacementConfig config = .GetConfig()
		        System.Boolean has_value = config.OverridePickingPivot.has_value
		        ulong local15 = 0

		        ..ctor()
		        heightPlacementConfig.value = local15
		        heightPlacementConfig. = local15
		    else
		        ulong local17 = 0
		        heightPlacementConfig.value = local17
		        heightPlacementConfig. = local17
		        heightPlacementConfig. = local17
		        heightPlacementConfig. = local17
		    endif
            
		    heightPlacementConfig. = local17

		    ProjectM.Tiles.TileModelComponent component2 = gameObject.GetComponent<ProjectM.Tiles.TileModelComponent>()

		    ProjectM.Tiles.TileDatasComponent component3 = gameObject.GetComponent<ProjectM.Tiles.TileDatasComponent>()
		    ulong local21 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Equality(component2, local21) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_184BC391B
            endif
		    ulong local24 = 0

		    System.Boolean boolean4 = UnityEngine.Object.op_Equality(component3, local24) //(Object x, Object y)

		    if (boolean4 == False)
                goto INSN_184BC391B
            endif
		    ulong local26 = 0
		    return local26

		    INSN_184BC391B:

		    System.Boolean boolean5 = UnityEngine.Object.op_Inequality()

		    if (boolean5 == False)
                goto INSN_184BC395A
            endif
		    snapType.value__ = boolean5

		    INSN_184BC395A:
		    ulong local31 = 0

		    System.Boolean boolean6 = UnityEngine.Object.op_Inequality(component3, local31) //(Object x, Object y)

		    if (boolean6 == False)
                goto INSN_184BC39C2
            endif
		    ProjectM.Tiles.TilePivotType pivotType = component3.PivotType
		    System.Single single = component3.CustomPivotPoint.y
		    pivotSettings.CustomPivotPoint.y = single

		    INSN_184BC39C2:
		endif
        
		ulong local36 = 0
		pivotSettings.PivotType = local36
		pivotSettings.CustomPivotPoint.y = local36
		snapType.value__ = local36
		heightPlacementConfig.value = local36
		heightPlacementConfig. = local36
		heightPlacementConfig. = local36
		heightPlacementConfig. = local36
		heightPlacementConfig. = local36
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelComponent
	System.Void .ctor()
		this.RunCastleCleanupOnDeath = True

		base..ctor()
		return


