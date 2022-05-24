Type: DeathPvPTimerComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.DeathPvPTimerComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponentData<ProjectM.DeathPvPTimer>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeathPvPTimerComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.DeathPvPTimer>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DeathPvPTimerComponent
	System.Void .ctor()
		this.ExtraTime_FirstStack = 1
		this.ExtraTime_AdditionalStacks = 1

		base..ctor()
		return


