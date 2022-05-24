Type: ProjectM.UI.TextFilterer:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: _SteamPlatformSystem
		Type: ProjectM.Auth.SteamPlatformSystem
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _UseSteamFilter
		Type: System.Boolean
		Offset in Defining Type: 0x8
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.UI.TextFilterer
		File Offset 0x00FC6910
		Ram Offset 0x180fc7510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: systemBase
			Type: Unity.Entities.SystemBase
			Default Value: 
	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.UI.TextFilterer
		File Offset 0x00FC69C0
		Ram Offset 0x180fc75c0
		Virtual Method Slot: 65535

	Method: FilterText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00FC6A30
		Ram Offset 0x180fc7630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: fromUser
			Type: Steamworks.CSteamID
			Default Value: 
		Parameter 2:
			Name: textSize
			Type: System.UInt32
			Default Value: 512
		Parameter 3:
			Name: context
			Type: Steamworks.ETextFilteringContext
			Default Value: 2