Type: AchievementEntryData


	Generated Pseudocode:

	Declaring Type: ProjectM.AchievementEntryData
	ProjectM.AchievementSubTaskEntryData[] get_SubTasks()
		ProjectM.AchievementSubTaskEntryData[] SubTasks = this.<SubTasks>k__BackingField
		return SubTasks



	Generated Pseudocode:

	Declaring Type: ProjectM.AchievementEntryData
	System.Void set_SubTasks(ProjectM.AchievementSubTaskEntryData[] value)
		this.<SubTasks>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: ProjectM.AchievementEntryData
	System.Void SetFromAuthoring(ProjectM.AchievementAuthoring authoring)
		ProjectM.PrefabGuidComponent PrefabGuidComponent = authoring.<PrefabGuidComponent>k__BackingField

		System.Int32 guidHash = PrefabGuidComponent.GuidHash
		ulong local5 = 0
		this.AchievementGUID = guidHash

		[instruction error - managed method being called is null]
		this.RewardGUID = guidHash
		ProjectM.PrefabGuidComponent rewardPrefab = authoring.RewardPrefab
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(rewardPrefab, local8) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.PrefabGuidComponent rewardPrefab2 = authoring.RewardPrefab

		    System.Int32 guidHash2 = rewardPrefab2.GuidHash
		    this.RewardGUID = guidHash2
		endif
        
		ulong local13 = 0

		System.Int64 workingSet = System.Environment.WorkingSet
		this.Dependency = workingSet
		ProjectM.PrefabGuidComponent dependencyPrefab = authoring.DependencyPrefab
		ulong local17 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(dependencyPrefab, local17) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_1822E5161
        endif
		ProjectM.PrefabGuidComponent dependencyPrefab2 = authoring.DependencyPrefab

		System.Int32 guidHash3 = dependencyPrefab2.GuidHash
		this.Dependency = guidHash3

		INSN_1822E5161:
		ProjectM.JournalCategoryType journalCategory = authoring.JournalCategory
		this.JournalCategory = journalCategory
		ProjectM.JournalTooltipAsset journalTooltip = authoring.JournalTooltip
		ulong local25 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(journalTooltip, local25) //(Object x, Object y)
		ulong local27 = 0

		if (boolean3 != False)
            goto INSN_1822E51B7
        endif
		this.TooltipSprite = local27
		ulong local29 = 0
		this.TooltipText = local29
		this. = local29

		INSN_1822E51B7:
		ProjectM.JournalTooltipAsset journalTooltip2 = authoring.JournalTooltip
		UnityEngine.Sprite icon = journalTooltip2.Icon
		this.TooltipSprite = icon
		ProjectM.JournalTooltipAsset journalTooltip3 = authoring.JournalTooltip
		StunLocalization.LocalizationKey text = journalTooltip3.Text
		this.TooltipText = text
		StunLocalization.LocalizationKey quest = authoring.Quest
		this.Quest = quest
		StunLocalization.LocalizationKey flavor = authoring.Flavor
		this.Flavor = flavor
		StunLocalization.LocalizationKey overrideRewardText = authoring.OverrideRewardText
		this.RequiredCompletedCount = 2
		this.OverrideRewardText = overrideRewardText
		System.Int32 ID = authoring.<ID>k__BackingField
		this.ID = ID
		ProjectM.AchievementSubTaskAuthoring[] achievementSubTasks = authoring.AchievementSubTasks
		System.Int32 length = achievementSubTasks.Length
		ProjectM.AchievementSubTaskEntryData[] local40 = new ProjectM.AchievementSubTaskEntryData[length]
		this.<SubTasks>k__BackingField = local40

		if (length <= 0)
            goto INSN_1822E52FA
        endif
		ProjectM.AchievementSubTaskAuthoring[] achievementSubTasks2 = authoring.AchievementSubTasks
		ProjectM.AchievementSubTaskAuthoring achievementSubTaskAuthoring = achievementSubTasks2[local27]

		ProjectM.PrefabGuidComponent component = achievementSubTaskAuthoring.GetComponent<ProjectM.PrefabGuidComponent>()

		System.Int32 guidHash4 = component.GuidHash
		StunLocalization.LocalizationKey taskTitle = achievementSubTaskAuthoring.TaskTitle
		System.Int32 requiredCompletedCount = achievementSubTaskAuthoring.RequiredCompletedCount
		System.Boolean divideVisualsBy100 = achievementSubTaskAuthoring.DivideVisualsBy100
		local27 += 1
		System.Int64 local49 = local27 * 28
		component += local49
		component._Guid = guidHash4
		component.SkipAttachBuffer = divideVisualsBy100

		INSN_1822E52FA:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AchievementEntryData
	System.Void SetFromVBloodStuff()
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()


