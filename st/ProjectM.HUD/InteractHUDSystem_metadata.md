Type: ProjectM.UI.InteractHUDSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UI.InteractHUDSystem/<>c__DisplayClass9_0
		ProjectM.UI.InteractHUDSystem/ProjectM.UI.<>c__DisplayClass_CheckIfInteracting

	Field: _UIDataSystem
		Type: ProjectM.UI.UIDataSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _InteractHUD
		Type: ProjectM.UI.InteractHUDParent
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _ServerDebugSettings
		Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _CachedTeamsChecked
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>CheckIfInteracting_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>CheckIfInteracting_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x70
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00CBB290
		Ram Offset 0x180cbbe90
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00CBB3F0
		Ram Offset 0x180cbbff0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00CBB4D0
		Ram Offset 0x180cbc0d0
		Virtual Method Slot: 13

	Method: UpdateInteractUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CBCEB0
		Ram Offset 0x180cbdab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: interactorTarget
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: itemLevel
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: isRelic
			Type: System.Boolean
			Default Value: 
	Method: UpdateZoom:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CBDBF0
		Ram Offset 0x180cbe7f0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00CBB020
		Ram Offset 0x180cbbc20
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForCheckIfInteracting_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00CBCD20
		Ram Offset 0x180cbd920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_CheckIfInteracting_RunWithoutJobSystem_00000DC2$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CBAFD0
		Ram Offset 0x180cbbbd0
		Virtual Method Slot: 65535
