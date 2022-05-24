Type: StunScrollRect:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		UnityEngine.EventSystems.IScrollHandler
		UnityEngine.EventSystems.IEventSystemHandler

	Field: ViewRect
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ContentRect
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x20
		Has Default: False

	Field: VerticalScrollbar
		Type: UnityEngine.UI.Scrollbar
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ScrollSensitivity
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _Prefab
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _StepsPerEntry
		Type: System.Int32
		Offset in Defining Type: 0x40
		Has Default: False

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FC2090
		Ram Offset 0x180fc2c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefab
			Type: UnityEngine.RectTransform
			Default Value: 
		Parameter 1:
			Name: stepsPerEntry
			Type: System.Int32
			Default Value: 2
	Method: Refresh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FC2180
		Ram Offset 0x180fc2d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entriesCount
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: minIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: maxIndex
			Type: System.Int32
			Default Value: 
	Method: OnScroll:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FC20A0
		Ram Offset 0x180fc2ca0
		Virtual Method Slot: 4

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
