Type: ProjectM.UI.LinkButton:
	Base Class: 
		StunShared.UI.UIEntry

	Interfaces:

	Field: Button
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Icon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x38
		Has Default: False

	Field: TooltipOffset
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _LinkData
		Type: ProjectM.UI.LinkData
		Offset in Defining Type: 0x50
		Has Default: False

	Method: SetData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049E5560
		Ram Offset 0x1849e6160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: linkData
			Type: ProjectM.UI.LinkData
			Default Value: 
	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049E5400
		Ram Offset 0x1849e6000
		Virtual Method Slot: 65535

	Method: OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049E54C0
		Ram Offset 0x1849e60c0
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049E55B0
		Ram Offset 0x1849e61b0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D8820
		Ram Offset 0x1805d9420
		Virtual Method Slot: 65535
