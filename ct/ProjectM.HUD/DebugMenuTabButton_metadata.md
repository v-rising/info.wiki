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
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: OnDisable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA42E0
		Ram Offset 0x182da54e0
		Virtual Method Slot: 65535

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02DA4280
		Ram Offset 0x182da5480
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
		File Offset 0x01A60D10
		Ram Offset 0x181a61f10
		Virtual Method Slot: 65535
