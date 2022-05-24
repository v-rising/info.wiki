Type: AchievementSubTaskAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.AchievementSubTaskAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		StunLocalization.LocalizationKey taskTitle = this.TaskTitle
		ProjectM.PrefabGuidComponent prefabReference = this.PrefabReference
		ulong local6 = 0
		System.Int32 requiredCompletedCount = this.RequiredCompletedCount
		ProjectM.EntityCategory entityCategory = this.EntityCategory
		ulong local11 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(prefabReference, local11) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.PrefabGuidComponent prefabReference2 = this.PrefabReference

		    System.Int32 guidHash = prefabReference2.GuidHash
		else
		    ulong local16 = 0

		    [instruction error - managed method being called is null]
		endif
        
		ProjectM.TechDataAsset techReference = this.TechReference
		ulong local19 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(techReference, local19) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_18494A09C
        endif
		ProjectM.TechDataAsset techReference2 = this.TechReference

		System.Int32 guidHash2 = techReference2.GuidHash

		INSN_18494A09C:
		ulong local24 = 0

		[instruction error - managed method being called is null]
		ProjectM.GameplayConditionGroupData_Editor_Parent condition = this.Condition
		ProjectM.AchievementProgressType progressType = this.ProgressType
		ProjectM.AchievementProgressLinkType progressLinkType = this.ProgressLinkType

		System.Int32 int32 = condition.Convert()

		System.Boolean boolean3 = .AddComponentData<ProjectM.AchievementSubTaskData>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AchievementSubTaskAuthoring
	System.Void .ctor()
		this.RequiredCompletedCount = 1

		base..ctor()
		return


