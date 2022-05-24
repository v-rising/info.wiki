Type: ProjectM.UI.ServerListEntryComponent:
	Base Class: 
		StunShared.UI.UIEntry

	Interfaces:
		UnityEngine.EventSystems.ISelectHandler
		UnityEngine.EventSystems.IEventSystemHandler
		UnityEngine.EventSystems.IDeselectHandler
		UnityEngine.EventSystems.IPointerEnterHandler
		UnityEngine.EventSystems.IPointerExitHandler
		UnityEngine.EventSystems.IPointerClickHandler

	Field: Background
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x30
		Has Default: False

	Field: HasCharacterIcon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x38
		Has Default: False

	Field: ServerNameText
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x40
		Has Default: False

	Field: PlayersText
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x48
		Has Default: False

	Field: TotalPlayersText
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x50
		Has Default: False

	Field: LatencyText
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x58
		Has Default: False

	Field: DayText
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x60
		Has Default: False

	Field: VersionText
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x68
		Has Default: False

	Field: NormalFont
		Type: TMPro.TMP_FontAsset
		Offset in Defining Type: 0x70
		Has Default: False

	Field: HoveredFont
		Type: TMPro.TMP_FontAsset
		Offset in Defining Type: 0x78
		Has Default: False

	Field: SelectedFont
		Type: TMPro.TMP_FontAsset
		Offset in Defining Type: 0x80
		Has Default: False

	Field: HoveredGameObjects
		Type: UnityEngine.GameObject[]
		Offset in Defining Type: 0x88
		Has Default: False

	Field: UnhoveredGameObjects
		Type: UnityEngine.GameObject[]
		Offset in Defining Type: 0x90
		Has Default: False

	Field: SelectedGameObjects
		Type: UnityEngine.GameObject[]
		Offset in Defining Type: 0x98
		Has Default: False

	Field: DeSelectedGameObjects
		Type: UnityEngine.GameObject[]
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: Targets
		Type: UnityEngine.UI.Graphic[]
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: NormalTargetColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: HoverTargetColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: SelectedTargetColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: DisabledTargetColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: ErrorColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: LineColors
		Type: UnityEngine.Color[]
		Offset in Defining Type: 0x100
		Has Default: False

	Field: OnEntrySelected
		Type: System.Action`2<ProjectM.UI.ServerListEntryComponent,System.Int32>
		Offset in Defining Type: 0x108
		Has Default: False

	Field: _Selected
		Type: System.Boolean
		Offset in Defining Type: 0x110
		Has Default: False

	Field: _EntryIndex
		Type: System.Int32
		Offset in Defining Type: 0x114
		Has Default: False

	Field: _ServerData
		Type: ProjectM.Network.ServerDiscoveryData
		Offset in Defining Type: 0x118
		Has Default: False

	Field: _IsFull
		Type: System.Boolean
		Offset in Defining Type: 0x930
		Has Default: False

	Field: _VersionMismatch
		Type: System.Boolean
		Offset in Defining Type: 0x931
		Has Default: False

	Field: _HasCharacter
		Type: System.Boolean
		Offset in Defining Type: 0x932
		Has Default: False

	Field: _Hover
		Type: System.Boolean
		Offset in Defining Type: 0x933
		Has Default: False

	Field: _ServerNameText
		Type: StunShared.UI.MemoizedFixedString512
		Offset in Defining Type: 0x938
		Has Default: False

	Field: _PlayersText
		Type: StunShared.UI.MemoizedInteger2Text
		Offset in Defining Type: 0xB48
		Has Default: False

	Field: _TotalPlayersText
		Type: StunShared.UI.MemoizedIntegerText
		Offset in Defining Type: 0xB60
		Has Default: False

	Field: _LatencyText
		Type: StunShared.UI.MemoizedIntegerText
		Offset in Defining Type: 0xB70
		Has Default: False

	Field: _DayText
		Type: StunShared.UI.MemoizedIntegerText
		Offset in Defining Type: 0xB80
		Has Default: False

	Field: _VersionText
		Type: StunShared.UI.MemoizedIntegerText
		Offset in Defining Type: 0xB90
		Has Default: False

	Method: get_Selected:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00F62580
		Ram Offset 0x180f63780
		Virtual Method Slot: 65535

	Method: set_Selected:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F626C0
		Ram Offset 0x180f638c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_ServerData:
		Accessibility: Public
		Return Type: ProjectM.Network.ServerDiscoveryData
		File Offset 0x02386E50
		Ram Offset 0x182388050
		Virtual Method Slot: 65535

	Method: OnPointerEnter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023865D0
		Ram Offset 0x1823877d0
		Virtual Method Slot: 7

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerExit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02386600
		Ram Offset 0x182387800
		Virtual Method Slot: 8

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnSelect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02386610
		Ram Offset 0x182387810
		Virtual Method Slot: 5

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.BaseEventData
			Default Value: 
	Method: OnDeselect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02386500
		Ram Offset 0x182387700
		Virtual Method Slot: 6

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.BaseEventData
			Default Value: 
	Method: OnPointerClick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02386560
		Ram Offset 0x182387760
		Virtual Method Slot: 9

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: SetData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02386AA0
		Ram Offset 0x182387ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: server
			Type: ProjectM.UI.ServerListDataEntry
			Default Value: 
	Method: SetData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02386670
		Ram Offset 0x182387870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: serverData
			Type: ProjectM.Network.ServerDiscoveryData
			Default Value: 
		Parameter 2:
			Name: gameVersion
			Type: System.Int32
			Default Value: 
	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02386B50
		Ram Offset 0x182387d50
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A60D10
		Ram Offset 0x181a61f10
		Virtual Method Slot: 65535
