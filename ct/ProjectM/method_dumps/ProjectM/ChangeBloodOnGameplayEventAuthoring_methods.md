Type: ChangeBloodOnGameplayEventAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.ChangeBloodOnGameplayEventAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		base.ConvertEventIds()
		ProjectM.GameplayConditionGroupData_Editor_Parent conditional = this.Conditional

		System.Int32 int32 = conditional.Convert(entity, dstManager) //(Entity entity, EntityManager entityManager)
		ProjectM.UI.UnitBloodType bloodType = this.BloodType
		ulong local12 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(bloodType, local12) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.UnitBloodType bloodType2 = this.BloodType

		    System.Int32 guidHash = bloodType2.GuidHash
		else
		    ulong local17 = 0

		    System.Int64 workingSet = System.Environment.WorkingSet
		endif
        

		System.Boolean boolean2 = local17.HasComponent<ProjectM.ChangeBloodOnGameplayEvent>(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_1823E0AB2
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.ChangeBloodOnGameplayEvent> buffer = local17.GetBuffer<ProjectM.ChangeBloodOnGameplayEvent>(entity) //(Entity entity)

		INSN_1823E0AB2:

		Unity.Entities.DynamicBuffer`1<ProjectM.ChangeBloodOnGameplayEvent> dynamicBuffer = local17.AddBuffer<ProjectM.ChangeBloodOnGameplayEvent>(entity) //(Entity entity)

		System.Int32 int322 = local17.Add(entity) //(T elem)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ChangeBloodOnGameplayEventAuthoring
	System.Void Test(ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject> context, System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> outIssues)
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.ChangeBloodOnGameplayEventAuthoring
	ProjectM.ContentTesting.TestGroupFlags get_TestGroups()
		return 4



	Generated Pseudocode:

	Declaring Type: ProjectM.ChangeBloodOnGameplayEventAuthoring
	System.Void ProjectM.ContentTesting.IGameObjectContentTest.Test(ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject> context, System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> outIssues)



	Generated Pseudocode:

	Declaring Type: ProjectM.ChangeBloodOnGameplayEventAuthoring
	System.Void .ctor()

		base..ctor()
		return


