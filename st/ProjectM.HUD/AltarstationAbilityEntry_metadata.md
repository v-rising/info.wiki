Type: AltarstationAbilityEntry:
	Base Class: 
		GridSelectionEntry

	Interfaces:

	Nested Types:
		AltarstationAbilityEntry/Data

	Field: Icon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x70
		Has Default: False

	Field: Name
		Type: LocalizedText
		Offset in Defining Type: 0x78
		Has Default: False

	Field: Keybind
		Type: LocalizedText
		Offset in Defining Type: 0x80
		Has Default: False

	Field: EntryId
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x88
		Has Default: False

	Method: RefreshData:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00D824C0
		Ram Offset 0x180d830c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: AltarstationAbilityEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: AltarstationAbilityEntry/Data
			Default Value: 
		Parameter 2:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
		Parameter 3:
			Name: parent
			Type: ProjectM.UI.GridSelectionGroup`2<AltarstationAbilityEntry, AltarstationAbilityEntry/Data>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D6050
		Ram Offset 0x1805d6c50
		Virtual Method Slot: 65535
