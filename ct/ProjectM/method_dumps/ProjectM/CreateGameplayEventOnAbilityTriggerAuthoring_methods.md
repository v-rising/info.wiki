Type: CreateGameplayEventOnAbilityTriggerAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.CreateGameplayEventOnAbilityTriggerAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		ProjectM.GameplayEventId gameplayEventId = .Convert()
		ProjectM.GameplayConditionGroupData_Editor_Parent conditional = this.Conditional

		System.Int32 int32 = conditional.Convert(entity, dstManager) //(Entity entity, EntityManager entityManager)
		ProjectM.WeakAssetReference`1<ProjectM.AbilityComponent>[] abilityPrefabTargets = this.AbilityPrefabTargets
		System.Int32 length = abilityPrefabTargets.Length

		System.Boolean boolean = conditional.HasComponent<ProjectM.CreateGameplayEventsOnAbilityTriggerAbilityPrefabTargets>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventsOnAbilityTriggerAbilityPrefabTargets> dynamicBuffer = conditional.AddBuffer<ProjectM.CreateGameplayEventsOnAbilityTriggerAbilityPrefabTargets>(entity) //(Entity entity)
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventsOnAbilityTriggerAbilityPrefabTargets> buffer = conditional.GetBuffer<ProjectM.CreateGameplayEventsOnAbilityTriggerAbilityPrefabTargets>(entity) //(Entity entity)
		endif
        

		System.Int32 length2 = conditional.Length
		ulong local18 = 0
		ProjectM.WeakAssetReference`1<ProjectM.AbilityComponent>[] abilityPrefabTargets2 = this.AbilityPrefabTargets

		while (local18 < abilityPrefabTargets2.Length)
		    ProjectM.WeakAssetReference`1<ProjectM.AbilityComponent> weakAssetReference = abilityPrefabTargets2[local18]

		    ProjectM.PrefabGUID prefabGUID = weakAssetReference.GetPrefabGUID()
		    System.Int32 local23 = prefabGUID.GuidHash

		    System.Int32 int322 = weakAssetReference.Add()
		    ProjectM.WeakAssetReference`1<ProjectM.AbilityComponent>[] abilityPrefabTargets3 = this.AbilityPrefabTargets
		    local18 += 1
		endwhile
        

		System.Boolean boolean2 = abilityPrefabTargets3.HasComponent<ProjectM.CreateGameplayEventsOnAbilityTrigger>(entity) //(Entity entity)

		if (boolean2 != False)
            goto INSN_18248ABAB
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventsOnAbilityTrigger> dynamicBuffer2 = abilityPrefabTargets3.AddBuffer<ProjectM.CreateGameplayEventsOnAbilityTrigger>(entity) //(Entity entity)

		INSN_18248ABAB:

		Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventsOnAbilityTrigger> buffer2 = abilityPrefabTargets3.GetBuffer<ProjectM.CreateGameplayEventsOnAbilityTrigger>(entity) //(Entity entity)

		System.Int32 int323 = abilityPrefabTargets3.Add(entity) //(T elem)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CreateGameplayEventOnAbilityTriggerAuthoring
	System.Void .ctor()
		this.AbilityTypes = 4294967295

		base..ctor()
		return


