Type: CreateGameplayEventOnDeathAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.CreateGameplayEventOnDeathAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .HasComponent<ProjectM.CreateGameplayEventOnDeath>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventOnDeath> dynamicBuffer = .AddBuffer<ProjectM.CreateGameplayEventOnDeath>()
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventOnDeath> buffer = .GetBuffer<ProjectM.CreateGameplayEventOnDeath>()
		endif
        

		ProjectM.GameplayEventId gameplayEventId = .Convert()
		ProjectM.EventOnDeathTarget target = this.Target

		System.Int32 int32 = .Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CreateGameplayEventOnDeathAuthoring
	System.Void .ctor()

		base..ctor()
		return


