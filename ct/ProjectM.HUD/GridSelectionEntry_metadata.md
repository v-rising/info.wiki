Type: GridSelectionEntry:
	Base Class: 
		StunShared.UI.UIEntry

	Interfaces:
		UnityEngine.EventSystems.IPointerEnterHandler
		UnityEngine.EventSystems.IEventSystemHandler
		UnityEngine.EventSystems.IPointerExitHandler
		UnityEngine.EventSystems.IPointerClickHandler
		UnityEngine.EventSystems.IPointerDownHandler
		UnityEngine.EventSystems.IBeginDragHandler
		UnityEngine.EventSystems.IDragHandler
		UnityEngine.EventSystems.IEndDragHandler
		UnityEngine.EventSystems.IDropHandler

	Field: SelectOnMouseDown
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Field: IsHovered
		Type: System.Boolean
		Offset in Defining Type: 0x31
		Has Default: False

	Field: IsDisabled
		Type: System.Boolean
		Offset in Defining Type: 0x32
		Has Default: False

	Field: OnRightClicked
		Type: System.Action
		Offset in Defining Type: 0x38
		Has Default: False

	Field: OnMiddleClicked
		Type: System.Action
		Offset in Defining Type: 0x40
		Has Default: False

	Field: OnLeftClicked
		Type: System.Action
		Offset in Defining Type: 0x48
		Has Default: False

	Field: OnBeginDragAction
		Type: System.Action`1<UnityEngine.EventSystems.PointerEventData>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: OnDragAction
		Type: System.Action`1<UnityEngine.EventSystems.PointerEventData>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: OnDropAction
		Type: System.Action
		Offset in Defining Type: 0x60
		Has Default: False

	Field: OnEndDragAction
		Type: System.Action
		Offset in Defining Type: 0x68
		Has Default: False

	Method: OnBeginDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B8E7B0
		Ram Offset 0x182b8f9b0
		Virtual Method Slot: 9

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B8E830
		Ram Offset 0x182b8fa30
		Virtual Method Slot: 10

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnDrop:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B8E8A0
		Ram Offset 0x182b8faa0
		Virtual Method Slot: 12

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnEndDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0273D080
		Ram Offset 0x18273e280
		Virtual Method Slot: 11

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerClick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B8E8E0
		Ram Offset 0x182b8fae0
		Virtual Method Slot: 7

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerDown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B8E960
		Ram Offset 0x182b8fb60
		Virtual Method Slot: 8

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerEnter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B8E9E0
		Ram Offset 0x182b8fbe0
		Virtual Method Slot: 5

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerExit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B8E820
		Ram Offset 0x182b8fa20
		Virtual Method Slot: 6

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnDisable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02B8E820
		Ram Offset 0x182b8fa20
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A60D10
		Ram Offset 0x181a61f10
		Virtual Method Slot: 65535
