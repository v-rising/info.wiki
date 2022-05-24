Type: GameplayConditionGroupData_Editor


	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayConditionGroupData_Editor
	System.Int32 Convert(ProjectM.GameplayConditionGroupData_Editor_Parent parent, Unity.Entities.DynamicBuffer`1<ProjectM.GameplayConditionGroup> conditionGroupBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.GameplayCondition> conditionBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.SharedGameplayConditionReference> sharedConditionsReference)

		System.Int32 length = conditionGroupBuffer.Length
		ulong local6 = 0

		System.Int32 int32 = conditionGroupBuffer.Add(local6) //(T elem)

		this.ConvertContent()
		return length



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayConditionGroupData_Editor
	System.Void ConvertContent(ProjectM.GameplayConditionGroupData_Editor_Parent parent, Unity.Entities.DynamicBuffer`1<ProjectM.GameplayConditionGroup> conditionGroupBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.GameplayCondition> conditionBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.SharedGameplayConditionReference> sharedConditionsReference, System.Int32 index)
		System.Int32[] subGroupsIndexes = this.SubGroupsIndexes
		ulong local7 = 0

		if (subGroupsIndexes != 0)
		    System.Int32 length = subGroupsIndexes.Length
		else
		endif
        
		ProjectM.ConditionalSharedAsset[] sharedConditionals = this.SharedConditionals

		if (sharedConditionals == 0)
            goto INSN_18189B67C
        endif
		System.Int32 length2 = sharedConditionals.Length

		INSN_18189B67C:
		ProjectM.GameplayConditionComponentData_Editor[] conditions = this.Conditions

		if (conditions == 0)
            goto INSN_18189B68F
        endif
		System.Int32 length3 = conditions.Length

		INSN_18189B68F:

		if (local7 != 0)
            goto INSN_18189B6A3
        endif

		if (local7 != 0)
            goto INSN_18189B6A3
        endif

		INSN_18189B6A3:

		System.Int32 length4 = conditionGroupBuffer.Length

		if (local7 == 0)
            goto INSN_18189B6CD
        endif

		System.Int32 length5 = conditionBuffer.Length

		INSN_18189B6CD:
		System.Int32 0 = 0

		conditionGroupBuffer.set_Item()
		ulong local17 = 0

		if (local7 <= 0)
            goto INSN_18189B839
        endif
		ProjectM.GameplayConditionComponentData_Editor[] conditions2 = this.Conditions
		ProjectM.GameplayConditionComponentData_Editor gameplayConditionComponentData_Editor = conditions2[local17]
		ProjectM.ConditionSource conditionSource = gameplayConditionComponentData_Editor.ConditionSource

		if (conditionSource != 59)
            goto INSN_18189B7A2
        endif

		INSN_18189B7A2:
		ProjectM.WeakAssetReference`1<ProjectM.DayTimeSpanSettings> dayTimeSpan = gameplayConditionComponentData_Editor.DayTimeSpan

		System.Boolean isReferenceSet = dayTimeSpan.IsReferenceSet

		if (isReferenceSet != False)
            goto INSN_18189B7DE
        endif
		ProjectM.WeakAssetReference`1<UnityEngine.Object> techReferenceValue = gameplayConditionComponentData_Editor.TechReferenceValue

		System.Boolean isReferenceSet2 = techReferenceValue.IsReferenceSet

		if (isReferenceSet2 != False)
            goto INSN_18189B7D8
        endif

		INSN_18189B7D8:

		INSN_18189B7DE:
		ProjectM.WeakAssetReference`1<ProjectM.DayTimeSpanSettings> dayTimeSpan2 = gameplayConditionComponentData_Editor.DayTimeSpan
		ulong local37 = 0

		ProjectM.PrefabGUID prefabGUID = dayTimeSpan2.GetPrefabGUID()

		System.Int32 int32 = dayTimeSpan2.Add(local37) //(T elem)
		local17 += 1

		INSN_18189B839:

		if (local7 <= 0)
            goto INSN_18189B875
        endif
		ulong local42 = 0

		System.Int32 int322 = conditionGroupBuffer.Add(local42) //(T elem)

		if (local7 != 0)
            goto INSN_18189B841
        endif

		INSN_18189B875:

		if (local7 <= 0)
            goto INSN_18189B8B4
        endif
		ulong local44 = 0

		System.Int32 int323 = conditionGroupBuffer.Add(local44) //(T elem)

		if (local7 != 0)
            goto INSN_18189B880
        endif

		INSN_18189B8B4:
		ulong local46 = 0

		if (local7 <= 0)
            goto INSN_18189B9B1
        endif
		System.Int32[] subGroupsIndexes2 = this.SubGroupsIndexes
		System.Int32 length6 = subGroupsIndexes2.Length
		ProjectM.GameplayConditionGroupData_Editor[] subConditionGroups = parent.SubConditionGroups
		System.Int32 int324 = subGroupsIndexes2[local46]
		System.Int32 length7 = subConditionGroups.Length

		if (int324 >= length7)
            goto INSN_18189B9A6
        endif

		if (int324 <= 0)
            goto INSN_18189B9A6
        endif
		ProjectM.GameplayConditionGroupData_Editor gameplayConditionGroupData_Editor = subConditionGroups[int324]
		length7 += local46

		gameplayConditionGroupData_Editor.ConvertContent()
		ulong local55 = 0

		INSN_18189B9A6:
		local46 += 1

		INSN_18189B9B1:

		if (local7 <= 0)
            goto INSN_18189BB04
        endif
		ProjectM.ConditionalSharedAsset[] sharedConditionals2 = this.SharedConditionals
		ProjectM.ConditionalSharedAsset conditionalSharedAsset = sharedConditionals2[local55]
		ulong local59 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(conditionalSharedAsset, local59) //(Object x, Object y)

		if (boolean == False)
            goto INSN_18189BAF9
        endif
		ProjectM.ConditionalSharedAsset[] sharedConditionals3 = this.SharedConditionals
		ProjectM.ConditionalSharedAsset conditionalSharedAsset2 = sharedConditionals3[local55]

		if (conditionalSharedAsset2.Condition == 0)
            goto INSN_18189BAF9
        endif

		if (local7 <= 0)
            goto INSN_18189BA55
        endif
		conditionalSharedAsset += local55

		INSN_18189BA55:

		System.Int32 guidHash = conditionalSharedAsset2.GuidHash

		System.Int32 int325 = conditionGroupBuffer.Add()
		ProjectM.ConditionalSharedAsset[] sharedConditionals4 = this.SharedConditionals
		ProjectM.ConditionalSharedAsset conditionalSharedAsset3 = sharedConditionals4[local55]
		ProjectM.GameplayConditionGroupData_Editor_Parent condition = conditionalSharedAsset3.Condition
		ProjectM.GameplayConditionGroupData_Editor rootGroup = condition.RootGroup

		if (rootGroup == 0)
            goto INSN_18189BAF9
        endif
		ulong local72 = 0

		rootGroup.ConvertContent()

		INSN_18189BAF9:
		local55 += 1

		INSN_18189BB04:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayConditionGroupData_Editor
	System.Void .ctor()

		base..ctor()
		return


