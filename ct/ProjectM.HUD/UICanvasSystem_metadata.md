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
		File Offset 0x027C9570
		Ram Offset 0x1827ca770
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x027C9630
		Ram Offset 0x1827ca830
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x027C9690
		Ram Offset 0x1827ca890
		Virtual Method Slot: 13

	Method: UpdateHideIfDisabled:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x027C9970
		Ram Offset 0x1827cab70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: canvas
			Type: ProjectM.UI.UICanvasBase
			Default Value: 
	Method: UpdateFadeToBlackAlpha:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x027C9910
		Ram Offset 0x1827cab10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: canvas
			Type: ProjectM.UI.UICanvasBase
			Default Value: 
	Method: GetFadeToBlackAlpha:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x027C90B0
		Ram Offset 0x1827ca2b0
		Virtual Method Slot: 65535

	Method: ApplyHideUISetting:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x027C90A0
		Ram Offset 0x1827ca2a0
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
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x027C9300
		Ram Offset 0x1827ca500
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForGetFadeToBlack_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x027C9780
		Ram Offset 0x1827ca980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_GetFadeToBlack_RunWithoutJobSystem_00001413$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027C92B0
		Ram Offset 0x1827ca4b0
		Virtual Method Slot: 65535
