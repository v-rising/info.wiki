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
		File Offset 0x027BE840
		Ram Offset 0x1827bfa40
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
		File Offset 0x027BE930
		Ram Offset 0x1827bfb30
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
		File Offset 0x027BE850
		Ram Offset 0x1827bfa50
		Virtual Method Slot: 4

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
