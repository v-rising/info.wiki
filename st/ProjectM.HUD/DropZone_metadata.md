Type: ProjectM.UI.DropZone:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		UnityEngine.EventSystems.IPointerEnterHandler
		UnityEngine.EventSystems.IEventSystemHandler
		UnityEngine.EventSystems.IPointerExitHandler
		UnityEngine.EventSystems.IBeginDragHandler
		UnityEngine.EventSystems.IDragHandler
		UnityEngine.EventSystems.IEndDragHandler
		UnityEngine.EventSystems.IDropHandler

	Field: Background
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x18
		Has Default: False

	Field: HoverColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0x20
		Has Default: False

	Field: LerpTime
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _DefaultColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0x34
		Has Default: False

	Field: _StartTime
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Field: _Active
		Type: System.Boolean
		Offset in Defining Type: 0x48
		Has Default: False

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0125D5C0
		Ram Offset 0x18125e1c0
		Virtual Method Slot: 65535

	Method: OnBeginDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 6

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 7

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnDrop:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0125D470
		Ram Offset 0x18125e070
		Virtual Method Slot: 9

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnEndDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 8

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerEnter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0125D560
		Ram Offset 0x18125e160
		Virtual Method Slot: 4

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerExit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0125D430
		Ram Offset 0x18125e030
		Virtual Method Slot: 5

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: Disable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0125D430
		Ram Offset 0x18125e030
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0125D6A0
		Ram Offset 0x18125e2a0
		Virtual Method Slot: 65535
