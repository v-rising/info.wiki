Type: GameplayConditionComponentData_Editor


	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayConditionComponentData_Editor
	System.Void Convert(Unity.Entities.DynamicBuffer`1<ProjectM.GameplayCondition> conditionBuffer)
		ProjectM.ConditionSource conditionSource = this.ConditionSource
		ulong local3 = 0
		System.Single floatValue = this.FloatValue
		ProjectM.ConditionTypes conditionType = this.ConditionType
		ProjectM.ConditionTarget conditionTarget = this.ConditionTarget
		System.Boolean boolValue = this.BoolValue
		System.Int32 intValue = this.IntValue

		if (conditionSource == 59)
		    System.Int64 itemCategory = this.ItemCategory
		endif
        
		ProjectM.WeakAssetReference`1<ProjectM.DayTimeSpanSettings> dayTimeSpan = this.DayTimeSpan

		System.Boolean isReferenceSet = dayTimeSpan.IsReferenceSet

		if (isReferenceSet != False)
            goto INSN_18189B555
        endif
		ProjectM.WeakAssetReference`1<UnityEngine.Object> techReferenceValue = this.TechReferenceValue

		System.Boolean isReferenceSet2 = techReferenceValue.IsReferenceSet

		if (isReferenceSet2 != False)
            goto INSN_18189B54F
        endif

		INSN_18189B54F:

		INSN_18189B555:
		ProjectM.WeakAssetReference`1<ProjectM.DayTimeSpanSettings> dayTimeSpan2 = this.DayTimeSpan

		ProjectM.PrefabGUID prefabGUID = dayTimeSpan2.GetPrefabGUID()
		ProjectM.EntityCategory entityCategoryValue = this.EntityCategoryValue
		ProjectM.WeaponType weaponTypeValue = this.WeaponTypeValue

		System.Int32 int32 = conditionBuffer.Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayConditionComponentData_Editor
	System.Void .ctor()

		base..ctor()
		return


