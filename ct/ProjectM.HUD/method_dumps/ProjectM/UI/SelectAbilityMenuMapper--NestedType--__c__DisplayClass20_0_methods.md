Type: <>c__DisplayClass20_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper/<>c__DisplayClass20_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper/<>c__DisplayClass20_0
	System.Void <InitializeMenu>b__1()

		System.Boolean boolean = ProjectM.UI.StunDragData.TryGetData<ProjectM.UI.AbilityDragData>()

		if (boolean != False)
		    ProjectM.UI.VBloodAbilityEntry entry = this.entry

		    if (entry.AbilityType == local2)
		        ProjectM.UI.SelectAbilityMenuMapper <>4__this = this.<>4__this
		        System.Int32 index = this.index

		        Unity.Entities.EntityManager entityManager = <>4__this.EntityManager
		        System.Boolean local9 = index != 1

		        ProjectM.EventHelper.TryActivateVBloodAbility()
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()


