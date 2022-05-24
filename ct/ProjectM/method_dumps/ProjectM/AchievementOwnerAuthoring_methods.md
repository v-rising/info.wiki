Type: AchievementOwnerAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.AchievementOwnerAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent achievementDataPrefab = this.AchievementDataPrefab
		ulong local5 = 0

		System.Int32 guidHash = achievementDataPrefab.GuidHash
		ulong local8 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.AchievementOwner>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AchievementOwnerAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.AchievementOwner>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AchievementOwnerAuthoring
	System.Void .ctor()

		base..ctor()
		return


