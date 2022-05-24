Type: PrefabContentTestAttribute


	Generated Pseudocode:

	Declaring Type: ProjectM.ContentTesting.PrefabContentTestAttribute
	System.Void .ctor(System.String testName, ProjectM.ContentTesting.TestGroupFlags testGroupFlags, System.Boolean runForAbstractPrefabs)
		System.Int32 local5 = testGroupFlags.value__

		base..ctor()
		this.TestName = testName
		this.TestGroupFlags = local5
		this.RunForAbstractPrefabs = runForAbstractPrefabs
		return


