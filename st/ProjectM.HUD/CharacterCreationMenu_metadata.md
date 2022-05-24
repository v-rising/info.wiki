Type: ProjectM.UI.CharacterCreationMenu:
	Base Class: 
		ProjectM.UI.HUDMenu

	Interfaces:

	Nested Types:
		ProjectM.UI.CharacterCreationMenu/InitData

	Field: CharacterCreationScreen
		Type: ProjectM.UI.CharacterCreationScreen
		Offset in Defining Type: 0x70
		Has Default: False

	Field: FeaturesDropdown
		Type: TMPro.TMP_Dropdown
		Offset in Defining Type: 0x78
		Has Default: False

	Field: HairstyleDropdown
		Type: TMPro.TMP_Dropdown
		Offset in Defining Type: 0x80
		Has Default: False

	Field: FacialHairDropdown
		Type: TMPro.TMP_Dropdown
		Offset in Defining Type: 0x88
		Has Default: False

	Field: NameInputField
		Type: TMPro.TMP_InputField
		Offset in Defining Type: 0x90
		Has Default: False

	Field: BackButton
		Type: UnityEngine.UI.Button
		Offset in Defining Type: 0x98
		Has Default: False

	Field: CreateButton
		Type: UnityEngine.UI.Button
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: RotationSpeedDragFactor
		Type: System.Single
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: RotationSpeedDecreaseFactor
		Type: System.Single
		Offset in Defining Type: 0xAC
		Has Default: False

	Field: HideHUDElements
		Type: ProjectM.UI.HUDElementType
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: CharacterCreationScenePrefab
		Type: ProjectM.CustomizationBrowser
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _FeaturesList
		Type: System.Collections.Generic.List`1<System.String>
		Offset in Defining Type: 0xC0
		Has Default: False

	Method: InitalizeUI:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EDF7F0
		Ram Offset 0x180ee03f0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EDF8A0
		Ram Offset 0x180ee04a0
		Virtual Method Slot: 65535
