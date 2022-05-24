Type: SpawnChainTransitionId


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionId
	ProjectM.ContentTesting.TestGroupFlags ProjectM.ContentTesting.IScriptableObjectContentTest.get_TestGroups()
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionId
	System.Void ProjectM.ContentTesting.IScriptableObjectContentTest.Test(ProjectM.ContentTesting.TestContext`1<UnityEngine.ScriptableObject> context, System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> outIssues)
		System.String string = this.Id

		[instruction error - managed method being called is null]

		if ("Transition Id can not be null or empty." != 0)
		    System.Int32 10 = 10

		    ProjectM.ContentTesting.ContentIssue contentIssue = ProjectM.ContentTesting.ContentIssue.CreateError(10, "Transition Id can not be null or empty.", this) //(IssueCategory category, String title, Object asset)

		    outIssues.Add(contentIssue) //(T item)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionId
	System.Void .ctor()

		base..ctor()
		return


