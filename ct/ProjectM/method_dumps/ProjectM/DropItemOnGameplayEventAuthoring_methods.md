Type: DropItemOnGameplayEventAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemOnGameplayEventAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		base.ConvertEventIds()
		ProjectM.GameplayConditionGroupData_Editor_Parent conditional = this.Conditional

		System.Int32 int32 = conditional.Convert(entity, dstManager) //(Entity entity, EntityManager entityManager)
		ProjectM.PrefabGuidComponent item = this.Item
		ulong local10 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(item, local10) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.PrefabGuidComponent item2 = this.Item

		    System.Int32 guidHash = item2.GuidHash
		else
		    ulong local15 = 0

		    System.Int64 workingSet = System.Environment.WorkingSet
		endif
        

		System.Boolean boolean2 = local15.HasComponent<ProjectM.DropItemOnGameplayEvent>(entity) //(Entity entity)

		if (boolean2 != False)
            goto INSN_182439082
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.DropItemOnGameplayEvent> dynamicBuffer = local15.AddBuffer<ProjectM.DropItemOnGameplayEvent>(entity) //(Entity entity)

		INSN_182439082:

		Unity.Entities.DynamicBuffer`1<ProjectM.DropItemOnGameplayEvent> buffer = local15.GetBuffer<ProjectM.DropItemOnGameplayEvent>(entity) //(Entity entity)

		System.Int32 int322 = local15.Add(entity) //(T elem)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemOnGameplayEventAuthoring
	System.Void .ctor()

		base..ctor()
		return


