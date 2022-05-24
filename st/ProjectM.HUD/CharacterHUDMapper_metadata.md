Type: ProjectM.UI.CharacterHUDMapper:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UI.CharacterHUDMapper/<>c__DisplayClass8_0
		ProjectM.UI.CharacterHUDMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.UI.CharacterHUDMapper/ProjectM.UI.<>c__DisplayClass_CharacterHUDMapper

	Field: _HudCanvas
		Type: UnityEngine.Canvas
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: levelTierLess
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: levelTierEven
		Type: System.Int32
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: LevelTierAbove1
		Type: System.Int32
		Offset in Defining Type: 0x30
		Has Default: False

	Field: LevelTierAbove2
		Type: System.Int32
		Offset in Defining Type: 0x34
		Has Default: False

	Field: LevelTierMax
		Type: System.Int32
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>CharacterHUDMapper_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>CharacterHUDMapper_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x68
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00EE4D10
		Ram Offset 0x180ee5910
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00EE4D70
		Ram Offset 0x180ee5970
		Virtual Method Slot: 13

	Method: UpdateZoom:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EE73F0
		Ram Offset 0x180ee7ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: ProjectM.UI.CharacterHUDEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.CharacterHUDEntry/Data
			Default Value: 
	Method: UpdateBloodQuality:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00EE5A40
		Ram Offset 0x180ee6640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: ProjectM.UI.CharacterHUDEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.CharacterHUDEntry/Data
			Default Value: 
		Parameter 2:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
	Method: UpdateProgressBar:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00EE6F90
		Ram Offset 0x180ee7b90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: ProjectM.UI.CharacterHUDEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.CharacterHUDEntry/Data
			Default Value: 
	Method: UpdateWeaponCharges:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00EE71F0
		Ram Offset 0x180ee7df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: ProjectM.UI.CharacterHUDEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.CharacterHUDEntry/Data
			Default Value: 
	Method: UpdateJumpDown:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00EE6330
		Ram Offset 0x180ee6f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: ProjectM.UI.CharacterHUDEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.CharacterHUDEntry/Data
			Default Value: 
	Method: UpdateLevelDifference:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00EE6640
		Ram Offset 0x180ee7240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: ProjectM.UI.CharacterHUDEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.CharacterHUDEntry/Data
			Default Value: 
		Parameter 2:
			Name: teamSettings
			Type: ProjectM.UI.CharacterHUDSettings/TeamHUDSetting
			Default Value: 
		Parameter 3:
			Name: levelDiff
			Type: System.Single
			Default Value: 
	Method: UpdateCastTime:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00EE5DC0
		Ram Offset 0x180ee69c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: ProjectM.UI.CharacterHUDEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.CharacterHUDEntry/Data
			Default Value: 
	Method: UpdateHealth:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00EE60E0
		Ram Offset 0x180ee6ce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: ProjectM.UI.CharacterHUDEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.CharacterHUDEntry/Data
			Default Value: 
		Parameter 2:
			Name: teamSettings
			Type: ProjectM.UI.CharacterHUDSettings/TeamHUDSetting
			Default Value: 
		Parameter 3:
			Name: levelDiff
			Type: System.Single
			Default Value: 
	Method: UpdateAbilityCharge:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00EE56E0
		Ram Offset 0x180ee62e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: ProjectM.UI.CharacterHUDEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.CharacterHUDEntry/Data
			Default Value: 
	Method: UpdateAbilityCharge2:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00EE53A0
		Ram Offset 0x180ee5fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: ProjectM.UI.CharacterHUDEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.CharacterHUDEntry/Data
			Default Value: 
	Method: UpdateEnergy:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00EE5EB0
		Ram Offset 0x180ee6ab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: ProjectM.UI.CharacterHUDEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.CharacterHUDEntry/Data
			Default Value: 
	Method: UpdateName:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00EE6BF0
		Ram Offset 0x180ee77f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: ProjectM.UI.CharacterHUDEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.CharacterHUDEntry/Data
			Default Value: 
		Parameter 2:
			Name: teamSettings
			Type: ProjectM.UI.CharacterHUDSettings/TeamHUDSetting
			Default Value: 
		Parameter 3:
			Name: levelDiff
			Type: System.Single
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EE75A0
		Ram Offset 0x180ee81a0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00EE4910
		Ram Offset 0x180ee5510
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00EE5240
		Ram Offset 0x180ee5e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCharacterHUDMapper_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00EE5070
		Ram Offset 0x180ee5c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 