Type: ProjectM.UI.SocialMenu_MemberContextMenuEntry:
	Base Class: 
		GridSelectionEntry

	Interfaces:

	Field: Text
		Type: LocalizedText
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <OnClick>k__BackingField
		Type: System.Action
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _Button
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x80
		Has Default: False

	Method: get_OnClick:
		Accessibility: Public
		Return Type: System.Action
		File Offset 0x007E8060
		Ram Offset 0x1807e8c60
		Virtual Method Slot: 65535

	Method: set_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C41CC0
		Ram Offset 0x180c428c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action
			Default Value: 
	Method: get_Interactable:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C41C60
		Ram Offset 0x180c42860
		Virtual Method Slot: 65535

	Method: set_Interactable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C41C90
		Ram Offset 0x180c42890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C41B70
		Ram Offset 0x180c42770
		Virtual Method Slot: 65535

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C41BC0
		Ram Offset 0x180c427c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 1:
			Name: parent
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 2:
			Name: interactable
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: onClick
			Type: System.Action
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D6050
		Ram Offset 0x1805d6c50
		Virtual Method Slot: 65535
