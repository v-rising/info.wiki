Type: ProjectM.UI.ClanPlayerEntry:
	Base Class: 
		GridSelectionEntry

	Interfaces:

	Nested Types:
		ProjectM.UI.ClanPlayerEntry/Data

	Field: CharacterHUDSettings
		Type: ProjectM.UI.CharacterHUDSettings
		Offset in Defining Type: 0x70
		Has Default: False

	Field: Name
		Type: LocalizedText
		Offset in Defining Type: 0x78
		Has Default: False

	Field: HealthImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x80
		Has Default: False

	Field: HealthFrameImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x88
		Has Default: False

	Field: RecoveryImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x90
		Has Default: False

	Field: HealthRecentDamageTakenImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _HealthChunks
		Type: System.Collections.Generic.List`1<UnityEngine.GameObject>
		Offset in Defining Type: 0xA0
		Has Default: False

	Method: get_HealthChunks:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<UnityEngine.GameObject>
		File Offset 0x00C71ED0
		Ram Offset 0x180c730d0
		Virtual Method Slot: 65535

	Method: RefreshData:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x029A1190
		Ram Offset 0x1829a2390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.ClanPlayerEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.ClanPlayerEntry/Data
			Default Value: 
		Parameter 2:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
		Parameter 3:
			Name: parent
			Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ClanPlayerEntry, ProjectM.UI.ClanPlayerEntry/Data>
			Default Value: 
		Parameter 4:
			Name: showPanel
			Type: System.Boolean
			Default Value: 
	Method: UpdateHealth:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029A16B0
		Ram Offset 0x1829a28b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: ProjectM.UI.ClanPlayerEntry/Data
			Default Value: 
		Parameter 1:
			Name: settings
			Type: ProjectM.UI.CharacterHUDSettings/TeamHUDSetting
			Default Value: 
	Method: SetupChunks:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029A1340
		Ram Offset 0x1829a2540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkList
			Type: System.Collections.Generic.List`1<UnityEngine.GameObject>
			Default Value: 
		Parameter 1:
			Name: maxValue
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: valuePerChunk
			Type: System.Single
			Default Value: 20
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029A1820
		Ram Offset 0x1829a2a20
		Virtual Method Slot: 65535
