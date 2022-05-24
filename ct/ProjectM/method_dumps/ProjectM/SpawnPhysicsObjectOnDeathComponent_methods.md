Type: SpawnPhysicsObjectOnDeathComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPhysicsObjectOnDeathComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent physicsObjectPrefab = this.PhysicsObjectPrefab
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(physicsObjectPrefab, local6) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.PrefabGuidComponent physicsObjectPrefab2 = this.PhysicsObjectPrefab

		    System.Int32 guidHash = physicsObjectPrefab2.GuidHash

		    System.Boolean boolean2 = .AddComponentData<ProjectM.SpawnPhysicsObjectOnDeath>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPhysicsObjectOnDeathComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		ProjectM.Tiles.TileModelComponent component = base.GetComponent<ProjectM.Tiles.TileModelComponent>()
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(component, local4) //(Object x, Object y)

		if (boolean != False)

		    syncedCollection.Include<ProjectM.PlacementDestroyData>(this) //(StunlockBehaviour componentSource)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPhysicsObjectOnDeathComponent
	ProjectM.ContentTesting.TestGroupFlags get_TestGroups()
		return 34



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPhysicsObjectOnDeathComponent
	System.Void Test(ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject> context, System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> outIssues)
		ProjectM.PrefabGuidComponent physicsObjectPrefab = this.PhysicsObjectPrefab
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(physicsObjectPrefab, local5) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.PrefabGuidComponent physicsObjectPrefab2 = this.PhysicsObjectPrefab

		    ProjectM.Physics.PhysicsRubbleAuthoring component = physicsObjectPrefab2.GetComponent<ProjectM.Physics.PhysicsRubbleAuthoring>()
		    ulong local10 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(component, local10) //(Object x, Object y)

		    if (boolean2 != False)

		        UnityEngine.GameObject gameObject = base.gameObject
		        System.Int32 3 = 3

		        ProjectM.ContentTesting.ContentIssue contentIssue = ProjectM.ContentTesting.ContentIssue.CreateError(3, "Missing PhysicsRubbleAuthoring", gameObject) //(IssueCategory category, String title, Object asset)

		        outIssues.Add(contentIssue) //(T item)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPhysicsObjectOnDeathComponent
	System.Void .ctor()

		base..ctor()
		return


