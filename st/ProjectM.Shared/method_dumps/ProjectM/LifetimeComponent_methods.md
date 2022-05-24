Type: LifetimeComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.LifetimeComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Single duration = this.Duration

		if (this.UseRandomDuration != False)

		    System.Boolean boolean = .AddComponentData<ProjectM.SpawnRandomLifeTime>()
		    System.Single minDuration = this.MinDuration
		endif
        

		if (this.IncreaseLifetimeByStacks == False)
            goto INSN_180DA7DE3
        endif

		System.Boolean boolean2 = .AddComponentData<ProjectM.StackLifeTimeModifier>()

		INSN_180DA7DE3:

		if (this.UpdateWhenDisabled == False)
            goto INSN_180DA7E11
        endif

		System.Boolean boolean3 = .AddComponent<ProjectM.UpdateAgeWhenDisabled>(entity) //(Entity entity)

		System.Boolean boolean4 = .AddComponent<ProjectM.UpdateLifeTimeWhenDisabled>(entity) //(Entity entity)

		INSN_180DA7E11:
		ProjectM.LifeTimeEndAction endAction = this.EndAction

		System.Boolean boolean5 = .AddComponentData<ProjectM.LifeTime>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.LifetimeComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.LifeTime>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.LifetimeComponent
	System.Void .ctor()
		this.LifeTimeIncreaseModifier = 1
		this.Duration = 1
		this.EndAction = 2

		base..ctor()
		return


