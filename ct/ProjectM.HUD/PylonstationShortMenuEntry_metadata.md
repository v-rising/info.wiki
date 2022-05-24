Type: ProjectM.UI.PylonstationShortMenuEntry:
	Base Class: 
		StunShared.UI.UIEntry

	Interfaces:
		StunShared.UI.IInitializeableUI
		UnityEngine.EventSystems.IPointerEnterHandler
		UnityEngine.EventSystems.IEventSystemHandler
		UnityEngine.EventSystems.IPointerExitHandler

	Nested Types:
		ProjectM.UI.PylonstationShortMenuEntry/Data

	Field: Icon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Amount
		Type: LocalizedText
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _Hover
		Type: System.Boolean
		Offset in Defining Type: 0x40
		Has Default: False

	Method: OnPointerEnter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0278AC90
		Ram Offset 0x18278be90
		Virtual Method Slot: 5

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerExit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0278ACA0
		Ram Offset 0x18278bea0
		Virtual Method Slot: 6

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: IsHovered:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00D8EA50
		Ram Offset 0x180d8fc50
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A60D10
		Ram Offset 0x181a61f10
		Virtual Method Slot: 65535
