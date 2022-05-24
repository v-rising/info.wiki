Type: ProjectM.UI.TMP_LinkClickHandler:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		UnityEngine.EventSystems.IPointerClickHandler
		UnityEngine.EventSystems.IEventSystemHandler

	Field: _TextElement
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <onLinkClicked>k__BackingField
		Type: ProjectM.UI.LinkClickedEvent
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_onLinkClicked:
		Accessibility: Public
		Return Type: ProjectM.UI.LinkClickedEvent
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535

	Method: set_onLinkClicked:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879280
		Ram Offset 0x180879e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.UI.LinkClickedEvent
			Default Value: 
	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FC2960
		Ram Offset 0x180fc3560
		Virtual Method Slot: 65535

	Method: OnPointerClick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FC29B0
		Ram Offset 0x180fc35b0
		Virtual Method Slot: 4

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FC2B10
		Ram Offset 0x180fc3710
		Virtual Method Slot: 65535
