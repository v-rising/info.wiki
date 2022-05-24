Type: ProjectM.UI.SaveListEntryComponent:
	Base Class: 
		StunShared.UI.UIEntry

	Interfaces:
		UnityEngine.EventSystems.IPointerClickHandler
		UnityEngine.EventSystems.IEventSystemHandler

	Field: Background
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Selected
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Name
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x40
		Has Default: False

	Field: Description
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x48
		Has Default: False

	Field: DateTime
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x50
		Has Default: False

	Field: SelectSound
		Type: Stunlock.Fmod.FmodEvent
		Offset in Defining Type: 0x58
		Has Default: False

	Field: DeselectSound
		Type: Stunlock.Fmod.FmodEvent
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _CachedDateTime
		Type: System.DateTime
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _Name
		Type: System.String
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _CacheddDateTimeString
		Type: System.String
		Offset in Defining Type: 0x88
		Has Default: False

	Field: OnClick
		Type: System.Action`2<System.Boolean,System.Int32>
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _Selected
		Type: System.Boolean
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _SelectSound
		Type: Stunlock.Fmod.FmodEventGuid
		Offset in Defining Type: 0x9C
		Has Default: False

	Field: _DeselectSound
		Type: Stunlock.Fmod.FmodEventGuid
		Offset in Defining Type: 0xAC
		Has Default: False

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F28D40
		Ram Offset 0x180f29940
		Virtual Method Slot: 65535

	Method: OnPointerClick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F28D90
		Ram Offset 0x180f29990
		Virtual Method Slot: 5

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: SetData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F28E20
		Ram Offset 0x180f29a20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: description
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: dateTime
			Type: System.DateTime
			Default Value: 
		Parameter 3:
			Name: selected
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: onClick
			Type: System.Action`2<System.Boolean, System.Int32>
			Default Value: 
	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F28F80
		Ram Offset 0x180f29b80
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D8820
		Ram Offset 0x1805d9420
		Virtual Method Slot: 65535
