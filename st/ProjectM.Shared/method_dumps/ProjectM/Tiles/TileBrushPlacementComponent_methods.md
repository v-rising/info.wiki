Type: TileBrushPlacementComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileBrushPlacementComponent
	ProjectM.Tiles.TileBrushType get_BrushType()
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileBrushPlacementComponent
	ProjectM.Tiles.ITileData GetData()
		ProjectM.Tiles.PlacementTypeDataAsLongs types = this.Types
		System.Int64 floorFlags = this.Types.FloorFlags

		ProjectM.Tiles.PlacementTypeData placementTypeData = ProjectM.Tiles.PlacementTypeDataAsLongs.op_Implicit()
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags2 = placementTypeData.FloorFlags
		ProjectM.Tiles.PlacementTypeDataAsLongs requirements = this.Requirements
		System.Int64 floorFlags3 = this.Requirements.FloorFlags

		ProjectM.Tiles.PlacementTypeData placementTypeData2 = ProjectM.Tiles.PlacementTypeDataAsLongs.op_Implicit()
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags4 = placementTypeData2.FloorFlags
		ProjectM.Tiles.PlacementTypeDataAsLongs restrictions = this.Restrictions
		System.Int64 floorFlags5 = this.Restrictions.FloorFlags

		ProjectM.Tiles.PlacementTypeData placementTypeData3 = ProjectM.Tiles.PlacementTypeDataAsLongs.op_Implicit()
		ProjectM.Tiles.PlacementTypeDataAsLongs replaces = this.Replaces
		System.Int64 floorFlags6 = this.Replaces.FloorFlags

		ProjectM.Tiles.PlacementTypeData placementTypeData4 = ProjectM.Tiles.PlacementTypeDataAsLongs.op_Implicit()
		ProjectM.Tiles.PlacementTypeDataAsLongs attachesTo = this.AttachesTo
		System.Int64 floorFlags7 = this.AttachesTo.FloorFlags

		ProjectM.Tiles.PlacementTypeData placementTypeData5 = ProjectM.Tiles.PlacementTypeDataAsLongs.op_Implicit()
		return constant15



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileBrushPlacementComponent
	ProjectM.PlacementData GetPlacementData()

		ProjectM.Tiles.PlacementTypeData placementTypeData = ProjectM.Tiles.PlacementTypeDataAsLongs.op_Implicit()

		ProjectM.Tiles.PlacementTypeData placementTypeData2 = ProjectM.Tiles.PlacementTypeDataAsLongs.op_Implicit()

		ProjectM.Tiles.PlacementTypeData placementTypeData3 = ProjectM.Tiles.PlacementTypeDataAsLongs.op_Implicit()

		ProjectM.Tiles.PlacementTypeData placementTypeData4 = ProjectM.Tiles.PlacementTypeDataAsLongs.op_Implicit()

		ProjectM.Tiles.PlacementTypeData placementTypeData5 = ProjectM.Tiles.PlacementTypeDataAsLongs.op_Implicit()
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags = placementTypeData5.FloorFlags
		this. = constant13
		  = placementTypeData5.
		this.m_CachedPtr = floorFlags
		  = placementTypeData5.
		this.Types.ObjectFlags = constant13
		  = placementTypeData5.
		this.Types.UnitFlags = floorFlags
		  = placementTypeData5.
		this.Requirements.ObjectFlags = constant13
		  = placementTypeData5.
		this.Requirements.UnitFlags = floorFlags
		  = placementTypeData5.
		this.Restrictions.ObjectFlags = constant13
		  = placementTypeData5.
		this.Restrictions.UnitFlags = constant13
		this.Replaces.ObjectFlags = floorFlags
		  = placementTypeData5.
		this.Replaces.UnitFlags = constant13
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileBrushPlacementComponent
	ProjectM.ContentTesting.TestGroupFlags get_TestGroups()
		return 4



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileBrushPlacementComponent
	System.Void Test(ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject> context, System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> outIssues)
		  = context.
		ulong local3 = 0

		ProjectM.Tiles.TileBrushPlacementComponent component = .GetComponent<ProjectM.Tiles.TileBrushPlacementComponent>()
		ProjectM.Tiles.PlacementTypeDataAsLongs attachesTo = component.AttachesTo
		System.Int64 floorFlags = component.AttachesTo.FloorFlags

		ProjectM.Tiles.PlacementTypeData placementTypeData = ProjectM.Tiles.PlacementTypeDataAsLongs.op_Implicit()
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags2 = placementTypeData.FloorFlags
		  = context.

		.ContentTestAttachmentFlagTags()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileBrushPlacementComponent
	System.Void .ctor()

		base..ctor()
		return


