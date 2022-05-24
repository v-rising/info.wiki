Type: ProjectM.UI.GenericPopup:
	Base Class: 
		StunShared.UI.StunGUIBehaviour

	Interfaces:

	Field: ConfirmButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x28
		Has Default: False

	Field: CancelButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ConfirmAction
		Type: System.Action
		Offset in Defining Type: 0x38
		Has Default: False

	Method: OnAwake:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 5

	Method: OnShow:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 6

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02B8E610
		Ram Offset 0x182b8f810
		Virtual Method Slot: 65535

	Method: HandleConfirmClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02B8E720
		Ram Offset 0x182b8f920
		Virtual Method Slot: 65535

	Method: Show:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B8E760
		Ram Offset 0x182b8f960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: confirmAction
			Type: System.Action
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CB0660
		Ram Offset 0x181cb1860
		Virtual Method Slot: 65535

	Method: <Awake>b__5_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CB4E70
		Ram Offset 0x181cb6070
		Virtual Method Slot: 65535
