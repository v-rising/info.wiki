Type: CreateGameplayEventOnLeaveCliffAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.CreateGameplayEventOnLeaveCliffAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .HasComponent<ProjectM.CreateGameplayEventOnLeaveCliff>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventOnLeaveCliff> dynamicBuffer = .AddBuffer<ProjectM.CreateGameplayEventOnLeaveCliff>()
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventOnLeaveCliff> buffer = .GetBuffer<ProjectM.CreateGameplayEventOnLeaveCliff>()
		endif
        

		ProjectM.GameplayEventId gameplayEventId = .Convert()

		System.Int32 int32 = .Add(gameplayEventId) //(T elem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CreateGameplayEventOnLeaveCliffAuthoring
	System.Void .ctor()

		base..ctor()
		return


