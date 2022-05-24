Type: GenerateAggroOnGameplayEventAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.GenerateAggroOnGameplayEventAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local6 = 0
		ProjectM.GenerateAggroOnGameplayEventWho towards = this.Towards

		base.ConvertEventIds()
		ProjectM.GameplayConditionGroupData_Editor_Parent conditional = this.Conditional

		System.Int32 int32 = conditional.Convert(entity, dstManager) //(Entity entity, EntityManager entityManager)

		System.Boolean boolean = conditional.HasComponent<ProjectM.GenerateAggroOnGameplayEvent>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.GenerateAggroOnGameplayEvent> dynamicBuffer = conditional.AddBuffer<ProjectM.GenerateAggroOnGameplayEvent>(entity) //(Entity entity)
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.GenerateAggroOnGameplayEvent> buffer = conditional.GetBuffer<ProjectM.GenerateAggroOnGameplayEvent>(entity) //(Entity entity)
		endif
        

		System.Int32 int322 = conditional.Add(entity) //(T elem)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GenerateAggroOnGameplayEventAuthoring
	System.Void .ctor()

		base..ctor()
		return


