Type: HealOnGameplayEventAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.HealOnGameplayEventAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		base.ConvertEventIds()
		ProjectM.GameplayConditionGroupData_Editor_Parent conditional = this.Conditional

		System.Int32 int32 = conditional.Convert(entity, dstManager) //(Entity entity, EntityManager entityManager)

		System.Boolean boolean = conditional.HasComponent<ProjectM.HealOnGameplayEvent>(entity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.HealOnGameplayEvent> buffer = conditional.GetBuffer<ProjectM.HealOnGameplayEvent>(entity) //(Entity entity)
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.HealOnGameplayEvent> dynamicBuffer = conditional.AddBuffer<ProjectM.HealOnGameplayEvent>(entity) //(Entity entity)
		endif
        

		System.Int32 int322 = conditional.Add(entity) //(T elem)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HealOnGameplayEventAuthoring
	System.Void .ctor()
		this.showSCT = True

		base..ctor()
		return


