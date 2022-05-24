Type: ProjectM.InteractSystemHUD:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.InteractSystemHUD/<>c__DisplayClass6_0
		ProjectM.InteractSystemHUD/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.InteractSystemHUD/ProjectM.<>c__DisplayClass_GoToHUDMenu

	Field: _UIDataSystem
		Type: ProjectM.UI.UIDataSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _BalanceSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>GoToHUDMenu_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>GoToHUDMenu_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x68
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x023F3350
		Ram Offset 0x1823f4550
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x023F3460
		Ram Offset 0x1823f4660
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x023F34A0
		Ram Offset 0x1823f46a0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x023F30C0
		Ram Offset 0x1823f42c0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x023F3CE0
		Ram Offset 0x1823f4ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForGoToHUDMenu_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x023F3AE0
		Ram Offset 0x1823f4ce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 