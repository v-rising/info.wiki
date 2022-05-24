Type: ProjectM.UI.BiteParent:
	Base Class: 
		StunShared.UI.StunGUIBehaviour

	Interfaces:

	Field: Tooltip
		Type: ProjectM.UI.FakeTooltip
		Offset in Defining Type: 0x28
		Has Default: False

	Field: MotionInOut
		Type: StunShared.UI.Motion2DInOut
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Feed
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Bite_Active
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x40
		Has Default: False

	Field: Bite_Inactive
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x48
		Has Default: False

	Field: Icon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x50
		Has Default: False

	Field: CooldownText
		Type: LocalizedText
		Offset in Defining Type: 0x58
		Has Default: False

	Field: Keybind
		Type: LocalizedText
		Offset in Defining Type: 0x60
		Has Default: False

	Field: TimeKeys
		Type: ProjectM.UI.LocalizationTimeKeys
		Offset in Defining Type: 0x68
		Has Default: False

	Field: CooldownTimeBuilder
		Type: ProjectM.UI.LocalizedTimeBuilder
		Offset in Defining Type: 0x70
		Has Default: False

	Field: LKey_BiteHeader
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x140
		Has Default: False

	Field: LKey_Ability
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x150
		Has Default: False

	Field: LKey_BiteText
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x160
		Has Default: False

	Field: LKey_BiteSubText
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x170
		Has Default: False

	Field: IsHovered
		Type: System.Boolean
		Offset in Defining Type: 0x180
		Has Default: False

	Field: _IconRect
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x188
		Has Default: False

	Method: get_IconRect:
		Accessibility: Public
		Return Type: UnityEngine.RectTransform
		File Offset 0x0072EE40
		Ram Offset 0x18072fa40
		Virtual Method Slot: 65535

	Method: OnPointerEnter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE10
		Ram Offset 0x18072fa10
		Virtual Method Slot: 65535

	Method: OnPointerExit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE20
		Ram Offset 0x18072fa20
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
