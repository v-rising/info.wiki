Type: ProjectM.UI.JournalMenuMapper:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.JournalMenuMapper/<>c__DisplayClass24_0
		ProjectM.UI.JournalMenuMapper/<>c__DisplayClass25_0
		ProjectM.UI.JournalMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0
		ProjectM.UI.JournalMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob1
		ProjectM.UI.JournalMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.UI.JournalMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _AchievementSubTasksInProgress
		Type: System.Collections.Generic.List`1<ProjectM.AchievementInProgressElement>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _DiscoveredAchievements
		Type: System.Collections.Generic.List`1<ProjectM.AchievementDiscoveredElement>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _AchievementsClaimed
		Type: System.Collections.Generic.List`1<ProjectM.AchievementClaimedElement>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _AllVBloods
		Type: System.Collections.Generic.HashSet`1<ProjectM.AchievementInProgressElement>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _AllVBloods2
		Type: System.Collections.Generic.List`1<ProjectM.VBloodClientDataTesting>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _SortedAchievements
		Type: System.Collections.Generic.List`1<ProjectM.AchievementEntryData>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _Menu
		Type: ProjectM.UI.JournalMenu
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _Achievements
		Type: System.Collections.Generic.List`1<ProjectM.AchievementAuthoring>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _AllEntriesData
		Type: System.Collections.Generic.List`1<ProjectM.AchievementEntryData>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _CurrentCategori
		Type: ProjectM.JournalCategoryType
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _AnnoucementParent
		Type: ProjectM.UI.AnnouncementHUDParent
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _FrameCounter
		Type: System.Int32
		Offset in Defining Type: 0x98
		Has Default: False

	Field: <>OnStartRunning_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: <>OnStartRunning_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: <>OnStartRunning_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: <>OnStartRunning_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xF8
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00CCD350
		Ram Offset 0x180ccdf50
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 9

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00CCD6C0
		Ram Offset 0x180cce2c0
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0082C800
		Ram Offset 0x18082d400
		Virtual Method Slot: 7

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CCC340
		Ram Offset 0x180cccf40
		Virtual Method Slot: 14

		Parameter 0:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
		Parameter 1:
			Name: keyFlags
			Type: ProjectM.InputFlag
			Default Value: 
		Parameter 2:
			Name: analogFlags
			Type: ProjectM.AnalogInput
			Default Value: 
	Method: HandleInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00CCDBF0
		Ram Offset 0x180cce7f0
		Virtual Method Slot: 13

	Method: ResetScroll:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CCF3E0
		Ram Offset 0x180ccffe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: scrollView
			Type: UnityEngine.UI.ScrollRect
			Default Value: 
	Method: SetupCategoryButtonListener:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CCF450
		Ram Offset 0x180cd0050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: ProjectM.UI.JournalCategoryEntry
			Default Value: 
		Parameter 1:
			Name: categoryType
			Type: ProjectM.JournalCategoryType
			Default Value: 
	Method: AddButtonListener:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CCC240
		Ram Offset 0x180ccce40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: ProjectM.UI.AchievementEntry
			Default Value: 
	Method: UpdateAchievementOrderBasedOnCompleted:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CD0050
		Ram Offset 0x180cd0c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: ProjectM.UI.JournalSettings
			Default Value: 
	Method: SortVBloodDataBySortOrder:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x00CCF560
		Ram Offset 0x180cd0160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: ProjectM.VBloodClientDataTesting
			Default Value: 
		Parameter 1:
			Name: b
			Type: ProjectM.VBloodClientDataTesting
			Default Value: 
	Method: IsDepencencyClear:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00CCC900
		Ram Offset 0x180ccd500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dependency
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: IsDiscovered:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00CCCAC0
		Ram Offset 0x180ccd6c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: achievementGUID
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: IsCompleted:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00CCC750
		Ram Offset 0x180ccd350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: achievement
			Type: ProjectM.AchievementEntryData
			Default Value: 
	Method: IsAchievementCompletedV2:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00CCC500
		Ram Offset 0x180ccd100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: achievementGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: IsSubTaskCompleted:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00CCCC50
		Ram Offset 0x180ccd850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: requiredCompletedCount
			Type: System.Int32
			Default Value: 
	Method: IsAchievementClaimedV2:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00CCC370
		Ram Offset 0x180cccf70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: achievementGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__18_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CCF5C0
		Ram Offset 0x180cd01c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: annoucementParent
			Type: ProjectM.UI.AnnouncementHUDParent
			Default Value: 
	Method: <OnStartRunning>b__18_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CCF5D0
		Ram Offset 0x180cd01d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: menu
			Type: ProjectM.UI.JournalMenu
			Default Value: 
	Method: <OnUpdate>b__22_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CCF620
		Ram Offset 0x180cd0220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: src
			Type: ProjectM.VBloodConsumeSource
			Default Value: 
	Method: <OnUpdate>b__22_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CCF7F0
		Ram Offset 0x180cd03f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: owner
			Type: ProjectM.AchievementOwner
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00CCCD30
		Ram Offset 0x180ccd930
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnStartRunning_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00CCF9D0
		Ram Offset 0x180cd05d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnStartRunning_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00CCFB30
		Ram Offset 0x180cd0730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00CCFC90
		Ram Offset 0x180cd0890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00CCFEC0
		Ram Offset 0x180cd0ac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 