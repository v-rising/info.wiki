Type: VBloodAbilitiesAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodAbilitiesAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent vBloodAbilityReplaceBuff = this.VBloodAbilityReplaceBuff

		System.Int32 guidHash = vBloodAbilityReplaceBuff.GuidHash

		System.Boolean boolean = .AddComponentData<ProjectM.VBloodAbilityOwnerData>()

		Unity.Entities.DynamicBuffer`1<ProjectM.VBloodAbilityBuffEntry> dynamicBuffer = .AddBuffer<ProjectM.VBloodAbilityBuffEntry>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodAbilitiesAuthoring
	System.Void .ctor()

		base..ctor()
		return


