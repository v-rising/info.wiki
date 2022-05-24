Type: HealingBuffComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.HealingBuffComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Single healingPerSecond = this.HealingPerSecond
		System.Boolean affectRecovery = this.AffectRecovery

		System.Boolean boolean = .AddComponentData<ProjectM.HealingBuff>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HealingBuffComponent
	System.Void .ctor()
		this.HealingPerSecond = 10

		base..ctor()
		return


