Type: SpawnPrefabOnDestroyComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPrefabOnDestroyComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent spawnPrefab = this.SpawnPrefab
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(spawnPrefab, local6) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.PrefabGuidComponent spawnPrefab2 = this.SpawnPrefab

		    System.Int32 guidHash = spawnPrefab2.GuidHash

		    System.Boolean boolean2 = .AddComponentData<ProjectM.SpawnPrefabOnDestroy>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPrefabOnDestroyComponent
	System.Void .ctor()

		base..ctor()
		return


