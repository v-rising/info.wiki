Type: RestrictPlacementAreaAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.RestrictPlacementAreaAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Tiles.PlacementTypeDataAsLongs restrictSpecificTypes = this.RestrictSpecificTypes
		ulong local5 = 0
		System.Int64 floorFlags = this.RestrictSpecificTypes.FloorFlags
		System.Single radius = this.Radius
		System.Boolean restrictAllTypes = this.RestrictAllTypes

		ProjectM.Tiles.PlacementTypeData placementTypeData = ProjectM.Tiles.PlacementTypeDataAsLongs.op_Implicit()
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags2 = placementTypeData.FloorFlags
		System.Boolean restrictOnlyPlayerBuilding = this.RestrictOnlyPlayerBuilding
		System.Boolean restrictOnlyAgainstEnemies = this.RestrictOnlyAgainstEnemies

		System.Boolean boolean = .AddComponentData<ProjectM.Tiles.RestrictPlacementArea>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.RestrictPlacementAreaAuthoring
	System.Void OnDrawGizmos()



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.RestrictPlacementAreaAuthoring
	ProjectM.ContentTesting.TestGroupFlags get_TestGroups()
		return 4



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.RestrictPlacementAreaAuthoring
	System.Void Test(ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject> context, System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> outIssues)
		System.Single radius = this.Radius

		if (radius > 64)

		    System.String string = System.String.Format("RestrictionArea has a radius of {0} which is larger than the maximum allowed radius {1}. Due to radius restrictions in networking and other performance optimizations, we can't support too large areas.", "RestrictionArea has a radius of {0} which is larger than the maximum allowed radius {1}. Due to radius restrictions in networking and other performance optimizations, we can't support too large areas.", "RestrictionArea has a radius of {0} which is larger than the maximum allowed radius {1}. Due to radius restrictions in networking and other performance optimizations, we can't support too large areas.") //(String format, Object arg0, Object arg1)
		      = context.
		    System.Int32 1 = 1

		    ProjectM.ContentTesting.ContentIssue contentIssue = ProjectM.ContentTesting.ContentIssue.CreateError()

		    outIssues.Add(contentIssue) //(T item)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.RestrictPlacementAreaAuthoring
	System.Void .ctor()
		this.Radius = 30
		this.RestrictAllTypes = True
		this.RestrictOnlyPlayerBuilding = True

		base..ctor()
		return


