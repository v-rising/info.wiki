Type: SpawnPrefabOnGameplayEventAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPrefabOnGameplayEventAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		base.ConvertEventIds()
		ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent> prefabToSpawn = this.PrefabToSpawn

		ProjectM.PrefabGUID prefabGUID = prefabToSpawn.GetPrefabGUID()
		ProjectM.GameplayConditionGroupData_Editor_Parent conditional = this.Conditional

		System.Int32 int32 = conditional.Convert(entity, dstManager) //(Entity entity, EntityManager entityManager)

		System.Boolean boolean = conditional.HasComponent<ProjectM.SpawnPrefabOnGameplayEvent>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.SpawnPrefabOnGameplayEvent> dynamicBuffer = conditional.AddBuffer<ProjectM.SpawnPrefabOnGameplayEvent>(entity) //(Entity entity)
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.SpawnPrefabOnGameplayEvent> buffer = conditional.GetBuffer<ProjectM.SpawnPrefabOnGameplayEvent>(entity) //(Entity entity)
		endif
        

		System.Int32 int322 = conditional.Add(entity) //(T elem)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPrefabOnGameplayEventAuthoring
	ProjectM.ContentTesting.TestGroupFlags ProjectM.ContentTesting.IGameObjectContentTest.get_TestGroups()
		return 4



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPrefabOnGameplayEventAuthoring
	System.Void ProjectM.ContentTesting.IGameObjectContentTest.Test(ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject> context, System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> outIssues)
		ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent> prefabToSpawn = this.PrefabToSpawn

		System.Boolean boolean = prefabToSpawn.TryGetAssetInEditor()

		if (boolean != False)

		    UnityEngine.GameObject gameObject = local4.gameObject

		    ProjectM.BuffComponent component = gameObject.GetComponent<ProjectM.BuffComponent>()
		    ulong local10 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(component, local10) //(Object x, Object y)

		    if (boolean2 != False)
		        System.Int32 17 = 17

		        ProjectM.ContentTesting.ContentIssue contentIssue = ProjectM.ContentTesting.ContentIssue.CreateError(17, "Trying to spawn a Buff with SpawnPrefabOnGameplayEvent! Use ApplyBuffOnGameplayEvent instead!", this) //(IssueCategory category, String title, Object asset)

		        outIssues.Add(contentIssue) //(T item)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPrefabOnGameplayEventAuthoring
	System.Void .ctor()

		base..ctor()
		return


