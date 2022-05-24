Type: DynamicCollisionComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.DynamicCollisionComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.DynamicCollisionSettingsAuthoring againstUnits = this.AgainstUnits

		ProjectM.DynamicCollisionSettings dynamicCollisionSettings = .ToRuntime()
		ProjectM.DynamicCollisionSettingsAuthoring againstPlayers = this.AgainstPlayers
		System.Single radiusVariation = dynamicCollisionSettings.RadiusVariation

		ProjectM.DynamicCollisionSettings dynamicCollisionSettings2 = .ToRuntime()
		System.Single _Value = dynamicCollisionSettings2.PushStrengthMin._Value

		ProjectM.ModifiableBool modifiableBool = ProjectM.ModifiableBool.Create()

		System.Boolean boolean = entity.AddComponentData<ProjectM.DynamicCollision>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DynamicCollisionComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.DynamicCollision>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.LastTranslation>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DynamicCollisionComponent
	System.Void .ctor()

		base..ctor()
		return


