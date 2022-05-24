Type: MissionPerkEntry:
	Base Class: 
		GridSelectionEntry

	Interfaces:

	Nested Types:
		MissionPerkEntry/Data

	Field: Normal
		Type: UnityEngine.Material
		Offset in Defining Type: 0x70
		Has Default: False

	Field: Disabled
		Type: UnityEngine.Material
		Offset in Defining Type: 0x78
		Has Default: False

	Field: Icon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x80
		Has Default: False

	Field: Highlight
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x88
		Has Default: False

	Field: CurrentData
		Type: MissionPerkEntry/Data
		Offset in Defining Type: 0x90
		Has Default: False

	Method: RefreshData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00829BF0
		Ram Offset 0x18082a7f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: MissionPerkEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: MissionPerkEntry/Data
			Default Value: 
		Parameter 2:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
		Parameter 3:
			Name: parent
			Type: ProjectM.UI.GridSelectionGroup`2<MissionPerkEntry, MissionPerkEntry/Data>
			Default Value: 
		Parameter 4:
			Name: isMission
			Type: System.Boolean
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D6050
		Ram Offset 0x1805d6c50
		Virtual Method Slot: 65535
