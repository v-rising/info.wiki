Type: Epic.OnlineServices.Presence.Info:
	Base Class: 
		System.Object

	Interfaces:
		Epic.OnlineServices.ISettable

	Field: <Status>k__BackingField
		Type: Epic.OnlineServices.Presence.Status
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <UserId>k__BackingField
		Type: Epic.OnlineServices.EpicAccountId
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <ProductId>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <ProductVersion>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <Platform>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <RichText>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <Records>k__BackingField
		Type: Epic.OnlineServices.Presence.DataRecord[]
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <ProductName>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x48
		Has Default: False

	Method: get_Status:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Presence.Status
		File Offset 0x00C71E00
		Ram Offset 0x180c73000
		Virtual Method Slot: 65535

	Method: set_Status:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DCC620
		Ram Offset 0x180dcd820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Presence.Status
			Default Value: 
	Method: get_UserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: set_UserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C751B0
		Ram Offset 0x180c763b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: get_ProductId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: set_ProductId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75F50
		Ram Offset 0x180c77150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ProductVersion:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71F40
		Ram Offset 0x180c73140
		Virtual Method Slot: 65535

	Method: set_ProductVersion:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81A80
		Ram Offset 0x180c82c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Platform:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71E20
		Ram Offset 0x180c73020
		Virtual Method Slot: 65535

	Method: set_Platform:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C80FC0
		Ram Offset 0x180c821c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_RichText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71E10
		Ram Offset 0x180c73010
		Virtual Method Slot: 65535

	Method: set_RichText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81BA0
		Ram Offset 0x180c82da0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Records:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Presence.DataRecord[]
		File Offset 0x00C74620
		Ram Offset 0x180c75820
		Virtual Method Slot: 65535

	Method: set_Records:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81B80
		Ram Offset 0x180c82d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Presence.DataRecord[]
			Default Value: 
	Method: get_ProductName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71F10
		Ram Offset 0x180c73110
		Virtual Method Slot: 65535

	Method: set_ProductName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81B90
		Ram Offset 0x180c82d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0295FC60
		Ram Offset 0x182960e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.Presence.InfoInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029600F0
		Ram Offset 0x1829612f0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
