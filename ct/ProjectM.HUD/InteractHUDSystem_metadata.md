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
		File Offset 0x023F0270
		Ram Offset 0x1823f1470
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x023F03D0
		Ram Offset 0x1823f15d0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x023F04B0
		Ram Offset 0x1823f16b0
		Virtual Method Slot: 13

	Method: UpdateInteractUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023F1E90
		Ram Offset 0x1823f3090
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
		File Offset 0x023F2BD0
		Ram Offset 0x1823f3dd0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x023F0000
		Ram Offset 0x1823f1200
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForCheckIfInteracting_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x023F1D00
		Ram Offset 0x1823f2f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_CheckIfInteracting_RunWithoutJobSystem_00000DC2$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023EFFB0
		Ram Offset 0x1823f11b0
		Virtual Method Slot: 65535
