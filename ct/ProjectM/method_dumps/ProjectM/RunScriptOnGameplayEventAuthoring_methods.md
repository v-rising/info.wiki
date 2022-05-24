Type: RunScriptOnGameplayEventAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.RunScriptOnGameplayEventAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local5 = 0

		base.ConvertEventIds()
		ProjectM.GameplayConditionGroupData_Editor_Parent conditional = this.Conditional

		System.Int32 int32 = conditional.Convert(entity, dstManager) //(Entity entity, EntityManager entityManager)

		ProjectM.ScriptMethodReference scriptMethodReference = conditional.Convert()
		  = scriptMethodReference.
		  = scriptMethodReference.
		  = scriptMethodReference.
		  = scriptMethodReference.

		System.Boolean boolean = conditional.HasComponent<ProjectM.RunScriptOnGameplayEvent>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.RunScriptOnGameplayEvent> dynamicBuffer = conditional.AddBuffer<ProjectM.RunScriptOnGameplayEvent>(entity) //(Entity entity)
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.RunScriptOnGameplayEvent> buffer = conditional.GetBuffer<ProjectM.RunScriptOnGameplayEvent>(entity) //(Entity entity)
		endif
        

		System.Int32 int322 = .Add(entity) //(T elem)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RunScriptOnGameplayEventAuthoring
	ProjectM.ContentTesting.TestGroupFlags get_TestGroups()
		return 4



	Generated Pseudocode:

	Declaring Type: ProjectM.RunScriptOnGameplayEventAuthoring
	System.Void Test(ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject> context, System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> outIssues)
		ProjectM.ScriptReference_Editor scriptReference = this.ScriptReference

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'GameplayEventCallbackDelegate' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RunScriptOnGameplayEventAuthoring
	System.Void .ctor()

		base..ctor()
		return


