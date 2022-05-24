Type: CreateGameplayEventOnInventoryChangeAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.CreateGameplayEventOnInventoryChangeAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .HasComponent<ProjectM.CreateGameplayEventOnInventoryChange>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventOnInventoryChange> dynamicBuffer = .AddBuffer<ProjectM.CreateGameplayEventOnInventoryChange>(entity) //(Entity entity)
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventOnInventoryChange> buffer = .GetBuffer<ProjectM.CreateGameplayEventOnInventoryChange>(entity) //(Entity entity)
		endif
        
		ulong local8 = 0

		ProjectM.GameplayEventId gameplayEventId = .Convert()

		System.Int32 int32 = .Add(local8) //(T elem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CreateGameplayEventOnInventoryChangeAuthoring
	System.Void .ctor()

		base..ctor()
		return


