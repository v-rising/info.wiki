Type: CreateGameplayEventOnTickAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.CreateGameplayEventOnTickAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .HasComponent<ProjectM.CreateGameplayEventsOnTick>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventsOnTick> dynamicBuffer = .AddBuffer<ProjectM.CreateGameplayEventsOnTick>(entity) //(Entity entity)
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventsOnTick> buffer = .GetBuffer<ProjectM.CreateGameplayEventsOnTick>(entity) //(Entity entity)
		endif
        
		ulong local7 = 0

		ProjectM.GameplayEventId gameplayEventId = .Convert()
		System.Single tickInterval = this.TickInterval
		ulong local10 = 0
		this.TickInterval = 0.01
		System.Single randomTickInterval = this.RandomTickInterval
		ulong local14 = 0

		Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()
		System.Single local16 = randomTickInterval * this.RandomTickOffset

		if (this.TickOnSpawn == False)
            goto INSN_182AD48F9
        endif

		INSN_182AD48F9:
		System.Int32 maxTicks = this.MaxTicks

		System.Int32 int32 = maxTicks.Add(local7) //(T elem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CreateGameplayEventOnTickAuthoring
	System.Void .ctor()

		base..ctor()
		return


