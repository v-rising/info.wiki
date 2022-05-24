Type: ProjectM.UI.JournalHelper:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: _CachedRewardString
		Type: System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,StunLocalization.LocalizedString>
		Offset in Defining Type: 0x7519CFC
		Has Default: False

	Method: TryGetAchievementInProgressData:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00CCBF30
		Ram Offset 0x180cccb30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: sortedAchievements
			Type: System.Collections.Generic.List`1<ProjectM.AchievementEntryData>
			Default Value: 
		Parameter 2:
			Name: completedAchievements
			Type: System.Collections.Generic.List`1<ProjectM.AchievementInProgressElement>
			Default Value: 
		Parameter 3:
			Name: settings
			Type: ProjectM.UI.JournalSettings
			Default Value: 
		Parameter 4:
			Name: completedAchievementElement
			Type: ProjectM.AchievementInProgressElement
			Default Value: 
		Parameter 5:
			Name: completedAmount
			Type: System.Int32
			Default Value: 
		Parameter 6:
			Name: requiredAmount
			Type: System.Int32
			Default Value: 
		Parameter 7:
			Name: colorCode
			Type: System.String
			Default Value: 
	Method: GetRequiredCompletedAmount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00CCBC90
		Ram Offset 0x180ccc890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: requestedAchievement
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: sortedAchievements
			Type: System.Collections.Generic.List`1<ProjectM.AchievementEntryData>
			Default Value: 
	Method: FetchRewardString:
		Accessibility: Public
		Return Type: StunLocalization.LocalizedString
		File Offset 0x00CCA270
		Ram Offset 0x180ccae70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 2:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 3:
			Name: jSettings
			Type: ProjectM.UI.JournalSettings
			Default Value: 
		Parameter 4:
			Name: reward
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 5:
			Name: overrideText
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: GetSubTaskProgress:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00CCBE70
		Ram Offset 0x180ccca70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: achievementSubTasksInProgress
			Type: System.Collections.Generic.List`1<ProjectM.AchievementInProgressElement>
			Default Value: 
		Parameter 1:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: FetchTechReward:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CCBA30
		Ram Offset 0x180ccc630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 2:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 3:
			Name: unlocksTechs
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookTechElement>
			Default Value: 
		Parameter 4:
			Name: techRecipe
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.TechUnlockRecipeBuffer>
			Default Value: 
		Parameter 5:
			Name: techBlueprint
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.TechUnlockBlueprintBuffer>
			Default Value: 
		Parameter 6:
			Name: techShapeshifts
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookShapeshiftElement>
			Default Value: 
		Parameter 7:
			Name: rewardString
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CCC1C0
		Ram Offset 0x180cccdc0
		Virtual Method Slot: 65535
