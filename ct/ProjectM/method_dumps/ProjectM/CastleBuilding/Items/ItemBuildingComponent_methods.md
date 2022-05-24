Type: ItemBuildingComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Items.ItemBuildingComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager entityManager)
		ProjectM.WeakAssetReference`1<ProjectM.BlueprintDataComponent> buildingPrefab = this.BuildingPrefab

		ProjectM.PrefabGUID prefabGUID = buildingPrefab.GetPrefabGUID()
		System.Int32 local6 = prefabGUID.GuidHash

		System.Boolean boolean = .AddComponentData<ProjectM.CastleBuilding.Items.ItemBuilding>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Items.ItemBuildingComponent
	ProjectM.ContentTesting.TestGroupFlags ProjectM.ContentTesting.IGameObjectContentTest.get_TestGroups()
		return 4



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Items.ItemBuildingComponent
	System.Void ProjectM.ContentTesting.IGameObjectContentTest.Test(ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject> context, System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> outIssues)



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Items.ItemBuildingComponent
	System.Void .ctor()

		base..ctor()
		return


