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
		File Offset 0x00F8E300
		Ram Offset 0x180f8ef00
		Virtual Method Slot: 5

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerExit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F8E310
		Ram Offset 0x180f8ef10
		Virtual Method Slot: 6

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: IsHovered:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00F8E2F0
		Ram Offset 0x180f8eef0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D8820
		Ram Offset 0x1805d9420
		Virtual Method Slot: 65535
