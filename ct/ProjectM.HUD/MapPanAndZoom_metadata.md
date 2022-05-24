Type: ProjectM.UI.MapPanAndZoom:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		UnityEngine.EventSystems.IDragHandler
		UnityEngine.EventSystems.IEventSystemHandler
		UnityEngine.EventSystems.IScrollHandler
		UnityEngine.EventSystems.IPointerClickHandler
		UnityEngine.EventSystems.IBeginDragHandler
		UnityEngine.EventSystems.IEndDragHandler

	Field: OnBeginDrag
		Type: System.Action`1<UnityEngine.EventSystems.PointerEventData>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: OnDrag
		Type: System.Action`1<UnityEngine.EventSystems.PointerEventData>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: OnEndDrag
		Type: System.Action`1<UnityEngine.EventSystems.PointerEventData>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: OnScroll
		Type: System.Action`1<UnityEngine.EventSystems.PointerEventData>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: OnClick
		Type: System.Action`1<UnityEngine.EventSystems.PointerEventData>
		Offset in Defining Type: 0x38
		Has Default: False

	Method: UnityEngine.EventSystems.IBeginDragHandler.OnBeginDrag:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02859270
		Ram Offset 0x18285a470
		Virtual Method Slot: 7

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: UnityEngine.EventSystems.IDragHandler.OnDrag:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x028593B0
		Ram Offset 0x18285a5b0
		Virtual Method Slot: 4

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: UnityEngine.EventSystems.IEndDragHandler.OnEndDrag:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x028594F0
		Ram Offset 0x18285a6f0
		Virtual Method Slot: 8

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: UnityEngine.EventSystems.IScrollHandler.OnScroll:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02859770
		Ram Offset 0x18285a970
		Virtual Method Slot: 5

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: UnityEngine.EventSystems.IPointerClickHandler.OnPointerClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02859630
		Ram Offset 0x18285a830
		Virtual Method Slot: 6

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
