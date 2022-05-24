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
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: set_SelectedGroup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C75F50
		Ram Offset 0x180c77150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.UI.BuildMenu_TopStructureEntry
			Default Value: 
	Method: get_SelectedStructure:
		Accessibility: Public
		Return Type: ProjectM.UI.BuildMenu_StructureEntry
		File Offset 0x00C71F40
		Ram Offset 0x180c73140
		Virtual Method Slot: 65535

	Method: set_SelectedStructure:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C81A80
		Ram Offset 0x180c82c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.UI.BuildMenu_StructureEntry
			Default Value: 
	Method: get_HoveredEntry:
		Accessibility: Public
		Return Type: ProjectM.UI.BuildMenu_StructureEntry
		File Offset 0x00C71E20
		Ram Offset 0x180c73020
		Virtual Method Slot: 65535

	Method: set_HoveredEntry:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C80FC0
		Ram Offset 0x180c821c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.UI.BuildMenu_StructureEntry
			Default Value: 
	Method: get_AnyEntrySelected:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x026FFE90
		Ram Offset 0x182701090
		Virtual Method Slot: 65535

	Method: get_AnyEntryHovered:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x026FFE00
		Ram Offset 0x182701000
		Virtual Method Slot: 65535

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x026FF290
		Ram Offset 0x182700490
		Virtual Method Slot: 65535

	Method: TryGetSelectedEntry:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x026FFCD0
		Ram Offset 0x182700ed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: ProjectM.UI.BuildMenu_StructureEntry
			Default Value: 
	Method: TryGetHoveredEntry:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x026FFC20
		Ram Offset 0x182700e20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: ProjectM.UI.BuildMenu_StructureEntry
			Default Value: 
	Method: ResetState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026FFB80
		Ram Offset 0x182700d80
		Virtual Method Slot: 65535

	Method: SetOffset:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x026FFBF0
		Ram Offset 0x182700df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: HandleStructureClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x026FF510
		Ram Offset 0x182700710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.BuildMenu_StructureEntry
			Default Value: 
	Method: HandleGroupClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x026FF300
		Ram Offset 0x182700500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.BuildMenu_TopStructureEntry
			Default Value: 
	Method: Refresh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026FF5E0
		Ram Offset 0x1827007e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: items
			Type: System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_TopStructureEntry_Data>
			Default Value: 
	Method: DeselectEntry:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026FF2E0
		Ram Offset 0x1827004e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026FFD80
		Ram Offset 0x182700f80
		Virtual Method Slot: 65535

	Method: <Refresh>b__28_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x026FF510
		Ram Offset 0x182700710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.BuildMenu_StructureEntry
			Default Value: 