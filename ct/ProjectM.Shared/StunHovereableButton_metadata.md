Type: ProjectM.UI.StunHovereableButton:
	Base Class: 
		ProjectM.UI.SimpleStunButton

	Interfaces:
		UnityEngine.EventSystems.IPointerEnterHandler
		UnityEngine.EventSystems.IEventSystemHandler
		UnityEngine.EventSystems.IPointerExitHandler

	Field: Hovered
		Type: System.Boolean
		Offset in Defining Type: 0x188
		Has Default: False

	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x022B4820
		Ram Offset 0x1822b5a20
		Virtual Method Slot: 65535

	Method: OnPointerEnter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022C0010
		Ram Offset 0x1822c1210
		Virtual Method Slot: 34

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerExit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022C00E0
		Ram Offset 0x1822c12e0
		Virtual Method Slot: 35

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 