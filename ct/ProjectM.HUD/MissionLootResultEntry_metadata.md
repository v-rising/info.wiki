Type: MissionLootResultEntry:
	Base Class: 
		GridSelectionEntry

	Interfaces:

	Nested Types:
		MissionLootResultEntry/Data

	Field: Name
		Type: LocalizedText
		Offset in Defining Type: 0x70
		Has Default: False

	Field: Icon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x78
		Has Default: False

	Field: Amount
		Type: LocalizedText
		Offset in Defining Type: 0x80
		Has Default: False

	Method: RefreshData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E05E00
		Ram Offset 0x181e07000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: MissionLootResultEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: MissionLootResultEntry/Data
			Default Value: 
		Parameter 2:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
		Parameter 3:
			Name: parent
			Type: ProjectM.UI.GridSelectionGroup`2<MissionLootResultEntry, MissionLootResultEntry/Data>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5E540
		Ram Offset 0x181a5f740
		Virtual Method Slot: 65535
