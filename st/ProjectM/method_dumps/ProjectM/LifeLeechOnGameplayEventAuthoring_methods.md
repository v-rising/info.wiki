Type: LifeLeechOnGameplayEventAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.LifeLeechOnGameplayEventAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		base.ConvertEventIds()
		ProjectM.GameplayConditionGroupData_Editor_Parent conditional = this.Conditional

		System.Int32 int32 = conditional.Convert(entity, dstManager) //(Entity entity, EntityManager entityManager)
		ProjectM.LifeLeechSettings settings = this.Settings
		ulong local11 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(settings, local11) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.LifeLeechSettings settings2 = this.Settings
		    System.String _Guid = settings2._Guid

		    ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString(_Guid) //(String assetGuid)
		else
		    ulong local17 = 0

		    System.Int64 workingSet = System.Environment.WorkingSet
		endif
        

		System.Boolean boolean2 = local17.HasComponent<ProjectM.LifeLeechOnGameplayEvent>(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_1849E3BF2
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.LifeLeechOnGameplayEvent> buffer = local17.GetBuffer<ProjectM.LifeLeechOnGameplayEvent>(entity) //(Entity entity)

		INSN_1849E3BF2:

		Unity.Entities.DynamicBuffer`1<ProjectM.LifeLeechOnGameplayEvent> dynamicBuffer = local17.AddBuffer<ProjectM.LifeLeechOnGameplayEvent>(entity) //(Entity entity)

		System.Int32 int322 = local17.Add(entity) //(T elem)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.LifeLeechOnGameplayEventAuthoring
	System.Void .ctor()

		base..ctor()
		return


