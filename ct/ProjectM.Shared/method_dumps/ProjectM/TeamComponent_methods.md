Type: TeamComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.TeamComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		[instruction error - managed method being called is null]

		ProjectM.ModifiableNetworkedEntity modifiableNetworkedEntity = ProjectM.ModifiableNetworkedEntity.Create()
		System.UInt16 _Identifier = modifiableNetworkedEntity._Identifier

		System.Boolean boolean = .AddComponentData<ProjectM.Team>()
		ProjectM.DefaultTeam defaultTeam = this.DefaultTeam

		if (defaultTeam != 0)

		    System.Boolean boolean2 = .AddComponentData<ProjectM.JoinDefaultTeamOnSpawn>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Team>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamComponent
	System.Void .ctor()
		this.DefaultTeam = 1

		base..ctor()
		return


