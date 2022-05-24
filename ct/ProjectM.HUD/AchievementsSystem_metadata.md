Type: ProjectM.UI.AchievementsSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.AchievementsSystem/<>c__DisplayClass12_0
		ProjectM.UI.AchievementsSystem/<>c__DisplayClass12_1
		ProjectM.UI.AchievementsSystem/<>c__DisplayClass12_2
		ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_InitializeVBloodSources
		ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_UpdateClosestVBloodAchievement

	Field: _UIDataSystem
		Type: ProjectM.UI.UIDataSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _AchievementParent
		Type: ProjectM.UI.AchievementsParent
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _AnnouncementParent
		Type: ProjectM.UI.AnnouncementHUDParent
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _ServerGameBalanceSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _BuffQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>InitializeVBloodSources_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>InitializeVBloodSources_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <>UpdateClosestVBloodAchievement_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <>UpdateClosestVBloodAchievement_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x98
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02551850
		Ram Offset 0x182552a50
		Virtual Method Slot: 5

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02551A60
		Ram Offset 0x182552c60
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E08C80
		Ram Offset 0x181e09e80
		Virtual Method Slot: 7

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02551480
		Ram Offset 0x182552680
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
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x025519B0
		Ram Offset 0x182552bb0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02551AB0
		Ram Offset 0x182552cb0
		Virtual Method Slot: 13

	Method: CopyBufferToList:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02753990
		Ram Offset 0x182754b90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localUserEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: toFill
			Type: System.Collections.Generic.List`1<T>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02551520
		Ram Offset 0x182552720
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02552B90
		Ram Offset 0x182553d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForInitializeVBloodSources_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02552960
		Ram Offset 0x182553b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateClosestVBloodAchievement_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02552CF0
		Ram Offset 0x182553ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 