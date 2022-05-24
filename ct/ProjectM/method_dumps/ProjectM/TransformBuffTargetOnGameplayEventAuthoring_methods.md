Type: TransformBuffTargetOnGameplayEventAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.TransformBuffTargetOnGameplayEventAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		base.ConvertEventIds()
		ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent> targetPrefab = this.TargetPrefab

		ProjectM.PrefabGUID prefabGUID = targetPrefab.GetPrefabGUID()
		ProjectM.GameplayConditionGroupData_Editor_Parent conditional = this.Conditional

		System.Int32 int32 = conditional.Convert(entity, dstManager) //(Entity entity, EntityManager entityManager)

		System.Boolean boolean = conditional.HasComponent<ProjectM.TransformBuffTargetOnGameplayEvent>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.TransformBuffTargetOnGameplayEvent> dynamicBuffer = conditional.AddBuffer<ProjectM.TransformBuffTargetOnGameplayEvent>(entity) //(Entity entity)
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.TransformBuffTargetOnGameplayEvent> buffer = conditional.GetBuffer<ProjectM.TransformBuffTargetOnGameplayEvent>(entity) //(Entity entity)
		endif
        

		System.Int32 int322 = conditional.Add(entity) //(T elem)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TransformBuffTargetOnGameplayEventAuthoring
	System.Void .ctor()
		this.IgnoreDefaultSpawnBuff = True

		base..ctor()
		return


