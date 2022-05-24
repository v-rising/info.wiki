Type: CharacterHUDComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		UnityEngine.Debug.LogError("CharacterHUDComponent conversion not available in editor") //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDComponent
	ProjectM.ContentTesting.TestGroupFlags ProjectM.ContentTesting.IGameObjectContentTest.get_TestGroups()
		return 128



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDComponent
	System.Void ProjectM.ContentTesting.IGameObjectContentTest.Test(ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject> context, System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> outIssues)
		System.String prefabPath = this.PrefabPath

		[instruction error - managed method being called is null]

		if ("WEEOOOWEEOOOO! CharacterHUD not upgraded! Still has PrefabPath or BloodPrefabPath set. Ask Zec to fix this please!" != 0)
		    System.String bloodPrefabPath = this.BloodPrefabPath

		    [instruction error - managed method being called is null]

		    if ("WEEOOOWEEOOOO! CharacterHUD not upgraded! Still has PrefabPath or BloodPrefabPath set. Ask Zec to fix this please!" != 0)
                goto INSN_18270F723
            endif
		endif
        
		ulong local8 = 0
		System.Int32 15 = 15

		ProjectM.ContentTesting.ContentIssue contentIssue = ProjectM.ContentTesting.ContentIssue.CreateError(15, "WEEOOOWEEOOOO! CharacterHUD not upgraded! Still has PrefabPath or BloodPrefabPath set. Ask Zec to fix this please!", local8) //(IssueCategory category, String title, Object asset)

		outIssues.Add(contentIssue) //(T item)

		INSN_18270F723:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDComponent
	System.Void .ctor()
		this.CacheFlag = 1

		base..ctor()
		return


