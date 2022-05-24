Type: <>c__DisplayClass25_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper/<>c__DisplayClass25_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper/<>c__DisplayClass25_0
	System.Void <AddButtonListener>b__0()
		ProjectM.UI.AchievementEntry element = this.element
		ulong local2 = 0
		ProjectM.PrefabGUID prefabGUID = element.PrefabGUID

		[instruction error - managed method being called is null]
		System.Int32 local5 = prefabGUID.GuidHash

		[instruction error - managed method being called is null]

		if (element != 0)
		    ProjectM.UI.JournalMenuMapper <>4__this = this.<>4__this

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager
		    ProjectM.UI.AchievementEntry element2 = this.element
		    ProjectM.PrefabGUID prefabGUID2 = element2.PrefabGUID

		    ProjectM.EventHelper.TryClaimAchievement(entityManager, prefabGUID2) //(EntityManager entityManager, PrefabGUID achievement)
		    return
		endif
        
		return
		throw new System.NullReferenceException()


