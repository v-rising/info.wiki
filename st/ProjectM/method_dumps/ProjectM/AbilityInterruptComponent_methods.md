Type: AbilityInterruptComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityInterruptComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Single cooldownOnInterrupt = this.CooldownOnInterrupt
		ProjectM.InterruptTypes interruptTypes = this.InterruptTypes

		System.Boolean boolean = .AddComponentData<ProjectM.AbilityInterruptData>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityInterruptComponent
	System.Void .ctor()
		this.CooldownOnInterrupt = 0.5
		this.InterruptTypes = 1

		base..ctor()
		return


