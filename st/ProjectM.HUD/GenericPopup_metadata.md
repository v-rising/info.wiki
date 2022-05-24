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
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 5

	Method: OnShow:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 6

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0126E150
		Ram Offset 0x18126ed50
		Virtual Method Slot: 65535

	Method: HandleConfirmClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0126E260
		Ram Offset 0x18126ee60
		Virtual Method Slot: 65535

	Method: Show:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0126E2A0
		Ram Offset 0x18126eea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: confirmAction
			Type: System.Action
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535

	Method: <Awake>b__5_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00733650
		Ram Offset 0x180734250
		Virtual Method Slot: 65535
