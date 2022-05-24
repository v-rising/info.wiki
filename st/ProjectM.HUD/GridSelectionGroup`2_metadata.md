Type: ProjectM.UI.GridSelectionGroup`2:
	Base Class: 
		ProjectM.UI.Focusable

	Interfaces:

	Nested Types:
		ProjectM.UI.GridSelectionGroup`2/<>c__DisplayClass33_0
		ProjectM.UI.GridSelectionGroup`2/<>c

	Field: _EntryGroup
		Type: StunShared.UI.EntryGroup`2<T,E>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _OnEntryUpdate
		Type: System.Action`2<T,E>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _Entries
		Type: System.Collections.Generic.List`1<E>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _Parent
		Type: UnityEngine.UI.LayoutGroup
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _InputState
		Type: ProjectM.InputState
		Offset in Defining Type: 0x0
		Has Default: False

	Field: <HoveredEntryIndex>k__BackingField
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: <SelectedEntryIndex>k__BackingField
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _OnEntryInitialized
		Type: System.Action`1<T>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: OnEntrySelected
		Type: System.Action`1<System.Int32>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: OnEntryDragAction
		Type: System.Action`2<System.Int32,UnityEngine.EventSystems.PointerEventData>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: OnEntryBeginDrag
		Type: System.Action`2<System.Int32,UnityEngine.EventSystems.PointerEventData>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: OnEntryRightClicked
		Type: System.Action`1<System.Int32>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: OnEntryMiddleClicked
		Type: System.Action`1<System.Int32>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: OnEntryLeftClicked
		Type: System.Action`1<System.Int32>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: <CanSelectEntries>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: OnEntryEndDrag
		Type: System.Action`1<System.Int32>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _FocusedThisFrame
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Method: get_CanSelectEntries:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00F8E2F0
		Ram Offset 0x180f8eef0
		Virtual Method Slot: 65535

	Method: set_CanSelectEntries:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E9C750
		Ram Offset 0x181e9d350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_SelectedEntryIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0010D6A0
		Ram Offset 0x18010e2a0
		Virtual Method Slot: 65535

	Method: set_SelectedEntryIndex:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00B1A3D0
		Ram Offset 0x180b1afd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_HoveredEntryIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00FAA3C0
		Ram Offset 0x180faafc0
		Virtual Method Slot: 65535

	Method: set_HoveredEntryIndex:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FAA3D0
		Ram Offset 0x180faafd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_AnyEntrySelected:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027BD150
		Ram Offset 0x1827bdd50
		Virtual Method Slot: 65535

	Method: get_Entries:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<E>
		File Offset 0x007E7F90
		Ram Offset 0x1807e8b90
		Virtual Method Slot: 65535

	Method: TryGetSelectedEntry:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02EA4180
		Ram Offset 0x182ea4d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: T
			Default Value: 
	Method: TryGetHoveredEntry:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027B8900
		Ram Offset 0x1827b9500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: T
			Default Value: 
	Method: TryGetEntry:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027B8140
		Ram Offset 0x1827b8d40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: entry
			Type: T
			Default Value: 
	Method: TrySelectEntry:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027B98F0
		Ram Offset 0x1827ba4f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: OnEntryInitialized:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027B3E20
		Ram Offset 0x1827b4a20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: T
			Default Value: 
		Parameter 1:
			Name: data
			Type: E
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027BBA80
		Ram Offset 0x1827bc680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefab
			Type: T
			Default Value: 
		Parameter 1:
			Name: parent
			Type: UnityEngine.UI.LayoutGroup
			Default Value: 
		Parameter 2:
			Name: onEntryUpdate
			Type: System.Action`2<T, E>
			Default Value: 
		Parameter 3:
			Name: canSelectEntries
			Type: System.Boolean
			Default Value: True
		Parameter 4:
			Name: onEntryInitialized
			Type: System.Action`1<T>
			Default Value: 
		Parameter 5:
			Name: preInstantiatedEntries
			Type: System.Collections.Generic.List`1<T>
			Default Value: 
	Method: ResetState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027B7B50
		Ram Offset 0x1827b8750
		Virtual Method Slot: 65535

	Method: OnFocused:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x027B6F80
		Ram Offset 0x1827b7b80
		Virtual Method Slot: 4

		Parameter 0:
			Name: direction
			Type: ProjectM.UI.Focusable/Direction
			Default Value: 
	Method: Refresh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027B7980
		Ram Offset 0x1827b8580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entries
			Type: System.Collections.Generic.List`1<E>
			Default Value: 
		Parameter 1:
			Name: selectOnMouseDown
			Type: System.Boolean
			Default Value: False
	Method: HandleInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E96E40
		Ram Offset 0x182e97a40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: DeselectEntry:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027AE790
		Ram Offset 0x1827af390
		Virtual Method Slot: 65535
