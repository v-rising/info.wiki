Type: ProjectM.UI.ClockHUDParent:
	Base Class: 
		StunShared.UI.StunGUIBehaviour

	Interfaces:

	Field: TransitionTreshhold
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Icon_Night
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x30
		Has Default: False

	Field: IconColor_Night
		Type: UnityEngine.Color
		Offset in Defining Type: 0x38
		Has Default: False

	Field: IconColor_BloodMoon
		Type: UnityEngine.Color
		Offset in Defining Type: 0x48
		Has Default: False

	Field: TextColor_Night
		Type: UnityEngine.Color
		Offset in Defining Type: 0x58
		Has Default: False

	Field: TextColor_BloodMoon
		Type: UnityEngine.Color
		Offset in Defining Type: 0x68
		Has Default: False

	Field: TextColor_Day
		Type: UnityEngine.Color
		Offset in Defining Type: 0x78
		Has Default: False

	Field: DayStartIndex
		Type: System.Int32
		Offset in Defining Type: 0x88
		Has Default: False

	Field: ClockNumbers
		Type: System.Collections.Generic.List`1<LocalizedText>
		Offset in Defining Type: 0x90
		Has Default: False

	Field: ClockParent
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x98
		Has Default: False

	Field: MotionBinding
		Type: StunShared.UI.Motion2DBinding
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: FontMaterial_Normal
		Type: UnityEngine.Material
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: FontMaterial_HighlightDay
		Type: UnityEngine.Material
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: CastleStatusParent
		Type: StunShared.UI.Motion2DInOut
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: CastleStatusText
		Type: LocalizedText
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: FontMaterial_HighlightNight
		Type: UnityEngine.Material
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: FontMaterial_HighlightBloodMoon
		Type: UnityEngine.Material
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: LKey_CastleSiege
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: LKey_Decay
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: LKey_Attacked
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: LKey_LowEssence
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x108
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CB0660
		Ram Offset 0x181cb1860
		Virtual Method Slot: 65535
