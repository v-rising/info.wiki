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
		File Offset 0x02ABE210
		Ram Offset 0x182abf410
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
		File Offset 0x02ABE170
		Ram Offset 0x182abf370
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
		File Offset 0x02ABE310
		Ram Offset 0x182abf510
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
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
