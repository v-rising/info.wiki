Type: ProjectM.UI.ColorGridSelectionEntry:
	Base Class: 
		GridSelectionEntry

	Interfaces:

	Nested Types:
		ProjectM.UI.ColorGridSelectionEntry/Data

	Field: ColorSwatch
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x70
		Has Default: False

	Field: Selected
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x78
		Has Default: False

	Method: RefreshData:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x029A7FA0
		Ram Offset 0x1829a91a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.ColorGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.ColorGridSelectionEntry/Data
			Default Value: 
		Parameter 2:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
		Parameter 3:
			Name: parent
			Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ColorGridSelectionEntry, ProjectM.UI.ColorGridSelectionEntry/Data>
			Default Value: 
	Method: CompColor:
		Accessibility: Private
		Return Type: UnityEngine.Color
		File Offset 0x029A7F10
		Ram Offset 0x1829a9110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: color
			Type: UnityEngine.Color
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5E540
		Ram Offset 0x181a5f740
		Virtual Method Slot: 65535
