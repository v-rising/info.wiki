Type: ProjectM.UI.CharacterHUDSettings:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:

	Nested Types:
		ProjectM.UI.CharacterHUDSettings/LevelDifferenceColors
		ProjectM.UI.CharacterHUDSettings/WeaponChargesColors
		ProjectM.UI.CharacterHUDSettings/TeamType
		ProjectM.UI.CharacterHUDSettings/TeamHUDSetting
		ProjectM.UI.CharacterHUDSettings/ZoomSettings

	Field: TeamHUDSettings
		Type: System.Collections.Generic.List`1<ProjectM.UI.CharacterHUDSettings/TeamHUDSetting>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: EnemyTeamHudSettings
		Type: System.Collections.Generic.List`1<ProjectM.UI.CharacterHUDSettings/TeamHUDSetting>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: LevelDifferenceColorsData
		Type: ProjectM.UI.CharacterHUDSettings/LevelDifferenceColors
		Offset in Defining Type: 0x28
		Has Default: False

	Field: WeaponChargesColorsData
		Type: ProjectM.UI.CharacterHUDSettings/WeaponChargesColors
		Offset in Defining Type: 0x78
		Has Default: False

	Field: MaxXRotation
		Type: System.Single
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: MaxYRotation
		Type: System.Single
		Offset in Defining Type: 0xBC
		Has Default: False

	Field: MaxZRotation
		Type: System.Single
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: LowLevelThreshhold
		Type: System.Single
		Offset in Defining Type: 0xC4
		Has Default: False

	Field: LowLevelHealthColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: AlphaZoomSettings
		Type: ProjectM.UI.CharacterHUDSettings/ZoomSettings
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: ScaleZoomSettings
		Type: ProjectM.UI.CharacterHUDSettings/ZoomSettings
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: OffsetYZoomSettings
		Type: ProjectM.UI.CharacterHUDSettings/ZoomSettings
		Offset in Defining Type: 0x108
		Has Default: False

	Method: GetTeamHUDSetting:
		Accessibility: Public
		Return Type: ProjectM.UI.CharacterHUDSettings/TeamHUDSetting
		File Offset 0x027BC370
		Ram Offset 0x1827bd570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamType
			Type: ProjectM.UI.CharacterHUDSettings/TeamType
			Default Value: 
		Parameter 1:
			Name: reservedEnemyColorId
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01365130
		Ram Offset 0x181366330
		Virtual Method Slot: 65535
