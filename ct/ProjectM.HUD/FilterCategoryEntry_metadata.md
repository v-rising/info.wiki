Type: ProjectM.UI.FilterCategoryEntry:
	Base Class: 
		GridSelectionEntry

	Interfaces:

	Nested Types:
		ProjectM.UI.FilterCategoryEntry/Data

	Field: TextName
		Type: LocalizedText
		Offset in Defining Type: 0x70
		Has Default: False

	Field: ImageSelect
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x78
		Has Default: False

	Field: Color_Disabled
		Type: UnityEngine.Color
		Offset in Defining Type: 0x80
		Has Default: False

	Field: Color_Hovered
		Type: UnityEngine.Color
		Offset in Defining Type: 0x90
		Has Default: False

	Field: Color_Selected
		Type: UnityEngine.Color
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: Color_Normal
		Type: UnityEngine.Color
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: Stacks
		Type: System.Int32
		Offset in Defining Type: 0xC0
		Has Default: False

	Method: RefreshData:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02B88470
		Ram Offset 0x182b89670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.FilterCategoryEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.FilterCategoryEntry/Data
			Default Value: 
		Parameter 2:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A60D10
		Ram Offset 0x181a61f10
		Virtual Method Slot: 65535
