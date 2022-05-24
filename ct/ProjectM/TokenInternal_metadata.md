Type: Epic.OnlineServices.Auth.TokenInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_App
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_ClientId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_AccountId
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_AccessToken
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_ExpiresIn
		Type: System.Double
		Offset in Defining Type: 0x28
		Has Default: False

	Field: m_ExpiresAt
		Type: System.IntPtr
		Offset in Defining Type: 0x30
		Has Default: False

	Field: m_AuthType
		Type: Epic.OnlineServices.Auth.AuthTokenType
		Offset in Defining Type: 0x38
		Has Default: False

	Field: m_RefreshToken
		Type: System.IntPtr
		Offset in Defining Type: 0x40
		Has Default: False

	Field: m_RefreshExpiresIn
		Type: System.Double
		Offset in Defining Type: 0x48
		Has Default: False

	Field: m_RefreshExpiresAt
		Type: System.IntPtr
		Offset in Defining Type: 0x50
		Has Default: False

	Method: get_App:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02C38050
		Ram Offset 0x182c39250
		Virtual Method Slot: 65535

	Method: set_App:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C38380
		Ram Offset 0x182c39580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ClientId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02C380C0
		Ram Offset 0x182c392c0
		Virtual Method Slot: 65535

	Method: set_ClientId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C383F0
		Ram Offset 0x182c395f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_AccountId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x02C37FD0
		Ram Offset 0x182c391d0
		Virtual Method Slot: 65535

	Method: set_AccountId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C38310
		Ram Offset 0x182c39510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: get_AccessToken:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02C37F60
		Ram Offset 0x182c39160
		Virtual Method Slot: 65535

	Method: set_AccessToken:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C382A0
		Ram Offset 0x182c394a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ExpiresIn:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x02C381A0
		Ram Offset 0x182c393a0
		Virtual Method Slot: 65535

	Method: set_ExpiresIn:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C384D0
		Ram Offset 0x182c396d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Double
			Default Value: 
	Method: get_ExpiresAt:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02C38130
		Ram Offset 0x182c39330
		Virtual Method Slot: 65535

	Method: set_ExpiresAt:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C38460
		Ram Offset 0x182c39660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_AuthType:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Auth.AuthTokenType
		File Offset 0x00C944C0
		Ram Offset 0x180c956c0
		Virtual Method Slot: 65535

	Method: set_AuthType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C94920
		Ram Offset 0x180c95b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Auth.AuthTokenType
			Default Value: 
	Method: get_RefreshToken:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02C38230
		Ram Offset 0x182c39430
		Virtual Method Slot: 65535

	Method: set_RefreshToken:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C38560
		Ram Offset 0x182c39760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_RefreshExpiresIn:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x02C38220
		Ram Offset 0x182c39420
		Virtual Method Slot: 65535

	Method: set_RefreshExpiresIn:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C38550
		Ram Offset 0x182c39750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Double
			Default Value: 
	Method: get_RefreshExpiresAt:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02C381B0
		Ram Offset 0x182c393b0
		Virtual Method Slot: 65535

	Method: set_RefreshExpiresAt:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C384E0
		Ram Offset 0x182c396e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C37C60
		Ram Offset 0x182c38e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Auth.Token
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C37ED0
		Ram Offset 0x182c390d0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C37BC0
		Ram Offset 0x182c38dc0
		Virtual Method Slot: 5
