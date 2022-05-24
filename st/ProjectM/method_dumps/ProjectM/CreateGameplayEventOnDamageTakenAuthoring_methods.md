Type: CreateGameplayEventOnDamageTakenAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.CreateGameplayEventOnDamageTakenAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		ProjectM.GameplayEventId gameplayEventId = .Convert()
		ProjectM.GameplayConditionGroupData_Editor_Parent conditional = this.Conditional
		ProjectM.DamageTakenTarget source = this.Source
		System.Boolean includeDoTs = this.IncludeDoTs

		System.Int32 int32 = conditional.Convert()

		System.Boolean boolean = .HasComponent<ProjectM.CreateGameplayEventOnDamageTaken>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventOnDamageTaken> dynamicBuffer = .AddBuffer<ProjectM.CreateGameplayEventOnDamageTaken>()
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventOnDamageTaken> buffer = .GetBuffer<ProjectM.CreateGameplayEventOnDamageTaken>()
		endif
        

		System.Int32 int322 = .Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CreateGameplayEventOnDamageTakenAuthoring
	System.Void .ctor()

		base..ctor()
		return


