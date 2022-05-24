Type: Epic.OnlineServices.Auth.LinkAccountOptions:
	Base Class: 
		System.Object

	Interfaces:

	Field: <LinkAccountFlags>k__BackingField
		Type: Epic.OnlineServices.Auth.LinkAccountFlags
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <ContinuanceToken>k__BackingField
		Type: Epic.OnlineServices.ContinuanceToken
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <LocalUserId>k__BackingField
		Type: Epic.OnlineServices.EpicAccountId
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_LinkAccountFlags:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Auth.LinkAccountFlags
		File Offset 0x00C71E00
		Ram Offset 0x180c73000
		Virtual Method Slot: 65535

	Method: set_LinkAccountFlags:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DCC620
		Ram Offset 0x180dcd820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Auth.LinkAccountFlags
			Default Value: 
	Method: get_ContinuanceToken:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ContinuanceToken
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: set_ContinuanceToken:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C751B0
		Ram Offset 0x180c763b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ContinuanceToken
			Default Value: 
	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75F50
		Ram Offset 0x180c77150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
