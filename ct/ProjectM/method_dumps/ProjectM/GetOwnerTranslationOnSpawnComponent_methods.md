Type: GetOwnerTranslationOnSpawnComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.GetOwnerTranslationOnSpawnComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Single magnitude = .magnitude
		ulong local6 = 0

		if (magnitude > local6)
		    System.Single single = this.SpawnOffset.z

		    [instruction error - managed method being called is null]
		      = single.

		    System.Boolean boolean = .AddComponentData<ProjectM.OffsetTranslationOnSpawn>()
		endif
        
		ProjectM.GetOwnerTranslationOnSpawnComponent/GetTranslationSource translationSource = this.TranslationSource
		System.Boolean snapToGround = this.SnapToGround

		System.Boolean boolean2 = .AddComponentData<ProjectM.GetOwnerTranslationOnSpawn>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GetOwnerTranslationOnSpawnComponent
	System.Void .ctor()

		base..ctor()
		return


