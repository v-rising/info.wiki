Type: GameplayConditionGroupData_Editor_Parent


	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayConditionGroupData_Editor_Parent
	System.Int32 Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager entityManager)

		System.Boolean boolean = .HasComponent<ProjectM.GameplayConditionGroup>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.GameplayConditionGroup> dynamicBuffer = .AddBuffer<ProjectM.GameplayConditionGroup>(entity) //(Entity entity)
		endif
        

		System.Boolean boolean2 = .HasComponent<ProjectM.GameplayCondition>(entity) //(Entity entity)

		if (boolean2 != False)
            goto INSN_1833C2E06
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.GameplayCondition> dynamicBuffer2 = .AddBuffer<ProjectM.GameplayCondition>(entity) //(Entity entity)

		INSN_1833C2E06:

		System.Boolean boolean3 = .HasComponent<ProjectM.SharedGameplayConditionReference>(entity) //(Entity entity)

		if (boolean3 != False)
            goto INSN_1833C2E34
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.SharedGameplayConditionReference> dynamicBuffer3 = .AddBuffer<ProjectM.SharedGameplayConditionReference>(entity) //(Entity entity)

		INSN_1833C2E34:

		Unity.Entities.DynamicBuffer`1<ProjectM.GameplayConditionGroup> buffer = .GetBuffer<ProjectM.GameplayConditionGroup>(entity) //(Entity entity)

		Unity.Entities.DynamicBuffer`1<ProjectM.GameplayCondition> buffer2 = .GetBuffer<ProjectM.GameplayCondition>(entity) //(Entity entity)

		Unity.Entities.DynamicBuffer`1<ProjectM.SharedGameplayConditionReference> buffer3 = .GetBuffer<ProjectM.SharedGameplayConditionReference>(entity) //(Entity entity)
		ProjectM.GameplayConditionGroupData_Editor rootGroup = this.RootGroup

		if (rootGroup == 0)
            goto INSN_1833C2F49
        endif

		System.Int32 length = .Length

		System.Int32 int32 = .Add()

		rootGroup.ConvertContent()
		int32 = length

		INSN_1833C2F49:
		return -1



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayConditionGroupData_Editor_Parent
	System.Int32 Convert(Unity.Entities.DynamicBuffer`1<ProjectM.GameplayConditionGroup> conditionGroupBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.GameplayCondition> conditionBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.SharedGameplayConditionReference> sharedConditionsReference)
		ProjectM.GameplayConditionGroupData_Editor rootGroup = this.RootGroup

		if (rootGroup != 0)

		    System.Int32 length = .Length
		    ulong local6 = 0

		    System.Int32 int32 = .Add(local6) //(T elem)

		    rootGroup.ConvertContent()
		else
		endif
        
		return -1



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayConditionGroupData_Editor_Parent
	System.Void Convert(Unity.Entities.DynamicBuffer`1<ProjectM.GameplayConditionGroup> conditionGroupBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.GameplayCondition> conditionBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.SharedGameplayConditionReference> sharedConditionsReference, System.Int32 index)
		ProjectM.GameplayConditionGroupData_Editor rootGroup = this.RootGroup

		if (rootGroup != 0)

		    rootGroup.ConvertContent()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayConditionGroupData_Editor_Parent
	System.Void .ctor()
		ulong local1 = 0
		ProjectM.GameplayConditionGroupData_Editor[] local2 = new ProjectM.GameplayConditionGroupData_Editor[local1]
		this.SubConditionGroups = local2

		base..ctor()
		return


