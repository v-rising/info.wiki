Type: DestroyWhenNoCharacterNearbyAfterDurationComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyWhenNoCharacterNearbyAfterDurationComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Single removeAfterDuration = this.RemoveAfterDuration
		removeAfterDuration = local5
		removeAfterDuration = local6

		System.Boolean boolean = .AddComponentData<ProjectM.DestroyWhenNoCharacterNearbyAfterDuration>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyWhenNoCharacterNearbyAfterDurationComponent
	System.Void .ctor()
		this.RemoveAfterDuration = 1200
		this.MinimumRemoveDurationIfNearby = 300

		base..ctor()
		return


