Type: CombatMusicListenerAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.CombatMusicListenerAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		Unity.Entities.DynamicBuffer`1<ProjectM.CombatMusicListener_SourceElement> dynamicBuffer = .AddBuffer<ProjectM.CombatMusicListener_SourceElement>()

		System.Boolean boolean = .AddComponent<ProjectM.CombatMusicListener_Shared>(entity) //(Entity entity)

		System.Boolean boolean2 = .AddComponent<ProjectM.CombatMusicListener_Client>(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CombatMusicListenerAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.CombatMusicListener_Shared>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CombatMusicListenerAuthoring
	System.Void .ctor()

		base..ctor()
		return


