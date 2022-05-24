Type: CreateGameplayEventOnItemEquippedAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.CreateGameplayEventOnItemEquippedAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		ProjectM.GameplayEventId gameplayEventId = .Convert()
		ProjectM.GameplayConditionGroupData_Editor_Parent conditional = this.Conditional

		System.Int32 int32 = conditional.Convert(entity, dstManager) //(Entity entity, EntityManager entityManager)

		System.Boolean boolean = conditional.HasComponent<ProjectM.CreateGameplayEventOnItemEquipped>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventOnItemEquipped> dynamicBuffer = conditional.AddBuffer<ProjectM.CreateGameplayEventOnItemEquipped>(entity) //(Entity entity)
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventOnItemEquipped> buffer = conditional.GetBuffer<ProjectM.CreateGameplayEventOnItemEquipped>(entity) //(Entity entity)
		endif
        

		System.Int32 int322 = conditional.Add(entity) //(T elem)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CreateGameplayEventOnItemEquippedAuthoring
	System.Void .ctor()
		this.EquipmentType = 10

		base..ctor()
		return


