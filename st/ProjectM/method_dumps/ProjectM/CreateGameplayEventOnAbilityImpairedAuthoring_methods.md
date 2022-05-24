Type: CreateGameplayEventOnAbilityImpairedAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.CreateGameplayEventOnAbilityImpairedAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		System.Boolean boolean = .HasComponent<ProjectM.CreateGameplayEventsOnAbilityImpaired>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventsOnAbilityImpaired> dynamicBuffer = .AddBuffer<ProjectM.CreateGameplayEventsOnAbilityImpaired>()
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventsOnAbilityImpaired> buffer = .GetBuffer<ProjectM.CreateGameplayEventsOnAbilityImpaired>()
		endif
        

		ProjectM.GameplayEventId gameplayEventId = .Convert()
		ProjectM.GameplayEventTarget source = this.Source
		ProjectM.GameplayEventTarget target = this.Target

		System.Int32 int32 = .Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CreateGameplayEventOnAbilityImpairedAuthoring
	System.Void .ctor()

		base..ctor()
		return


