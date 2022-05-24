Type: ProjectM.UI.UICanvasSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UI.UICanvasSystem/<>c__DisplayClass8_0
		ProjectM.UI.UICanvasSystem/ProjectM.UI.<>c__DisplayClass_GetFadeToBlack

	Field: _HudMenusCanvas
		Type: UnityEngine.CanvasGroup
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _UIDataSystem
		Type: ProjectM.UI.UIDataSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _DisableUISettingsAccessor
		Type: SingletonAccessor`1<ProjectM.UI.DisableUISettingsSingleton>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>GetFadeToBlack_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>GetFadeToBlack_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00FCCDD0
		Ram Offset 0x180fcd9d0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00FCCE90
		Ram Offset 0x180fcda90
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00FCCEF0
		Ram Offset 0x180fcdaf0
		Virtual Method Slot: 13

	Method: UpdateHideIfDisabled:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FCD1D0
		Ram Offset 0x180fcddd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: canvas
			Type: ProjectM.UI.UICanvasBase
			Default Value: 
	Method: UpdateFadeToBlackAlpha:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FCD170
		Ram Offset 0x180fcdd70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: canvas
			Type: ProjectM.UI.UICanvasBase
			Default Value: 
	Method: GetFadeToBlackAlpha:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x00FCC910
		Ram Offset 0x180fcd510
		Virtual Method Slot: 65535

	Method: ApplyHideUISetting:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FCC900
		Ram Offset 0x180fcd500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hideUI
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: gameObject
			Type: UnityEngine.GameObject
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00FCCB60
		Ram Offset 0x180fcd760
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForGetFadeToBlack_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00FCCFE0
		Ram Offset 0x180fcdbe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_GetFadeToBlack_RunWithoutJobSystem_00001412$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FCCB10
		Ram Offset 0x180fcd710
		Virtual Method Slot: 65535
