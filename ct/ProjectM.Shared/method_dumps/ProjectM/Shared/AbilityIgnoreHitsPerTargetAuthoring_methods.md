Type: AbilityIgnoreHitsPerTargetAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.AbilityIgnoreHitsPerTargetAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponentData<ProjectM.Shared.IgnoreHitsPerTarget>()

		Unity.Entities.DynamicBuffer`1<ProjectM.Shared.IgnoreHitsPerTargetElement> dynamicBuffer = .AddBuffer<ProjectM.Shared.IgnoreHitsPerTargetElement>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.AbilityIgnoreHitsPerTargetAuthoring
	System.Void .ctor()
		this.HitResetTimer = 0.2

		base..ctor()
		return


