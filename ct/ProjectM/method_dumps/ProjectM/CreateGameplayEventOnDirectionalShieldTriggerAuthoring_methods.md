Type: CreateGameplayEventOnDirectionalShieldTriggerAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.CreateGameplayEventOnDirectionalShieldTriggerAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		System.Boolean boolean = .HasComponent<ProjectM.CreateGameplayEventsOnDirectionalShieldTrigger>(entity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventsOnDirectionalShieldTrigger> buffer = .GetBuffer<ProjectM.CreateGameplayEventsOnDirectionalShieldTrigger>()
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventsOnDirectionalShieldTrigger> dynamicBuffer = .AddBuffer<ProjectM.CreateGameplayEventsOnDirectionalShieldTrigger>()
		endif
        
		ProjectM.DirectionalShieldFilterAsset filterAsset = this.FilterAsset
		ulong local11 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(filterAsset, local11) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_182AD4171
        endif

		ProjectM.GameplayEventId gameplayEventId = .Convert()
		ProjectM.DirectionalShieldFilterAsset filterAsset2 = this.FilterAsset

		ProjectM.DirectionalShieldFilter directionalShieldFilter = filterAsset2.ToFilter()
		System.Boolean destroySpell = this.DestroySpell

		System.Int32 int32 = .Add()

		INSN_182AD4171:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CreateGameplayEventOnDirectionalShieldTriggerAuthoring
	System.Void .ctor()

		base..ctor()
		return


