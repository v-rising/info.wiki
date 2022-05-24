Type: RespawnDelayAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnDelayAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent travelBuff = this.TravelBuff

		System.Int32 guidHash = travelBuff.GuidHash

		System.Boolean boolean = .AddComponentData<ProjectM.RespawnDelay>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnDelayAuthoring
	System.Void .ctor()

		base..ctor()
		return


