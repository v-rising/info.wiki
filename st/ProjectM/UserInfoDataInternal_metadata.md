Type: Epic.OnlineServices.UserInfo.UserInfoDataInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_UserId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_Country
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_DisplayName
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_PreferredLanguage
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_Nickname
		Type: System.IntPtr
		Offset in Defining Type: 0x28
		Has Default: False

	Method: get_UserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x04A87DA0
		Ram Offset 0x184a889a0
		Virtual Method Slot: 65535

	Method: set_UserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A87FE0
		Ram Offset 0x184a88be0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: get_Country:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A87BE0
		Ram Offset 0x184a887e0
		Virtual Method Slot: 65535

	Method: set_Country:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A87E20
		Ram Offset 0x184a88a20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_DisplayName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A87C50
		Ram Offset 0x184a88850
		Virtual Method Slot: 65535

	Method: set_DisplayName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A87E90
		Ram Offset 0x184a88a90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_PreferredLanguage:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A87D30
		Ram Offset 0x184a88930
		Virtual Method Slot: 65535

	Method: set_PreferredLanguage:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A87F70
		Ram Offset 0x184a88b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Nickname:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A87CC0
		Ram Offset 0x184a888c0
		Virtual Method Slot: 65535

	Method: set_Nickname:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A87F00
		Ram Offset 0x184a88b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A87990
		Ram Offset 0x184a88590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.UserInfo.UserInfoData
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A87B50
		Ram Offset 0x184a88750
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A87900
		Ram Offset 0x184a88500
		Virtual Method Slot: 5
