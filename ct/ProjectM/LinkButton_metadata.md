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
		File Offset 0x024453F0
		Ram Offset 0x1824465f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: linkData
			Type: ProjectM.UI.LinkData
			Default Value: 
	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02445290
		Ram Offset 0x182446490
		Virtual Method Slot: 65535

	Method: OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02445350
		Ram Offset 0x182446550
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02445440
		Ram Offset 0x182446640
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A60D10
		Ram Offset 0x181a61f10
		Virtual Method Slot: 65535
