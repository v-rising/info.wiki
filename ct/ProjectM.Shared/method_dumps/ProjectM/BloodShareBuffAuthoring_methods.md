Type: BloodShareBuffAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.BloodShareBuffAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.BloodShareBuff>(entity, local4) //(Entity entity, T componentData)

		if (this.ResetVBlood != False)
		    ulong local6 = 0

		    System.Boolean boolean2 = .AddComponentData<ProjectM.BloodShareBuff_ResetVBlood>(entity, local6) //(Entity entity, T componentData)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodShareBuffAuthoring
	System.Void .ctor()

		base..ctor()
		return


