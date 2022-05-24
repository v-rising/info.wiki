Type: BuffBarEntry:
	Base Class: 
		GridSelectionEntry

	Interfaces:

	Nested Types:
		BuffBarEntry/Data

	Field: LKey_Hours
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x70
		Has Default: False

	Field: LKey_Minutes
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x80
		Has Default: False

	Field: Stacks
		Type: LocalizedText
		Offset in Defining Type: 0x90
		Has Default: False

	Field: TimeKeys
		Type: ProjectM.UI.LocalizationTimeKeys
		Offset in Defining Type: 0x98
		Has Default: False

	Field: TimeLeftBuilder
		Type: ProjectM.UI.LocalizedTimeBuilder
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: TimeLeft
		Type: LocalizedText
		Offset in Defining Type: 0x170
		Has Default: False

	Field: Background
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x178
		Has Default: False

	Field: Icon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x180
		Has Default: False

	Field: Progress
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x188
		Has Default: False

	Field: PrefabGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x190
		Has Default: False

	Field: Entity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x194
		Has Default: False

	Field: Color_Buff
		Type: UnityEngine.Color
		Offset in Defining Type: 0x19C
		Has Default: False

	Field: Color_Debuff
		Type: UnityEngine.Color
		Offset in Defining Type: 0x1AC
		Has Default: False

	Method: RefreshData:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00736700
		Ram Offset 0x180737300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: BuffBarEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: BuffBarEntry/Data
			Default Value: 
		Parameter 2:
			Name: parent
			Type: ProjectM.UI.GridSelectionGroup`2<BuffBarEntry, BuffBarEntry/Data>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D6050
		Ram Offset 0x1805d6c50
		Virtual Method Slot: 65535
