Type: ServantEquipmentComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.ServantEquipmentComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Int32 96 = 96
		ProjectM.UnitLevelDamageSettingsAsset levelDamageSettings = this.LevelDamageSettings

		levelDamageSettings.Convert()

		System.Boolean boolean = .AddComponentData<ProjectM.ServantEquipment>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantEquipmentComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.ServantEquipment>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantEquipmentComponent
	System.Void .ctor()

		base..ctor()
		return


