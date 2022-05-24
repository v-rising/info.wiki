Type: HideOutsideVisionComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.HideOutsideVisionComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.HideOutsideVision>(entity, local4) //(Entity entity, T componentData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HideOutsideVisionComponent
	ProjectM.ContentTesting.TestGroupFlags ProjectM.ContentTesting.IGameObjectContentTest.get_TestGroups()
		return 2



	Generated Pseudocode:

	Declaring Type: ProjectM.HideOutsideVisionComponent
	System.Void ProjectM.ContentTesting.IGameObjectContentTest.Test(ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject> context, System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> outIssues)

		ProjectM.Hybrid.UseHybridModelComponent component = base.GetComponent<ProjectM.Hybrid.UseHybridModelComponent>()
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(component, local5) //(Object x, Object y)

		if (boolean == False)
		    System.String modelPath = component.ModelPath

		    UnityEngine.GameObject gameObject = UnityEngine.Resources.Load<UnityEngine.GameObject>(modelPath) //(String path)
		    ulong local10 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(gameObject, local10) //(Object x, Object y)

		    if (boolean2 == False)

		        ProjectM.Hybrid.HybridModelRendererComponent component2 = gameObject.GetComponent<ProjectM.Hybrid.HybridModelRendererComponent>()
		        ulong local14 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Equality(component2, local14) //(Object x, Object y)

		        if (boolean3 != False)
		            System.Int32 8 = 8

		            ProjectM.ContentTesting.ContentIssue contentIssue = ProjectM.ContentTesting.ContentIssue.CreateError(8, "Missing HybridModelRendererComponent", gameObject) //(IssueCategory category, String title, Object asset)

		            outIssues.Add(contentIssue) //(T item)
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HideOutsideVisionComponent
	System.Void .ctor()

		base..ctor()
		return


