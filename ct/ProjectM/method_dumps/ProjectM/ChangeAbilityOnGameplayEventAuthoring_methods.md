Type: ChangeAbilityOnGameplayEventAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.ChangeAbilityOnGameplayEventAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		base.ConvertEventIds()
		ProjectM.GameplayConditionGroupData_Editor_Parent conditional = this.Conditional

		System.Int32 int32 = conditional.Convert(entity, dstManager) //(Entity entity, EntityManager entityManager)
		ProjectM.PrefabGuidComponent abilityGroup = this.AbilityGroup

		System.Int32 guidHash = abilityGroup.GuidHash

		System.Boolean boolean = abilityGroup.HasComponent<ProjectM.ChangeAbilityOnGameplayEvent>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.ChangeAbilityOnGameplayEvent> dynamicBuffer = abilityGroup.AddBuffer<ProjectM.ChangeAbilityOnGameplayEvent>(entity) //(Entity entity)
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.ChangeAbilityOnGameplayEvent> buffer = abilityGroup.GetBuffer<ProjectM.ChangeAbilityOnGameplayEvent>(entity) //(Entity entity)
		endif
        

		System.Int32 int322 = abilityGroup.Add(entity) //(T elem)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ChangeAbilityOnGameplayEventAuthoring
	System.Void .ctor()

		base..ctor()
		return


