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
		File Offset 0x00C71E60
		Ram Offset 0x180c73060
		Virtual Method Slot: 65535

	Method: set_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C81A90
		Ram Offset 0x180c82c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action
			Default Value: 
	Method: get_Interactable:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0238BEB0
		Ram Offset 0x18238d0b0
		Virtual Method Slot: 65535

	Method: set_Interactable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0238BEE0
		Ram Offset 0x18238d0e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0238BDC0
		Ram Offset 0x18238cfc0
		Virtual Method Slot: 65535

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0238BE10
		Ram Offset 0x18238d010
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
		File Offset 0x01A5E540
		Ram Offset 0x181a5f740
		Virtual Method Slot: 65535
