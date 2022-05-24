Type: ProjectM.UI.TargetInfoParentSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UI.TargetInfoParentSystem/<>c__DisplayClass18_0
		ProjectM.UI.TargetInfoParentSystem/ProjectM.UI.<>c__DisplayClass_ValidateAndUpdatePickedUnit_LambdaJob0

	Field: _TargetInfoParent
		Type: ProjectM.UI.TargetInfoParent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _HideHUDBuffQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _UIDataSystem
		Type: ProjectM.UI.UIDataSystem
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _CachedTeamsChecked
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _TargetUnitQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _TargetUnitQueryMask
		Type: Unity.Entities.EntityQueryMask
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _TargetStructureQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _TargetStructureQueryMask
		Type: Unity.Entities.EntityQueryMask
		Offset in Defining Type: 0x88
		Has Default: False

	Field: levelTierLess
		Type: System.Int32
		Offset in Defining Type: 0x98
		Has Default: False

	Field: levelTierEven
		Type: System.Int32
		Offset in Defining Type: 0x9C
		Has Default: False

	Field: LevelTierAbove1
		Type: System.Int32
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: LevelTierAbove2
		Type: System.Int32
		Offset in Defining Type: 0xA4
		Has Default: False

	Field: LevelTierMax
		Type: System.Int32
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: <>ValidateAndUpdatePickedUnit_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: <>ValidateAndUpdatePickedUnit_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xC0
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x027BF660
		Ram Offset 0x1827c0860
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x027BFB40
		Ram Offset 0x1827c0d40
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x027BFC20
		Ram Offset 0x1827c0e20
		Virtual Method Slot: 13

	Method: ValidateAndUpdatePickedUnit:
		Accessibility: Private
		Return Type: ProjectM.UI.TargetInfoParent/Data
		File Offset 0x027C0D30
		Ram Offset 0x1827c1f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pickedUnit
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: time
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: localTeam
			Type: ProjectM.Team
			Default Value: 
	Method: TryGetCustomName:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x027C00C0
		Ram Offset 0x1827c12c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: isAlly
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: result
			Type: Unity.Collections.FixedString64
			Default Value: 
	Method: ValidateAndUpdatePickedStructure:
		Accessibility: Private
		Return Type: ProjectM.UI.TargetInfoParent/Data
		File Offset 0x027C04C0
		Ram Offset 0x1827c16c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localTeam
			Type: ProjectM.Team
			Default Value: 
		Parameter 1:
			Name: pickedStructure
			Type: Unity.Entities.Entity
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027C2240
		Ram Offset 0x1827c3440
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x027BF3F0
		Ram Offset 0x1827c05f0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForValidateAndUpdatePickedUnit_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x027C0330
		Ram Offset 0x1827c1530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_ValidateAndUpdatePickedUnit_LambdaJob0_RunWithoutJobSystem_0000103F$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027BF3A0
		Ram Offset 0x1827c05a0
		Virtual Method Slot: 65535
