Type: ProjectM.UI.InteractHUDParent:
	Base Class: 
		StunShared.UI.StunGUIBehaviour

	Interfaces:

	Field: InteractBackgroundImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x28
		Has Default: False

	Field: InteractFillImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x30
		Has Default: False

	Field: InteractKeyText
		Type: LocalizedText
		Offset in Defining Type: 0x38
		Has Default: False

	Field: InteractKeyImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x40
		Has Default: False

	Field: InteractNameText
		Type: LocalizedText
		Offset in Defining Type: 0x48
		Has Default: False

	Field: FeedPrefab
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x50
		Has Default: False

	Field: LKey_Container
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x58
		Has Default: False

	Field: ZoomSettings
		Type: ProjectM.UI.CharacterHUDSettings
		Offset in Defining Type: 0x68
		Has Default: False

	Field: RootCanvasGroup
		Type: UnityEngine.CanvasGroup
		Offset in Defining Type: 0x70
		Has Default: False

	Field: LKey_VBlood
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x78
		Has Default: False

	Field: LKey_VBloodItemName
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x88
		Has Default: False

	Field: ItemLevelRaritySettings
		Type: ProjectM.UI.ItemLevelRaritySettings
		Offset in Defining Type: 0x98
		Has Default: False

	Method: ToggleAvailable:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00CBAD90
		Ram Offset 0x180cbb990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: available
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: itemLevel
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: isRelic
			Type: System.Boolean
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
