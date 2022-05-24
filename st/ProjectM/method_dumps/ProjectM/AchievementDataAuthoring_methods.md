Type: AchievementDataAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.AchievementDataAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		Unity.Entities.DynamicBuffer`1<ProjectM.AchievementInProgressElement> dynamicBuffer = .AddBuffer<ProjectM.AchievementInProgressElement>()

		Unity.Entities.DynamicBuffer`1<ProjectM.AchievementClaimedElement> dynamicBuffer2 = .AddBuffer<ProjectM.AchievementClaimedElement>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AchievementDataAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.AchievementInProgressElement>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AchievementDataAuthoring
	System.Void .ctor()

		base..ctor()
		return


