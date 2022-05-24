Type: ProjectM.UI.CharacterAttributeEntry:
	Base Class: 
		GridSelectionEntry

	Interfaces:

	Nested Types:
		ProjectM.UI.CharacterAttributeEntry/Data
		ProjectM.UI.CharacterAttributeEntry/AttributeValue
		ProjectM.UI.CharacterAttributeEntry/AttributeValueType

	Field: Entry_Core
		Type: ProjectM.UI.CharacterAttributeEntry
		Offset in Defining Type: 0x70
		Has Default: False

	Field: Entry_Headline
		Type: ProjectM.UI.CharacterAttributeEntry
		Offset in Defining Type: 0x78
		Has Default: False

	Field: Entry_Header
		Type: ProjectM.UI.CharacterAttributeEntry
		Offset in Defining Type: 0x80
		Has Default: False

	Field: Entry_SubHeader
		Type: ProjectM.UI.CharacterAttributeEntry
		Offset in Defining Type: 0x88
		Has Default: False

	Field: Text
		Type: LocalizedText
		Offset in Defining Type: 0x90
		Has Default: False

	Field: Value
		Type: LocalizedText
		Offset in Defining Type: 0x98
		Has Default: False

	Field: Desc
		Type: System.String
		Offset in Defining Type: 0xA0
		Has Default: False

	Method: RefreshData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02702920
		Ram Offset 0x182703b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.CharacterAttributeEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.CharacterAttributeEntry/Data
			Default Value: 
		Parameter 2:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
		Parameter 3:
			Name: parent
			Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.CharacterAttributeEntry, ProjectM.UI.CharacterAttributeEntry/Data>
			Default Value: 
	Method: CopyUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02702750
		Ram Offset 0x182703950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: core
			Type: ProjectM.UI.CharacterAttributeEntry
			Default Value: 
		Parameter 1:
			Name: entry
			Type: ProjectM.UI.CharacterAttributeEntry
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5E540
		Ram Offset 0x181a5f740
		Virtual Method Slot: 65535
