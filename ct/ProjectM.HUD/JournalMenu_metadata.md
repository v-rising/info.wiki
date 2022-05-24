Type: ProjectM.UI.JournalMenu:
	Base Class: 
		ProjectM.UI.HUDMenu

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: ScrollView
		Type: UnityEngine.UI.ScrollRect
		Offset in Defining Type: 0x70
		Has Default: False

	Field: JournalCategoryPrefab
		Type: ProjectM.UI.JournalCategoryEntry
		Offset in Defining Type: 0x78
		Has Default: False

	Field: CategoryListParent
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x80
		Has Default: False

	Field: AchievementPrefab
		Type: ProjectM.UI.AchievementEntry
		Offset in Defining Type: 0x88
		Has Default: False

	Field: AchievementListParent
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x90
		Has Default: False

	Field: Achievements
		Type: ProjectM.UI.AchievementsCollection
		Offset in Defining Type: 0x98
		Has Default: False

	Field: JournalCategories
		Type: ProjectM.UI.JournalCategoriesCollection
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: Settings
		Type: ProjectM.UI.JournalSettings
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _AchievementSubTasksInProgress
		Type: System.Collections.Generic.List`1<ProjectM.AchievementInProgressElement>
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _CategoryCache
		Type: StunShared.UI.UI_Cache`1<ProjectM.UI.JournalCategoryEntry>
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _AchievementCache
		Type: StunShared.UI.UI_Cache`1<ProjectM.UI.AchievementEntry>
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: _Initialized
		Type: System.Boolean
		Offset in Defining Type: 0xC8
		Has Default: False

	Method: get_AchievementSubTasksInProgress:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.AchievementInProgressElement>
		File Offset 0x00C87A30
		Ram Offset 0x180c88c30
		Virtual Method Slot: 65535

	Method: get_CatecgoryCache:
		Accessibility: Public
		Return Type: StunShared.UI.UI_Cache`1<ProjectM.UI.JournalCategoryEntry>
		File Offset 0x00C71EF0
		Ram Offset 0x180c730f0
		Virtual Method Slot: 65535

	Method: get_AchievementCache:
		Accessibility: Public
		Return Type: StunShared.UI.UI_Cache`1<ProjectM.UI.AchievementEntry>
		File Offset 0x00C862D0
		Ram Offset 0x180c874d0
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 9

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x024055D0
		Ram Offset 0x1824067d0
		Virtual Method Slot: 65535

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024055D0
		Ram Offset 0x1824067d0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02405700
		Ram Offset 0x182406900
		Virtual Method Slot: 65535
