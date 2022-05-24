Type: ProjectM.UI.Focusable:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.UI.Focusable/Direction

	Field: OnLeftFocusable
		Type: ProjectM.UI.Focusable
		Offset in Defining Type: 0x10
		Has Default: False

	Field: OnRightFocusable
		Type: ProjectM.UI.Focusable
		Offset in Defining Type: 0x18
		Has Default: False

	Field: OnUpFocusable
		Type: ProjectM.UI.Focusable
		Offset in Defining Type: 0x20
		Has Default: False

	Field: OnDownFocusable
		Type: ProjectM.UI.Focusable
		Offset in Defining Type: 0x28
		Has Default: False

	Field: HasFocus
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Method: SetFocused:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B88770
		Ram Offset 0x182b89970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: focus
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: direction
			Type: ProjectM.UI.Focusable/Direction
			Default Value: 0
	Method: OnFocused:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 4

		Parameter 0:
			Name: direction
			Type: ProjectM.UI.Focusable/Direction
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
