Type: <>c__DisplayClass43_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper/<>c__DisplayClass43_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper/<>c__DisplayClass43_0
	System.Void <GetLocalPlayerTeamId>b__0(Unity.Entities.Entity entity, ProjectM.Network.LocalUser& user, ProjectM.Controller& controller)
		ulong local4 = 0

		System.Boolean boolean = controller.TryGetSyncedEntity(local4) //(Entity& entity)

		if (boolean != False)
		    ProjectM.UI.DebugMenuMapper <>4__this = this.<>4__this

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    System.Boolean boolean2 = .Exists(local4) //(Entity entity)

		    if (boolean2 != False)
		        ProjectM.UI.DebugMenuMapper <>4__this2 = this.<>4__this

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        System.Boolean boolean3 = .HasComponent<ProjectM.Team>(local4) //(Entity entity)

		        if (boolean3 != False)
		            ProjectM.UI.DebugMenuMapper <>4__this3 = this.<>4__this

		            Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		            ProjectM.Team componentData = .GetComponentData<ProjectM.Team>()

		            Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()
		            this.teamId = syncedEntityOrNull
		        endif
                
		        return
		        throw new System.NullReferenceException()


