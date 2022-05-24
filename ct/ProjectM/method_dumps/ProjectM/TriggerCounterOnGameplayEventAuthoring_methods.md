Type: TriggerCounterOnGameplayEventAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.TriggerCounterOnGameplayEventAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		base.ConvertEventIds()

		System.Boolean boolean = .HasComponent<ProjectM.TriggerCounterOnGameplayEvent>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.TriggerCounterOnGameplayEvent> dynamicBuffer = .AddBuffer<ProjectM.TriggerCounterOnGameplayEvent>()
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.TriggerCounterOnGameplayEvent> buffer = .GetBuffer<ProjectM.TriggerCounterOnGameplayEvent>()
		endif
        

		System.Int32 int32 = .Add(local4) //(T elem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TriggerCounterOnGameplayEventAuthoring
	System.Void .ctor()

		base..ctor()
		return


