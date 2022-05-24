Type: ProjectM.BloodOrbComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:

	Field: Tooltip
		Type: ProjectM.UI.BloodPoolTooltip
		Offset in Defining Type: 0x18
		Has Default: False

	Field: BloodFillImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x20
		Has Default: False

	Field: BloodFillAnimation
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x28
		Has Default: False

	Field: BloodQualityMaterials
		Type: System.Collections.Generic.List`1<ProjectM.BloodQualityMaterial>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: LKey_BloodHeader
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x38
		Has Default: False

	Field: LKey_BloodValue
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x48
		Has Default: False

	Field: LKey_BloodDesc
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x58
		Has Default: False

	Field: LKey_BloodWarning
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x68
		Has Default: False

	Field: LKey_VBlood
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x78
		Has Default: False

	Field: BloodQualityParent
		Type: ProjectM.BloodQualityParent
		Offset in Defining Type: 0x88
		Has Default: False

	Field: BloodOrbChangeSpeed
		Type: System.Single
		Offset in Defining Type: 0x98
		Has Default: False

	Field: BloodQuality
		Type: System.Single
		Offset in Defining Type: 0x9C
		Has Default: False

	Field: IsHovered
		Type: System.Boolean
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _Rect
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0xA8
		Has Default: False

	Method: get_Rect:
		Accessibility: Public
		Return Type: UnityEngine.RectTransform
		File Offset 0x00734880
		Ram Offset 0x180735480
		Virtual Method Slot: 65535

	Method: OnDisable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00734840
		Ram Offset 0x180735440
		Virtual Method Slot: 65535

	Method: OnPointerEnter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00734850
		Ram Offset 0x180735450
		Virtual Method Slot: 65535

	Method: OnPointerExit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00734840
		Ram Offset 0x180735440
		Virtual Method Slot: 65535

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x007345C0
		Ram Offset 0x1807351c0
		Virtual Method Slot: 65535

	Method: GetBloodQualityMaterial:
		Accessibility: Assembly
		Return Type: UnityEngine.Material
		File Offset 0x00734730
		Ram Offset 0x180735330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bloodQuality
			Type: System.Single
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00734860
		Ram Offset 0x180735460
		Virtual Method Slot: 65535
