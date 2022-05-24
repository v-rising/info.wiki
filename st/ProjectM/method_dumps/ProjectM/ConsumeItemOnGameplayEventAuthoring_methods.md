Type: ConsumeItemOnGameplayEventAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.ConsumeItemOnGameplayEventAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		base.ConvertEventIds()
		ProjectM.GameplayConditionGroupData_Editor_Parent conditional = this.Conditional

		System.Int32 int32 = conditional.Convert(entity, dstManager) //(Entity entity, EntityManager entityManager)
		ProjectM.PrefabGuidComponent item = this.Item

		System.Int32 guidHash = item.GuidHash

		System.Boolean boolean = item.HasComponent<ProjectM.ConsumeItemOnGameplayEvent>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.ConsumeItemOnGameplayEvent> dynamicBuffer = item.AddBuffer<ProjectM.ConsumeItemOnGameplayEvent>(entity) //(Entity entity)
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.ConsumeItemOnGameplayEvent> buffer = item.GetBuffer<ProjectM.ConsumeItemOnGameplayEvent>(entity) //(Entity entity)
		endif
        

		System.Int32 int322 = item.Add(entity) //(T elem)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsumeItemOnGameplayEventAuthoring
	System.Void .ctor()

		base..ctor()
		return


