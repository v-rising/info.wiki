Type: CreateGameplayEventOnTimePassedAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.CreateGameplayEventOnTimePassedAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .HasComponent<ProjectM.CreateGameplayEventsOnTimePassed>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventsOnTimePassed> dynamicBuffer = .AddBuffer<ProjectM.CreateGameplayEventsOnTimePassed>()
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventsOnTimePassed> buffer = .GetBuffer<ProjectM.CreateGameplayEventsOnTimePassed>()
		endif
        

		ProjectM.GameplayEventId gameplayEventId = .Convert()
		System.Single duration = this.Duration
		ulong local11 = 0
		ProjectM.GameplayEventTarget target = this.Target

		System.Int32 int32 = .Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CreateGameplayEventOnTimePassedAuthoring
	System.Void .ctor()

		base..ctor()
		return


