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
		File Offset 0x026D8E00
		Ram Offset 0x1826da000
		Virtual Method Slot: 65535

	Method: set_UserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026D9040
		Ram Offset 0x1826da240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: get_Country:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x026D8C40
		Ram Offset 0x1826d9e40
		Virtual Method Slot: 65535

	Method: set_Country:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026D8E80
		Ram Offset 0x1826da080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_DisplayName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x026D8CB0
		Ram Offset 0x1826d9eb0
		Virtual Method Slot: 65535

	Method: set_DisplayName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026D8EF0
		Ram Offset 0x1826da0f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_PreferredLanguage:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x026D8D90
		Ram Offset 0x1826d9f90
		Virtual Method Slot: 65535

	Method: set_PreferredLanguage:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026D8FD0
		Ram Offset 0x1826da1d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Nickname:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x026D8D20
		Ram Offset 0x1826d9f20
		Virtual Method Slot: 65535

	Method: set_Nickname:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026D8F60
		Ram Offset 0x1826da160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026D89F0
		Ram Offset 0x1826d9bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.UserInfo.UserInfoData
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026D8BB0
		Ram Offset 0x1826d9db0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026D8960
		Ram Offset 0x1826d9b60
		Virtual Method Slot: 5
