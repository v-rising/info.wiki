Type: GiveAchievementOnItemGainAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.GiveAchievementOnItemGainAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		if (constant1 == 0)
		endif
        
		ProjectM.WeakAssetReference`1<ProjectM.AchievementAuthoring> achievement = this.Achievement

		ProjectM.PrefabGUID prefabGUID = achievement.GetPrefabGUID()
		System.Int32 local7 = prefabGUID.GuidHash

		System.Boolean boolean = .AddComponentData<ProjectM.ProgressAchievementOnItemGain>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GiveAchievementOnItemGainAuthoring
	System.Void .ctor()

		base..ctor()
		return


