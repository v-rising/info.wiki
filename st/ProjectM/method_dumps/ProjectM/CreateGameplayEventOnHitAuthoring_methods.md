Type: CreateGameplayEventOnHitAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.CreateGameplayEventOnHitAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ProjectM.HitGroup hitGroup = this.HitGroup

		ProjectM.GameplayEventId gameplayEventId = .Convert()
		ProjectM.GameplayConditionGroupData_Editor_Parent conditional = this.Conditional

		System.Int32 int32 = conditional.Convert()

		System.Boolean boolean = .HasComponent<ProjectM.CreateGameplayEventsOnHit>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventsOnHit> dynamicBuffer = .AddBuffer<ProjectM.CreateGameplayEventsOnHit>()
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventsOnHit> buffer = .GetBuffer<ProjectM.CreateGameplayEventsOnHit>()
		endif
        

		System.Int32 int322 = .Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CreateGameplayEventOnHitAuthoring
	System.Void .ctor()

		base..ctor()
		return


