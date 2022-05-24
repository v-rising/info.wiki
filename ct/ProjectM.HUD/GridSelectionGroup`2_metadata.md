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
		File Offset 0x00D8EA50
		Ram Offset 0x180d8fc50
		Virtual Method Slot: 65535

	Method: set_CanSelectEntries:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EF7A50
		Ram Offset 0x180ef8c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_SelectedEntryIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C878A0
		Ram Offset 0x180c88aa0
		Virtual Method Slot: 65535

	Method: set_SelectedEntryIndex:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C825F0
		Ram Offset 0x180c837f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_HoveredEntryIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C87960
		Ram Offset 0x180c88b60
		Virtual Method Slot: 65535

	Method: set_HoveredEntryIndex:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C87A50
		Ram Offset 0x180c88c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_AnyEntrySelected:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0435A3A0
		Ram Offset 0x18435b5a0
		Virtual Method Slot: 65535

	Method: get_Entries:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<E>
		File Offset 0x011DA2F0
		Ram Offset 0x1811db4f0
		Virtual Method Slot: 65535

	Method: TryGetSelectedEntry:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0481C170
		Ram Offset 0x18481d370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: T
			Default Value: 
	Method: TryGetHoveredEntry:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0481B610
		Ram Offset 0x18481c810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: T
			Default Value: 
	Method: TryGetEntry:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0481AC20
		Ram Offset 0x18481be20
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
		File Offset 0x0481CB00
		Ram Offset 0x18481dd00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: OnEntryInitialized:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04816240
		Ram Offset 0x184817440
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
		File Offset 0x0481F2C0
		Ram Offset 0x1848204c0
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
		File Offset 0x043544F0
		Ram Offset 0x1843556f0
		Virtual Method Slot: 65535

	Method: OnFocused:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04819970
		Ram Offset 0x18481ab70
		Virtual Method Slot: 4

		Parameter 0:
			Name: direction
			Type: ProjectM.UI.Focusable/Direction
			Default Value: 
	Method: Refresh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04354320
		Ram Offset 0x184355520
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
		File Offset 0x0480FB50
		Ram Offset 0x184810d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: DeselectEntry:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0434A3F0
		Ram Offset 0x18434b5f0
		Virtual Method Slot: 65535
