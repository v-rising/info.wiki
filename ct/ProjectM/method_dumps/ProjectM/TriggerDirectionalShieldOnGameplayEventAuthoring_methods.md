Type: TriggerDirectionalShieldOnGameplayEventAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.TriggerDirectionalShieldOnGameplayEventAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		base.ConvertEventIds()
		ProjectM.SpellFilterEnum spellCategory = this.SpellCategory

		System.Boolean boolean = .HasComponent<ProjectM.TriggerDirectionalShieldOnGameplayEvent>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.TriggerDirectionalShieldOnGameplayEvent> dynamicBuffer = .AddBuffer<ProjectM.TriggerDirectionalShieldOnGameplayEvent>()
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.TriggerDirectionalShieldOnGameplayEvent> buffer = .GetBuffer<ProjectM.TriggerDirectionalShieldOnGameplayEvent>()
		endif
        

		System.Int32 int32 = .Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TriggerDirectionalShieldOnGameplayEventAuthoring
	System.Void .ctor()

		base..ctor()
		return


