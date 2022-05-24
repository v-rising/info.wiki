Type: ProjectM.UI.AnnouncementHUDParent:
	Base Class: 
		StunShared.UI.StunGUIBehaviour

	Interfaces:
		StunShared.UI.IInitializeableUI

	Field: AnnouncementDay
		Type: StunShared.UI.Motion2DBinding
		Offset in Defining Type: 0x28
		Has Default: False

	Field: AnnouncementNight
		Type: StunShared.UI.Motion2DBinding
		Offset in Defining Type: 0x30
		Has Default: False

	Field: AnnouncementBloodMoon
		Type: StunShared.UI.Motion2DBinding
		Offset in Defining Type: 0x38
		Has Default: False

	Field: AnnouncementAchievement
		Type: StunShared.UI.Motion2DBinding
		Offset in Defining Type: 0x40
		Has Default: False

	Field: AnnouncementBasic
		Type: StunShared.UI.Motion2DBinding
		Offset in Defining Type: 0x48
		Has Default: False

	Field: AnnouncementDay_DayNumber
		Type: LocalizedText
		Offset in Defining Type: 0x50
		Has Default: False

	Field: AnnouncementNight_DayNumber
		Type: LocalizedText
		Offset in Defining Type: 0x58
		Has Default: False

	Field: AnnouncementBloodMoon_DayNumber
		Type: LocalizedText
		Offset in Defining Type: 0x60
		Has Default: False

	Field: DayX
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x68
		Has Default: False

	Field: Achievement_Header
		Type: LocalizedText
		Offset in Defining Type: 0x78
		Has Default: False

	Field: Achievement_SubHeader
		Type: LocalizedText
		Offset in Defining Type: 0x80
		Has Default: False

	Field: LKey_AchievementAbility
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x88
		Has Default: False

	Field: LKey_AchievementPerk
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x98
		Has Default: False

	Field: LKey_AchievementMaxLevels
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: LKey_AchievementMaxLevelsText
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: LKey_AchievementExperience
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: LKey_AchievementExperienceText
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: LKey_AchievementWisdom
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: LKey_AchievementWisdomText
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: LKey_AchievementEssence
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x108
		Has Default: False

	Field: LKey_AchievementEssenceText
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x118
		Has Default: False

	Field: LKey_AchievementRecipe
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x128
		Has Default: False

	Field: LKey_AchievementBlueprint
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x138
		Has Default: False

	Field: LKey_AchievementUnlocks
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x148
		Has Default: False

	Field: LKey_AchievementShapeshift
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x158
		Has Default: False

	Field: LKey_VBloodUnlocks
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x168
		Has Default: False

	Field: LKey_LevelUpHeader
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x178
		Has Default: False

	Field: LKey_LevelUpText
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x188
		Has Default: False

	Field: LKey_AreaDiscovered
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x198
		Has Default: False

	Field: _EntityManager
		Type: Unity.Entities.EntityManager
		Offset in Defining Type: 0x1A8
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x1B0
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x1B8
		Has Default: False

	Method: StunShared.UI.IInitializeableUI.InitializeUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02560B70
		Ram Offset 0x182561d70
		Virtual Method Slot: 4

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0255E6C0
		Ram Offset 0x18255f8c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 2:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: ShowLevelUpAnnouncement:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02560A00
		Ram Offset 0x182561c00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: points
			Type: System.Int32
			Default Value: 
	Method: ShowBasicAnnouncement:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02560950
		Ram Offset 0x182561b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: headerKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 1:
			Name: subHeaderKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: ShowAreaDiscovered:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025608B0
		Ram Offset 0x182561ab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: areaNameKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: FetchTechRewards:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0255E470
		Ram Offset 0x18255f670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: unlocksTechs
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookTechElement>
			Default Value: 
		Parameter 1:
			Name: techRecipe
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.TechUnlockRecipeBuffer>
			Default Value: 
		Parameter 2:
			Name: techBlueprint
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.TechUnlockBlueprintBuffer>
			Default Value: 
		Parameter 3:
			Name: techShapeshifts
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookShapeshiftElement>
			Default Value: 
		Parameter 4:
			Name: rewardString
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: ShowAchievementAnnouncement:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0255E790
		Ram Offset 0x18255f990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabGUID
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CB0660
		Ram Offset 0x181cb1860
		Virtual Method Slot: 65535
