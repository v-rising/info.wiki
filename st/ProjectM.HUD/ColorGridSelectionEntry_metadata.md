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
		File Offset 0x01101070
		Ram Offset 0x181101c70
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
		File Offset 0x01100FE0
		Ram Offset 0x181101be0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: color
			Type: UnityEngine.Color
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D6050
		Ram Offset 0x1805d6c50
		Virtual Method Slot: 65535
