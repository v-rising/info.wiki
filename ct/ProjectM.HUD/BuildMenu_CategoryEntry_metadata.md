Type: ProjectM.UI.BuildMenu_CategoryEntry:
	Base Class: 
		GridSelectionEntry

	Interfaces:

	Nested Types:
		ProjectM.UI.BuildMenu_CategoryEntry/Data

	Field: Name
		Type: LocalizedText
		Offset in Defining Type: 0x70
		Has Default: False

	Field: Icon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x78
		Has Default: False

	Field: Button
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x80
		Has Default: False

	Field: Highlight
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x88
		Has Default: False

	Field: Index
		Type: System.Int32
		Offset in Defining Type: 0x90
		Has Default: False

	Method: RefreshData:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x026FEEE0
		Ram Offset 0x1827000e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.BuildMenu_CategoryEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.BuildMenu_CategoryEntry/Data
			Default Value: 
		Parameter 2:
			Name: parent
			Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.BuildMenu_CategoryEntry, ProjectM.UI.BuildMenu_CategoryEntry/Data>
			Default Value: 
		Parameter 3:
			Name: showPanel
			Type: System.Boolean
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5E540
		Ram Offset 0x181a5f740
		Virtual Method Slot: 65535
