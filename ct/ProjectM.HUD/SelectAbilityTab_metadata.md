Type: ProjectM.UI.SelectAbilityTab:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Nested Types:
		ProjectM.UI.SelectAbilityTab/<>c__DisplayClass33_0
		ProjectM.UI.SelectAbilityTab/<>c__DisplayClass34_0

	Field: BasicVBloodAbilityEntryPrefab
		Type: ProjectM.UI.VBloodAbilityEntry
		Offset in Defining Type: 0x18
		Has Default: False

	Field: TravelVBloodAbilityEntryPrefab
		Type: ProjectM.UI.VBloodAbilityEntry
		Offset in Defining Type: 0x20
		Has Default: False

	Field: UltimateVBloodAbilityEntryPrefab
		Type: ProjectM.UI.VBloodAbilityEntry
		Offset in Defining Type: 0x28
		Has Default: False

	Field: UnknownVBloodAbilityIcon
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x30
		Has Default: False

	Field: UpperBasicVBloodAbilityParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x38
		Has Default: False

	Field: UpperBasicVBloodAbilityEntryGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.VBloodAbilityEntry,ProjectM.UI.VBloodAbilityEntry/Data>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: LowerBasicVBloodAbilityParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x48
		Has Default: False

	Field: LowerBasicVBloodAbilityEntryGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.VBloodAbilityEntry,ProjectM.UI.VBloodAbilityEntry/Data>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: TravelVBloodAbilityParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x58
		Has Default: False

	Field: TravelVBloodAbilityEntryGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.VBloodAbilityEntry,ProjectM.UI.VBloodAbilityEntry/Data>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: UltimateVBloodAbilityParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x68
		Has Default: False

	Field: UltimateVBloodAbilityEntryGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.VBloodAbilityEntry,ProjectM.UI.VBloodAbilityEntry/Data>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: SelectedBasicVBloodAbilityEntry
		Type: ProjectM.UI.VBloodAbilityEntry
		Offset in Defining Type: 0x78
		Has Default: False

	Field: SelectedTravelVBloodAbilityEntry
		Type: ProjectM.UI.VBloodAbilityEntry
		Offset in Defining Type: 0x80
		Has Default: False

	Field: SelectedUltimateVBloodAbilityEntry
		Type: ProjectM.UI.VBloodAbilityEntry
		Offset in Defining Type: 0x88
		Has Default: False

	Field: SelectedVBloodAbilityEntries
		Type: System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry>
		Offset in Defining Type: 0x90
		Has Default: False

	Field: SelectedAbilityHeader
		Type: LocalizedText
		Offset in Defining Type: 0x98
		Has Default: False

	Field: SelectedAbilitySubHeader
		Type: LocalizedText
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: SelectedAbilityDescription
		Type: LocalizedText
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: CantSelectAbilitiesText
		Type: LocalizedText
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: VampirePvPBuff
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: ClickToSelectAbilityHeader
		Type: LocalizedText
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: EmptyAbilitySlotKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: BasicAbilityKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: TravelAbilityKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: UltimateAbilityKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: SelectedAbility
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x108
		Has Default: False

	Field: SelectedActiveAbilityIndex
		Type: System.Int32
		Offset in Defining Type: 0x10C
		Has Default: False

	Field: HoveredAbility
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x110
		Has Default: False

	Field: UnknownVBloodAbilityHeader
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x114
		Has Default: False

	Field: UnknownVBloodAbilityDescription
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x124
		Has Default: False

	Field: BackgroundImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x138
		Has Default: False

	Field: OnEntrySelection
		Type: System.Action`2<System.Int32,ProjectM.PrefabGUID>
		Offset in Defining Type: 0x140
		Has Default: False

	Method: InitializeUI:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x030AF150
		Ram Offset 0x1830b0350
		Virtual Method Slot: 65535

	Method: SetupAbilityEntries:
		Accessibility: Private
		Return Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.VBloodAbilityEntry, ProjectM.UI.VBloodAbilityEntry/Data>
		File Offset 0x030AF3D0
		Ram Offset 0x1830b05d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefab
			Type: ProjectM.UI.VBloodAbilityEntry
			Default Value: 
		Parameter 1:
			Name: parent
			Type: UnityEngine.UI.GridLayoutGroup
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x030AF650
		Ram Offset 0x1830b0850
		Virtual Method Slot: 65535
