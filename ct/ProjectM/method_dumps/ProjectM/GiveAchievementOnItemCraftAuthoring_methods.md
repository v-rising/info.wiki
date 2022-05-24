Type: GiveAchievementOnItemCraftAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.GiveAchievementOnItemCraftAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.WeakAssetReference`1<ProjectM.AchievementAuthoring> achievement = this.Achievement

		ProjectM.PrefabGUID prefabGUID = achievement.GetPrefabGUID()
		System.Int32 local7 = prefabGUID.GuidHash

		System.Boolean boolean = .AddComponentData<ProjectM.GiveAchievementOnItemCraft>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GiveAchievementOnItemCraftAuthoring
	System.Void .ctor()

		base..ctor()
		return


