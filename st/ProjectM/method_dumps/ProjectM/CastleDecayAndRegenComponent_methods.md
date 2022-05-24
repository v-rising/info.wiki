Type: CastleDecayAndRegenComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleDecayAndRegenComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local5 = 0
		System.Boolean canDieFromDecay = this.CanDieFromDecay

		System.Boolean boolean = .AddComponentData<ProjectM.CastleDecayAndRegen>(entity, local5) //(Entity entity, T componentData)

		if (this.ChangeModelWhenDecaying != local5)

		    System.Boolean boolean2 = .AddComponentData<ProjectM.ChangeModelWhenDecaying>(entity, local5) //(Entity entity, T componentData)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleDecayAndRegenComponent
	System.Void .ctor()
		this.HealthThreshold = 0.75

		base..ctor()
		return


