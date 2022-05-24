Type: ProjectM.UI.Options_Control_Dropdown:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Field: Name
		Type: LocalizedText
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Dropdown
		Type: TMPro.TMP_Dropdown
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B5E9D0
		Ram Offset 0x184b5f5d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 
		Parameter 2:
			Name: initialValue
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: onValueChanged
			Type: UnityEngine.Events.UnityAction`1<System.Int32>
			Default Value: 
	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B5E930
		Ram Offset 0x184b5f530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.Collections.Generic.List`1<System.Tuple`2<System.Guid, System.String>>
			Default Value: 
		Parameter 2:
			Name: initialValue
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: onValueChanged
			Type: UnityEngine.Events.UnityAction`1<System.Int32>
			Default Value: 
	Method: SetOptions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B5EAD0
		Ram Offset 0x184b5f6d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 
		Parameter 1:
			Name: initialValue
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D5830
		Ram Offset 0x1805d6430
		Virtual Method Slot: 65535
