Type: CreateGameplayEventOnMinionDeathAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.CreateGameplayEventOnMinionDeathAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .HasComponent<ProjectM.CreateGameplayEventOnMinionDeath>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventOnMinionDeath> dynamicBuffer = .AddBuffer<ProjectM.CreateGameplayEventOnMinionDeath>()
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventOnMinionDeath> buffer = .GetBuffer<ProjectM.CreateGameplayEventOnMinionDeath>()
		endif
        

		ProjectM.GameplayEventId gameplayEventId = .Convert()

		System.Int32 int32 = .Add(gameplayEventId) //(T elem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CreateGameplayEventOnMinionDeathAuthoring
	System.Void .ctor()

		base..ctor()
		return


