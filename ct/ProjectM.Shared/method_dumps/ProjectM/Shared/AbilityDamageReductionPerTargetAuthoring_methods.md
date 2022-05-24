Type: AbilityDamageReductionPerTargetAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.AbilityDamageReductionPerTargetAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponentData<ProjectM.Shared.DamageReductionPerTarget>()

		Unity.Entities.DynamicBuffer`1<ProjectM.Shared.DamageReductionPerTargetElement> dynamicBuffer = .AddBuffer<ProjectM.Shared.DamageReductionPerTargetElement>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.AbilityDamageReductionPerTargetAuthoring
	System.Void .ctor()
		this.ReductionModifier = 0.5
		this.HitResetTimer = 1

		base..ctor()
		return


