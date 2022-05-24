Type: AchievementAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.AchievementAuthoring
	ProjectM.PrefabGuidComponent get_PrefabGuidComponent()
		ProjectM.PrefabGuidComponent PrefabGuidComponent = this.<PrefabGuidComponent>k__BackingField
		return PrefabGuidComponent



	Generated Pseudocode:

	Declaring Type: ProjectM.AchievementAuthoring
	System.Void set_PrefabGuidComponent(ProjectM.PrefabGuidComponent value)
		this.<PrefabGuidComponent>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: ProjectM.AchievementAuthoring
	System.Int32 get_ID()
		System.Int32 ID = this.<ID>k__BackingField
		return ID



	Generated Pseudocode:

	Declaring Type: ProjectM.AchievementAuthoring
	System.Void set_ID(System.Int32 value)
		this.<ID>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AchievementAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ulong local5 = 0

		[instruction error - managed method being called is null]
		ProjectM.PrefabGuidComponent rewardPrefab = this.RewardPrefab
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(rewardPrefab, local8) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.PrefabGuidComponent rewardPrefab2 = this.RewardPrefab

		    System.Int32 guidHash = rewardPrefab2.GuidHash
		endif
        
		ulong local13 = 0

		[instruction error - managed method being called is null]
		ProjectM.PrefabGuidComponent dependencyPrefab = this.DependencyPrefab
		ulong local16 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(dependencyPrefab, local16) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_1849498E6
        endif
		ProjectM.PrefabGuidComponent dependencyPrefab2 = this.DependencyPrefab

		System.Int32 guidHash2 = dependencyPrefab2.GuidHash

		INSN_1849498E6:

		System.Boolean boolean3 = .AddComponentData<ProjectM.AchievementData>(entity, local4) //(Entity entity, T componentData)

		Unity.Entities.DynamicBuffer`1<ProjectM.AchievementSubTaskEntry> dynamicBuffer = .AddBuffer<ProjectM.AchievementSubTaskEntry>()
		ulong local23 = 0
		ProjectM.AchievementSubTaskAuthoring[] achievementSubTasks = this.AchievementSubTasks

		while (local23 < achievementSubTasks.Length)
		    ProjectM.AchievementSubTaskAuthoring achievementSubTaskAuthoring = achievementSubTasks[local23]

		    ProjectM.PrefabGuidComponent component = achievementSubTaskAuthoring.GetComponent<ProjectM.PrefabGuidComponent>()

		    System.Int32 guidHash3 = component.GuidHash

		    System.Int32 int32 = .Add(guidHash3) //(T elem)
		    ProjectM.AchievementSubTaskAuthoring[] achievementSubTasks2 = this.AchievementSubTasks
		    local23 += 1
		endwhile
        

		ProjectM.PrefabGuidComponent component2 = base.GetComponent<ProjectM.PrefabGuidComponent>()
		ProjectM.ManagedAchievementData managedAchievementData = new ProjectM.ManagedAchievementData()

		managedAchievementData..ctor()
		StunLocalization.LocalizationKey quest = this.Quest
		managedAchievementData.Quest = quest
		StunLocalization.LocalizationKey flavor = this.Flavor
		managedAchievementData.Flavor = flavor
		StunLocalization.LocalizationKey overrideRewardText = this.OverrideRewardText
		managedAchievementData.OverrideRewardText = overrideRewardText

		System.Int32 guidHash4 = component2.GuidHash

		GameDataConversionUtilities.RegisterManagedPrefabData<ProjectM.ManagedAchievementData>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AchievementAuthoring
	System.Void .ctor()

		base..ctor()
		return


