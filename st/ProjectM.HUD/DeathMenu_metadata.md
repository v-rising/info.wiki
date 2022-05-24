Type: ProjectM.UI.DeathMenu:
	Base Class: 
		ProjectM.UI.HUDMenu

	Interfaces:
		StunShared.UI.IInitializeableUI

	Field: Root
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x70
		Has Default: False

	Field: Motion
		Type: StunShared.UI.Motion2DInOut
		Offset in Defining Type: 0x78
		Has Default: False

	Field: Image_RespawnProgress
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x80
		Has Default: False

	Field: Image_ForceRespawnProgress
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x88
		Has Default: False

	Field: Header
		Type: LocalizedText
		Offset in Defining Type: 0x90
		Has Default: False

	Field: SubHeader
		Type: LocalizedText
		Offset in Defining Type: 0x98
		Has Default: False

	Field: DurabilityLossInfoText
		Type: LocalizedText
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: RespawnTimer
		Type: LocalizedText
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: CanRespawn
		Type: LocalizedText
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: SpawnSelectionPopupNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: SelectSpawnPointText
		Type: LocalizedText
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: SelectionEntryPrefab
		Type: SpawnPointSelectionEntry
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: SelectionEntryRoot
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: LKey_SourceDeathTime
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: LKey_DurabilityLossKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: LKey_TimeValueKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: LKey_PressButtonToSpawnKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x108
		Has Default: False

	Field: HideHUDElements
		Type: ProjectM.UI.HUDElementType
		Offset in Defining Type: 0x118
		Has Default: False

	Field: _ButtonCache
		Type: StunShared.UI.UI_Cache`1<SpawnPointSelectionEntry>
		Offset in Defining Type: 0x120
		Has Default: False

	Method: get_ButtonCache:
		Accessibility: Public
		Return Type: StunShared.UI.UI_Cache`1<SpawnPointSelectionEntry>
		File Offset 0x007E7F90
		Ram Offset 0x1807e8b90
		Virtual Method Slot: 65535

	Method: StunShared.UI.IInitializeableUI.InitializeUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01424250
		Ram Offset 0x181424e50
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D8820
		Ram Offset 0x1805d9420
		Virtual Method Slot: 65535
