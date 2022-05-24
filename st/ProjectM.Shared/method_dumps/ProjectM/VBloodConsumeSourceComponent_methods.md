Type: VBloodConsumeSourceComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodConsumeSourceComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		ProjectM.PrefabGuidComponent component = base.GetComponent<ProjectM.PrefabGuidComponent>()

		System.Int32 guidHash = component.GuidHash

		System.Boolean boolean = .AddComponentData<ProjectM.VBloodConsumeSource>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodConsumeSourceComponent
	System.Void .ctor()

		base..ctor()
		return


