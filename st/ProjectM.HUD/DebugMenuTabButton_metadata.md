Type: ProjectM.UI.DebugMenuTabButton:
	Base Class: 
		StunShared.UI.UIEntry

	Interfaces:

	Field: TheButton
		Type: UnityEngine.UI.Button
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ButtonText
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x38
		Has Default: False

	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: OnDisable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01430150
		Ram Offset 0x181430d50
		Virtual Method Slot: 65535

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x014300F0
		Ram Offset 0x181430cf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buttonText
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: onButtonClick
			Type: UnityEngine.Events.UnityAction
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D8820
		Ram Offset 0x1805d9420
		Virtual Method Slot: 65535
