Type: RespawnCharacterComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnCharacterComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Single minTimeToRespawn = this.MinTimeToRespawn
		ulong local5 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.RespawnCharacter>(entity, local5) //(Entity entity, T componentData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnCharacterComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.RespawnCharacter>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnCharacterComponent
	System.Void .ctor()
		this.MinTimeToRespawn = 5

		base..ctor()
		return


