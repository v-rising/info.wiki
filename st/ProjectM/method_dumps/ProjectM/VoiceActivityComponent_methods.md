Type: VoiceActivityComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.VoiceActivityComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponent<ProjectM.CharacterVoiceActivity>(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VoiceActivityComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.CharacterVoiceActivity>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VoiceActivityComponent
	System.Void .ctor()

		base..ctor()
		return


