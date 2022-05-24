Type: ProjectM.UI.RefinementstationMenu:
	Base Class: 
		ProjectM.UI.HUDMenu

	Interfaces:

	Nested Types:
		ProjectM.UI.RefinementstationMenu/InitData

	Field: InventorySubMenu
		Type: ProjectM.UI.InventorySubMenu
		Offset in Defining Type: 0x70
		Has Default: False

	Field: RefinementstationSubMenu
		Type: ProjectM.UI.RefinementstationSubMenu
		Offset in Defining Type: 0x78
		Has Default: False

	Field: SubMenusParent
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x80
		Has Default: False

	Field: ActivateKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x88
		Has Default: False

	Field: DeactivateKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x98
		Has Default: False

	Field: LocalizationKeys
		Type: ProjectM.UI.InventoryLocalizationKeys
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: HideHUDElements
		Type: ProjectM.UI.HUDElementType
		Offset in Defining Type: 0xB0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A60D10
		Ram Offset 0x181a61f10
		Virtual Method Slot: 65535
