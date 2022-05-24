Type: ProjectM.UI.CharacterCreationScreen:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		StunShared.UI.IInitializeableUI

	Field: GenderImages
		Type: ProjectM.SelectableSpriteCollection
		Offset in Defining Type: 0x18
		Has Default: False

	Field: CustomizationSettings
		Type: ProjectM.CharacterCustomizationSettings
		Offset in Defining Type: 0x20
		Has Default: False

	Field: RandomLocalizationKeys
		Type: RandomLocalizationKeys
		Offset in Defining Type: 0x28
		Has Default: False

	Field: RandomMaleNames
		Type: UnityEngine.TextAsset
		Offset in Defining Type: 0x30
		Has Default: False

	Field: RandomFemaleNames
		Type: UnityEngine.TextAsset
		Offset in Defining Type: 0x38
		Has Default: False

	Field: FaceLeftButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x40
		Has Default: False

	Field: FaceRightButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x48
		Has Default: False

	Field: HairLeftButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x50
		Has Default: False

	Field: HairRightButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x58
		Has Default: False

	Field: FeaturesLeftButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x60
		Has Default: False

	Field: FeaturesRightButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x68
		Has Default: False

	Field: AccessoriesLeftButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x70
		Has Default: False

	Field: AccessoriesRightButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x78
		Has Default: False

	Field: RandomizeButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x80
		Has Default: False

	Field: CreateButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x88
		Has Default: False

	Field: BackButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x90
		Has Default: False

	Field: DoneButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x98
		Has Default: False

	Field: CancelButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: BodyTypeLockInToggle
		Type: UnityEngine.UI.Toggle
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: SkintoneLockInToggle
		Type: UnityEngine.UI.Toggle
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: FaceLockInToggle
		Type: UnityEngine.UI.Toggle
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: EyeColorLockInToggle
		Type: UnityEngine.UI.Toggle
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: HairLockInToggle
		Type: UnityEngine.UI.Toggle
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: HairColorLockInToggle
		Type: UnityEngine.UI.Toggle
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: FeaturesLockInToggle
		Type: UnityEngine.UI.Toggle
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: AccessiroesLockInToggle
		Type: UnityEngine.UI.Toggle
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: NameRect
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: FaceIndexText
		Type: LocalizedText
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: HairIndexText
		Type: LocalizedText
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: FeatureIndexText
		Type: LocalizedText
		Offset in Defining Type: 0x100
		Has Default: False

	Field: AccessoryIndexText
		Type: LocalizedText
		Offset in Defining Type: 0x108
		Has Default: False

	Field: NameInputField
		Type: TMPro.TMP_InputField
		Offset in Defining Type: 0x110
		Has Default: False

	Field: NameResultText
		Type: LocalizedText
		Offset in Defining Type: 0x118
		Has Default: False

	Field: RandomNameButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x120
		Has Default: False

	Field: GenderEntryPrefab
		Type: ProjectM.UI.ImageGridSelectionEntry
		Offset in Defining Type: 0x128
		Has Default: False

	Field: ColorEntryPrefab
		Type: ProjectM.UI.ColorGridSelectionEntry
		Offset in Defining Type: 0x130
		Has Default: False

	Field: NewColorEntryPrefab
		Type: ProjectM.UI.ColorGridSelectionEntry
		Offset in Defining Type: 0x138
		Has Default: False

	Field: GenderEntriesParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x140
		Has Default: False

	Field: SkintoneColorEntriesParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x148
		Has Default: False

	Field: EyeColorEntriesParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x150
		Has Default: False

	Field: HairColorEntriesParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x158
		Has Default: False

	Field: DragSpin
		Type: ProjectM.UI.MapPanAndZoom
		Offset in Defining Type: 0x160
		Has Default: False

	Field: _ResponsePopup
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x168
		Has Default: False

	Field: ResponseText
		Type: LocalizedText
		Offset in Defining Type: 0x170
		Has Default: False

	Field: ResponseOkButton
		Type: UnityEngine.UI.Button
		Offset in Defining Type: 0x178
		Has Default: False

	Field: ValueKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x180
		Has Default: False

	Field: LK_NameInvalid
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x190
		Has Default: False

	Field: LK_NameTaken
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1A0
		Has Default: False

	Field: LK_Unknown
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1B0
		Has Default: False

	Field: LK_DoneButton_Create
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1C0
		Has Default: False

	Field: LK_DoneButton_Modify
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1D0
		Has Default: False

	Field: GenderImageSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ImageGridSelectionEntry,ProjectM.UI.ImageGridSelectionEntry/Data>
		Offset in Defining Type: 0x1E0
		Has Default: False

	Field: SkintoneColorSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data>
		Offset in Defining Type: 0x1E8
		Has Default: False

	Field: EyeColorSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data>
		Offset in Defining Type: 0x1F0
		Has Default: False

	Field: HairColorSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data>
		Offset in Defining Type: 0x1F8
		Has Default: False

	Method: InitializeUI:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02709C10
		Ram Offset 0x18270ae10
		Virtual Method Slot: 4

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02709B70
		Ram Offset 0x18270ad70
		Virtual Method Slot: 65535

	Method: ShowResponse:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02709F30
		Ram Offset 0x18270b130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: failureReason
			Type: ProjectM.CreateCharacterFailureReason
			Default Value: 
	Method: ShowResponse:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02709FE0
		Ram Offset 0x18270b1e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: ProjectM.RegisterCharacterNameResult
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535

	Method: <InitializeUI>b__55_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0270A090
		Ram Offset 0x18270b290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.ImageGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.ImageGridSelectionEntry/Data
			Default Value: 
	Method: <InitializeUI>b__55_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0270A100
		Ram Offset 0x18270b300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.ColorGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.ColorGridSelectionEntry/Data
			Default Value: 
	Method: <InitializeUI>b__55_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0270A170
		Ram Offset 0x18270b370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.ColorGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.ColorGridSelectionEntry/Data
			Default Value: 
	Method: <InitializeUI>b__55_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0270A1E0
		Ram Offset 0x18270b3e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.ColorGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.ColorGridSelectionEntry/Data
			Default Value: 