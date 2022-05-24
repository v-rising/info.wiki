Type: ProjectM.UI.BuildMenu_StructureSelectionGroup:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Nested Types:
		ProjectM.UI.BuildMenu_StructureSelectionGroup/<>c__DisplayClass28_0

	Field: EntryPrefab
		Type: ProjectM.UI.BuildMenu_TopStructureEntry
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <SelectedGroup>k__BackingField
		Type: ProjectM.UI.BuildMenu_TopStructureEntry
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <SelectedStructure>k__BackingField
		Type: ProjectM.UI.BuildMenu_StructureEntry
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <HoveredEntry>k__BackingField
		Type: ProjectM.UI.BuildMenu_StructureEntry
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Entries
		Type: System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_TopStructureEntry>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: SelectFirstSubEntryNextRefresh
		Type: ProjectM.UI.BuildMenu_TopStructureEntry
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _LayoutGroup
		Type: UnityEngine.UI.HorizontalLayoutGroup
		Offset in Defining Type: 0x48
		Has Default: False

	Field: OnEntryClicked
		Type: System.Action
		Offset in Defining Type: 0x50
		Has Default: False

	Method: get_SelectedGroup:
		Accessibility: Public
		Return Type: ProjectM.UI.BuildMenu_TopStructureEntry
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535

	Method: set_SelectedGroup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00879280
		Ram Offset 0x180879e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.UI.BuildMenu_TopStructureEntry
			Default Value: 
	Method: get_SelectedStructure:
		Accessibility: Public
		Return Type: ProjectM.UI.BuildMenu_StructureEntry
		File Offset 0x00879260
		Ram Offset 0x180879e60
		Virtual Method Slot: 65535

	Method: set_SelectedStructure:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00879270
		Ram Offset 0x180879e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.UI.BuildMenu_StructureEntry
			Default Value: 
	Method: get_HoveredEntry:
		Accessibility: Public
		Return Type: ProjectM.UI.BuildMenu_StructureEntry
		File Offset 0x004BFA30
		Ram Offset 0x1804c0630
		Virtual Method Slot: 65535

	Method: set_HoveredEntry:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00879920
		Ram Offset 0x18087a520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.UI.BuildMenu_StructureEntry
			Default Value: 
	Method: get_AnyEntrySelected:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00ED5BC0
		Ram Offset 0x180ed67c0
		Virtual Method Slot: 65535

	Method: get_AnyEntryHovered:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00ED5B30
		Ram Offset 0x180ed6730
		Virtual Method Slot: 65535

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00ED4FC0
		Ram Offset 0x180ed5bc0
		Virtual Method Slot: 65535

	Method: TryGetSelectedEntry:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00ED5A00
		Ram Offset 0x180ed6600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: ProjectM.UI.BuildMenu_StructureEntry
			Default Value: 
	Method: TryGetHoveredEntry:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00ED5950
		Ram Offset 0x180ed6550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: ProjectM.UI.BuildMenu_StructureEntry
			Default Value: 
	Method: ResetState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00ED58B0
		Ram Offset 0x180ed64b0
		Virtual Method Slot: 65535

	Method: SetOffset:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00ED5920
		Ram Offset 0x180ed6520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: HandleStructureClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00ED5240
		Ram Offset 0x180ed5e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.BuildMenu_StructureEntry
			Default Value: 
	Method: HandleGroupClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00ED5030
		Ram Offset 0x180ed5c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.BuildMenu_TopStructureEntry
			Default Value: 
	Method: Refresh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00ED5310
		Ram Offset 0x180ed5f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: items
			Type: System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_TopStructureEntry_Data>
			Default Value: 
	Method: DeselectEntry:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00ED5010
		Ram Offset 0x180ed5c10
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00ED5AB0
		Ram Offset 0x180ed66b0
		Virtual Method Slot: 65535

	Method: <Refresh>b__28_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00ED5240
		Ram Offset 0x180ed5e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.BuildMenu_StructureEntry
			Default Value: 