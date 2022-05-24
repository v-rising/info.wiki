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
		File Offset 0x0270EFB0
		Ram Offset 0x1827101b0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0270F010
		Ram Offset 0x182710210
		Virtual Method Slot: 13

	Method: UpdateZoom:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02711690
		Ram Offset 0x182712890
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
		File Offset 0x0270FCE0
		Ram Offset 0x182710ee0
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
		File Offset 0x02711230
		Ram Offset 0x182712430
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
		File Offset 0x02711490
		Ram Offset 0x182712690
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
		File Offset 0x027105D0
		Ram Offset 0x1827117d0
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
		File Offset 0x027108E0
		Ram Offset 0x182711ae0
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
		File Offset 0x02710060
		Ram Offset 0x182711260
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
		File Offset 0x02710380
		Ram Offset 0x182711580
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
		File Offset 0x0270F980
		Ram Offset 0x182710b80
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
		File Offset 0x0270F640
		Ram Offset 0x182710840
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
		File Offset 0x02710150
		Ram Offset 0x182711350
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
		File Offset 0x02710E90
		Ram Offset 0x182712090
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
		File Offset 0x02711840
		Ram Offset 0x182712a40
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0270EBB0
		Ram Offset 0x18270fdb0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0270F4E0
		Ram Offset 0x1827106e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCharacterHUDMapper_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0270F310
		Ram Offset 0x182710510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 