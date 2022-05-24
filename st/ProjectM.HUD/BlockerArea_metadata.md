Type: ProjectM.UI.BlockerArea:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		UnityEngine.EventSystems.IPointerEnterHandler
		UnityEngine.EventSystems.IEventSystemHandler
		UnityEngine.EventSystems.IPointerExitHandler

	Field: _Hovered
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_IsHovered:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0072EF30
		Ram Offset 0x18072fb30
		Virtual Method Slot: 65535

	Method: OnPointerEnter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EF10
		Ram Offset 0x18072fb10
		Virtual Method Slot: 4

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerExit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EF20
		Ram Offset 0x18072fb20
		Virtual Method Slot: 5

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D5830
		Ram Offset 0x1805d6430
		Virtual Method Slot: 65535
