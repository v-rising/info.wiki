Type: CreateGameplayEventOnSpawnAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.CreateGameplayEventOnSpawnAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .HasComponent<ProjectM.CreateGameplayEventsOnSpawn>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventsOnSpawn> dynamicBuffer = .AddBuffer<ProjectM.CreateGameplayEventsOnSpawn>()
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventsOnSpawn> buffer = .GetBuffer<ProjectM.CreateGameplayEventsOnSpawn>()
		endif
        

		ProjectM.GameplayEventId gameplayEventId = .Convert()
		ProjectM.GameplayEventTarget target = this.Target

		System.Int32 int32 = .Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CreateGameplayEventOnSpawnAuthoring
	System.Void .ctor()

		base..ctor()
		return


