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
		File Offset 0x027C30C0
		Ram Offset 0x1827c42c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: systemBase
			Type: Unity.Entities.SystemBase
			Default Value: 
	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.UI.TextFilterer
		File Offset 0x027C3170
		Ram Offset 0x1827c4370
		Virtual Method Slot: 65535

	Method: FilterText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x027C31E0
		Ram Offset 0x1827c43e0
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