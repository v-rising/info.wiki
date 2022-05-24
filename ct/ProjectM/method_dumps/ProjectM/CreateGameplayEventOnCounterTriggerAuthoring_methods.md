Type: CreateGameplayEventOnCounterTriggerAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.CreateGameplayEventOnCounterTriggerAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		ProjectM.GameplayEventId gameplayEventId = .Convert()
		ProjectM.GameplayConditionGroupData_Editor_Parent conditional = this.Conditional

		System.Int32 int32 = conditional.Convert()

		System.Boolean boolean = .HasComponent<ProjectM.CreateGameplayEventsOnCounterTrigger>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventsOnCounterTrigger> dynamicBuffer = .AddBuffer<ProjectM.CreateGameplayEventsOnCounterTrigger>()
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventsOnCounterTrigger> buffer = .GetBuffer<ProjectM.CreateGameplayEventsOnCounterTrigger>()
		endif
        

		System.Int32 int322 = .Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CreateGameplayEventOnCounterTriggerAuthoring
	System.Void .ctor()

		base..ctor()
		return


