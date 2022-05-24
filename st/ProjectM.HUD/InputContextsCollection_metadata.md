Type: ProjectM.UI.InputContextsCollection:
	Base Class: 
		StunShared.UI.StunGUIBehaviour

	Interfaces:

	Field: EntryGroup
		Type: StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: EntryErrorGroup
		Type: StunShared.UI.EntryGroup`2<ErrorContextEntry,ErrorContextEntry/Data>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: InputContextEntryPrefab
		Type: InputContextEntry
		Offset in Defining Type: 0x38
		Has Default: False

	Field: ErrorContextEntryPrefab
		Type: ErrorContextEntry
		Offset in Defining Type: 0x40
		Has Default: False

	Field: ContextsParent
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x48
		Has Default: False

	Field: ErrorContextsParent
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x50
		Has Default: False

	Method: AddActionToCache:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CBAAF0
		Ram Offset 0x180cbb6f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: flag
			Type: ProjectM.InputFlag
			Default Value: 
		Parameter 1:
			Name: actionKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 2:
			Name: entries
			Type: System.Collections.Generic.List`1<InputContextEntry/Data>
			Default Value: 
		Parameter 3:
			Name: color
			Type: System.Nullable`1<UnityEngine.Color>
			Default Value: 
		Parameter 4:
			Name: value
			Type: System.Nullable`1<System.Single>
			Default Value: 
	Method: AddErrorToCach:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CBAC80
		Ram Offset 0x180cbb880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: errorText
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: entries
			Type: System.Collections.Generic.List`1<ErrorContextEntry/Data>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
