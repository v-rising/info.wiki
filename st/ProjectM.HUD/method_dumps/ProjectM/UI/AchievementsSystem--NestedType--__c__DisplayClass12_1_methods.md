Type: <>c__DisplayClass12_1


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsSystem/<>c__DisplayClass12_1
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsSystem/<>c__DisplayClass12_1
	System.Void <OnUpdate>b__2()
		ProjectM.UI.AchievementEntry achievementEntry = this.achievementEntry
		ulong local2 = 0
		ProjectM.PrefabGUID prefabGUID = achievementEntry.PrefabGUID

		[instruction error - managed method being called is null]
		System.Int32 local5 = prefabGUID.GuidHash

		[instruction error - managed method being called is null]

		if (achievementEntry != 0)
		    ProjectM.UI.AchievementsSystem/<>c__DisplayClass12_0 cS$<>8__locals1 = this.CS$<>8__locals1
		    ProjectM.UI.AchievementsSystem <>4__this = cS$<>8__locals1.<>4__this

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager
		    ProjectM.UI.AchievementEntry achievementEntry2 = this.achievementEntry
		    ProjectM.PrefabGUID prefabGUID2 = achievementEntry2.PrefabGUID

		    ProjectM.EventHelper.TryClaimAchievement(entityManager, prefabGUID2) //(EntityManager entityManager, PrefabGUID achievement)
		    return
		endif
        
		return
		throw new System.NullReferenceException()


