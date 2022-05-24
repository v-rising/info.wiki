Type: ProjectM.UI.ServerListFilterOptions:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IEquatable`1<ProjectM.UI.ServerListFilterOptions>

	Field: EmptyServer
		Type: ProjectM.UI.FilterSetting
		Offset in Defining Type: 0x0
		Has Default: False

	Field: FullServer
		Type: ProjectM.UI.FilterSetting
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Dedicated
		Type: ProjectM.UI.FilterSetting
		Offset in Defining Type: 0x8
		Has Default: False

	Field: StandardSettings
		Type: ProjectM.UI.FilterSetting
		Offset in Defining Type: 0xC
		Has Default: False

	Field: PasswordProtected
		Type: ProjectM.UI.FilterSetting
		Offset in Defining Type: 0x10
		Has Default: False

	Field: PreviousPlayed
		Type: ProjectM.UI.FilterSetting
		Offset in Defining Type: 0x14
		Has Default: False

	Field: FriendsPlaying
		Type: ProjectM.UI.FilterSetting
		Offset in Defining Type: 0x18
		Has Default: False

	Field: MaxLatency
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: GameMode
		Type: ProjectM.GameModeTypeFilter
		Offset in Defining Type: 0x20
		Has Default: False

	Field: HardCoreSetting
		Type: ProjectM.UI.FilterSetting
		Offset in Defining Type: 0x24
		Has Default: False

	Field: AlwaysIncludePreviouslyPlayedEvenThoughTheyHavePassword
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Name
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ClanSize
		Type: ProjectM.UI.ClanSizeFilterSetting
		Offset in Defining Type: 0x38
		Has Default: False

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C3CDE0
		Ram Offset 0x180c3d9e0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.UI.ServerListFilterOptions
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C3CD30
		Ram Offset 0x180c3d930
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C3CF00
		Ram Offset 0x180c3db00
		Virtual Method Slot: 2
