Type: SCTText:
	Base Class: 
		StunShared.UI.UIEntry

	Interfaces:
		StunShared.UI.IInitializeableUI

	Field: Text
		Type: TMPro.TextMeshProUGUI
		Offset in Defining Type: 0x30
		Has Default: False

	Field: RectText
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x38
		Has Default: False

	Field: RectMain
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _ValueLocalizedString
		Type: StunLocalization.LocalizedString
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _ValueKeyValue
		Type: StunLocalization.LocalizedKeyValue
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _SourceTypeKeyValue
		Type: StunLocalization.LocalizedKeyValue
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: BloodTypeChange
		Type: ProjectM.UI.SCT_Type
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: _Initialized
		Type: System.Boolean
		Offset in Defining Type: 0xF8
		Has Default: False

	Method: InitializeUI:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02749AE0
		Ram Offset 0x18274ace0
		Virtual Method Slot: 4

	Method: RefreshData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02749C10
		Ram Offset 0x18274ae10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: ProjectM.UI.SCT_Type
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.ScrollingCombatTextParentMapper/EntryData
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A60D10
		Ram Offset 0x181a61f10
		Virtual Method Slot: 65535
