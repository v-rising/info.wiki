Type: CreateGameplayEventOnDestroyAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.CreateGameplayEventOnDestroyAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		System.Boolean boolean = .HasComponent<ProjectM.CreateGameplayEventsOnDestroy>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventsOnDestroy> dynamicBuffer = .AddBuffer<ProjectM.CreateGameplayEventsOnDestroy>()
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventsOnDestroy> buffer = .GetBuffer<ProjectM.CreateGameplayEventsOnDestroy>()
		endif
        

		ProjectM.GameplayEventId gameplayEventId = .Convert()
		ProjectM.GameplayEventTarget target = this.Target
		System.Boolean specificDestroyReason = this.SpecificDestroyReason
		ProjectM.DestroyReason destroyReason = this.DestroyReason

		System.Int32 int32 = .Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CreateGameplayEventOnDestroyAuthoring
	System.Void .ctor()

		base..ctor()
		return


