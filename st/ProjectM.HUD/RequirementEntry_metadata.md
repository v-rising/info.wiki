Type: ProjectM.UI.RequirementEntry:
	Base Class: 
		GridSelectionEntry

	Interfaces:

	Nested Types:
		ProjectM.UI.RequirementEntry/Data

	Field: Icon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x70
		Has Default: False

	Field: AmountText
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x78
		Has Default: False

	Field: Amount
		Type: LocalizedText
		Offset in Defining Type: 0x80
		Has Default: False

	Field: NameText
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x88
		Has Default: False

	Field: Name
		Type: LocalizedText
		Offset in Defining Type: 0x90
		Has Default: False

	Field: MissingColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0x98
		Has Default: False

	Field: FulfilledColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0xA8
		Has Default: False

	Method: RefreshData:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00F185F0
		Ram Offset 0x180f191f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.RequirementEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.RequirementEntry/Data
			Default Value: 
		Parameter 2:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
		Parameter 3:
			Name: parent
			Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.RequirementEntry, ProjectM.UI.RequirementEntry/Data>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D6050
		Ram Offset 0x1805d6c50
		Virtual Method Slot: 65535
