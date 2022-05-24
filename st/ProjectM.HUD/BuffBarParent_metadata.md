Type: ProjectM.UI.BuffBarParent:
	Base Class: 
		StunShared.UI.StunGUIBehaviour

	Interfaces:
		StunShared.UI.IInitializeableUI

	Field: BuffsSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<BuffBarEntry,BuffBarEntry/Data>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: DebuffsSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<BuffBarEntry,BuffBarEntry/Data>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: BuffPrefab
		Type: BuffBarEntry
		Offset in Defining Type: 0x38
		Has Default: False

	Field: BuffParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x40
		Has Default: False

	Field: DebuffParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x48
		Has Default: False

	Field: LKey_Buff
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x50
		Has Default: False

	Field: LKey_Debuff
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x60
		Has Default: False

	Method: StunShared.UI.IInitializeableUI.InitializeUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00737250
		Ram Offset 0x180737e50
		Virtual Method Slot: 4

	Method: UpdateBuffBar:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00737460
		Ram Offset 0x180738060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffs
			Type: System.Collections.Generic.List`1<BuffBarEntry/Data>
			Default Value: 
		Parameter 1:
			Name: debuffs
			Type: System.Collections.Generic.List`1<BuffBarEntry/Data>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535

	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__7_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x007373E0
		Ram Offset 0x180737fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: BuffBarEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: BuffBarEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__7_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00737420
		Ram Offset 0x180738020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: BuffBarEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: BuffBarEntry/Data
			Default Value: 