Type: <>c__DisplayClass24_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper/<>c__DisplayClass24_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper/<>c__DisplayClass24_0
	System.Void <HandleActionBoxButtonClicked>b__0()
		ProjectM.UI.ServantCoffinstationSubMenuMapper <>4__this = this.<>4__this

		Unity.Entities.EntityManager entityManager = <>4__this.EntityManager
		Unity.Entities.Entity targetWorkstationEntity = this.targetWorkstationEntity

		ProjectM.EventHelper.TrySendTerminateEvent(entityManager, targetWorkstationEntity) //(EntityManager entityManager, Entity target)
		return
		throw new System.NullReferenceException()


