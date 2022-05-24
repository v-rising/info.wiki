Type: AdditionalInteractBuffComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.AdditionalInteractBuffComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent buffPrefab = this.BuffPrefab

		System.Int32 guidHash = buffPrefab.GuidHash

		System.Boolean boolean = .AddComponentData<ProjectM.AdditionalInteractBuff>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AdditionalInteractBuffComponent
	System.Void .ctor()

		base..ctor()
		return


