Type: <>c__DisplayClass20_1


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper/<>c__DisplayClass20_1
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper/<>c__DisplayClass20_1
	System.Void <InitializeMenu>b__2()

		System.Boolean boolean = ProjectM.UI.StunDragData.TryGetData<ProjectM.UI.VampirePowerDragData>()

		if (boolean != False)
		    ProjectM.UI.SelectAbilityMenuMapper <>4__this = this.<>4__this

		    Unity.Entities.World world = <>4__this.World

		    ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()
		    ProjectM.UI.SelectAbilityMenuMapper <>4__this2 = this.<>4__this
		    System.Int32 index = this.index

		    Unity.Entities.EntityManager entityManager = <>4__this2.EntityManager
		    ProjectM.UI.SelectAbilityMenuMapper <>4__this3 = this.<>4__this
		    ProjectM.UI.UIDataSystem _UIDataSystem = <>4__this3._UIDataSystem

		    ProjectM.ProgressionUtility.SetMappedShapeshiftAbility()
		endif
        
		return
		throw new System.NullReferenceException()


