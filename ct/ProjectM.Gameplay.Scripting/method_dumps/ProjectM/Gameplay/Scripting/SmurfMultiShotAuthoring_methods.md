Type: SmurfMultiShotAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.SmurfMultiShotAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent projectileComponent = this.ProjectileComponent

		System.Int32 guidHash = projectileComponent.GuidHash
		ProjectM.PrefabGuidComponent prefabForPlacementRules = this.PrefabForPlacementRules

		System.Int32 guidHash2 = prefabForPlacementRules.GuidHash
		System.Single angle = this.Angle
		System.Single local11 = angle * 0.017453292
		System.Int32 count = this.Count

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.SmurfMultiShot_DataServer>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.SmurfMultiShotAuthoring
	System.Void .ctor()
		this.Count = 3
		this.Angle = 90

		base..ctor()
		return


