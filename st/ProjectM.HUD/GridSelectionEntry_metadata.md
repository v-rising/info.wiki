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
		File Offset 0x0126E2F0
		Ram Offset 0x18126eef0
		Virtual Method Slot: 9

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0126E370
		Ram Offset 0x18126ef70
		Virtual Method Slot: 10

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnDrop:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0126E3E0
		Ram Offset 0x18126efe0
		Virtual Method Slot: 12

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnEndDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F162C0
		Ram Offset 0x180f16ec0
		Virtual Method Slot: 11

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerClick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0126E420
		Ram Offset 0x18126f020
		Virtual Method Slot: 7

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerDown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0126E4A0
		Ram Offset 0x18126f0a0
		Virtual Method Slot: 8

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerEnter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0126E520
		Ram Offset 0x18126f120
		Virtual Method Slot: 5

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerExit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0126E360
		Ram Offset 0x18126ef60
		Virtual Method Slot: 6

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnDisable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0126E360
		Ram Offset 0x18126ef60
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D8820
		Ram Offset 0x1805d9420
		Virtual Method Slot: 65535
