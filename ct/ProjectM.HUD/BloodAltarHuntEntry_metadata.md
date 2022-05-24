Type: BloodAltarHuntEntry:
	Base Class: 
		GridSelectionEntry

	Interfaces:

	Nested Types:
		BloodAltarHuntEntry/Data

	Field: Background
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x70
		Has Default: False

	Field: Selected
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x78
		Has Default: False

	Field: Icon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x80
		Has Default: False

	Field: Name
		Type: LocalizedText
		Offset in Defining Type: 0x88
		Has Default: False

	Field: Level
		Type: LocalizedText
		Offset in Defining Type: 0x90
		Has Default: False

	Field: Parent_Known
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x98
		Has Default: False

	Field: Parent_Unknown
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: Highlighted
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: Tracking
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: Claimable
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: Hunted
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: EntryId
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: UpdatedData
		Type: BloodAltarHuntEntry/Data
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: LKey_None
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x100
		Has Default: False

	Field: LKey_Tracked
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x110
		Has Default: False

	Field: LKey_Shareable
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x120
		Has Default: False

	Field: LKey_Claimable
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x130
		Has Default: False

	Field: Sprite_Normal
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x140
		Has Default: False

	Field: Sprite_Tracked
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x148
		Has Default: False

	Field: Sprite_Shareable
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x150
		Has Default: False

	Field: Sprite_Claimable
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x158
		Has Default: False

	Field: Sprite_Unlocked
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x160
		Has Default: False

	Method: RefreshData:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01CB07E0
		Ram Offset 0x181cb19e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: BloodAltarHuntEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: BloodAltarHuntEntry/Data
			Default Value: 
		Parameter 2:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
		Parameter 3:
			Name: parent
			Type: ProjectM.UI.GridSelectionGroup`2<BloodAltarHuntEntry, BloodAltarHuntEntry/Data>
			Default Value: 
		Parameter 4:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
	Method: GetBackgroundSprite:
		Accessibility: Private
		Return Type: UnityEngine.Sprite
		File Offset 0x01CB0760
		Ram Offset 0x181cb1960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: BloodAltarHuntEntry
			Default Value: 
		Parameter 1:
			Name: huntStatus
			Type: HuntStatus
			Default Value: 
	Method: ShouldHighlight:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01CB0B70
		Ram Offset 0x181cb1d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: BloodAltarHuntEntry
			Default Value: 
		Parameter 1:
			Name: huntStatus
			Type: HuntStatus
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5E540
		Ram Offset 0x181a5f740
		Virtual Method Slot: 65535
