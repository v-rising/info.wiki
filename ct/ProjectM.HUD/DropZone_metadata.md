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
		File Offset 0x02B7DA70
		Ram Offset 0x182b7ec70
		Virtual Method Slot: 65535

	Method: OnBeginDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 6

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 7

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnDrop:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B7D920
		Ram Offset 0x182b7eb20
		Virtual Method Slot: 9

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnEndDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 8

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerEnter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B7DA10
		Ram Offset 0x182b7ec10
		Virtual Method Slot: 4

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerExit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B7D8E0
		Ram Offset 0x182b7eae0
		Virtual Method Slot: 5

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: Disable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02B7D8E0
		Ram Offset 0x182b7eae0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B7DB50
		Ram Offset 0x182b7ed50
		Virtual Method Slot: 65535
