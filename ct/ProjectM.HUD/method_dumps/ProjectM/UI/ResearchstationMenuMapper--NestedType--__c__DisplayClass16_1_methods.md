Type: <>c__DisplayClass16_1


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationMenuMapper/<>c__DisplayClass16_1
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationMenuMapper/<>c__DisplayClass16_1
	System.Void <OnStartRunning>b__5(System.Int32 itemIndex)
		ResearchGroupEntry cateogory = this.cateogory
		ProjectM.UI.GridSelectionGroup`2<ResearchEntry,ResearchEntry/Data> researchGridSelectionGroup = cateogory.ResearchGridSelectionGroup

		System.Boolean boolean = researchGridSelectionGroup.TryGetEntry()

		if (boolean != False)
		    ProjectM.UI.ResearchstationMenuMapper/<>c__DisplayClass16_0 cS$<>8__locals1 = this.CS$<>8__locals1
		    ProjectM.UI.ResearchstationMenuMapper <>4__this = cS$<>8__locals1.<>4__this
		    ProjectM.UI.ResearchstationSubMenu _ResearchstationSubMenu = <>4__this._ResearchstationSubMenu
		    _ResearchstationSubMenu._SelectedReserach = local3
		    ProjectM.UI.ResearchstationMenuMapper/<>c__DisplayClass16_0 cS$<>8__locals12 = this.CS$<>8__locals1
		    ProjectM.UI.ResearchstationMenuMapper <>4__this2 = cS$<>8__locals12.<>4__this
		    ProjectM.UI.ResearchstationSubMenu _ResearchstationSubMenu2 = <>4__this2._ResearchstationSubMenu

		    Unity.Entities.Entity localUser = <>4__this2.GetLocalUser()
		    ProjectM.UI.ResearchstationMenuMapper/<>c__DisplayClass16_0 cS$<>8__locals13 = this.CS$<>8__locals1
		    ProjectM.UI.ResearchstationMenuMapper <>4__this3 = cS$<>8__locals13.<>4__this
		    ProjectM.PrefabCollectionSystem prefabCollectionSystem = cS$<>8__locals13.prefabCollectionSystem

		    Unity.Entities.EntityManager entityManager = <>4__this3.EntityManager

		    _ResearchstationSubMenu2.SetSelectedResearch()
		endif
        
		return
		throw new System.NullReferenceException()


