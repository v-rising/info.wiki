Type: Sync_Health


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Sync_Health
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		System.Boolean boolean = base.TryGetComponent<ProjectM.HealthComponent>()

		if (boolean != False)

		    syncedCollection.Include<ProjectM.Health>(this) //(StunlockBehaviour componentSource)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Sync_Health
	System.Void .ctor()

		base..ctor()
		return


