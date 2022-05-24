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
		File Offset 0x04BCAFF0
		Ram Offset 0x184bcbbf0
		Virtual Method Slot: 65535

	Method: set_App:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BCB320
		Ram Offset 0x184bcbf20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ClientId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04BCB060
		Ram Offset 0x184bcbc60
		Virtual Method Slot: 65535

	Method: set_ClientId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BCB390
		Ram Offset 0x184bcbf90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_AccountId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x04BCAF70
		Ram Offset 0x184bcbb70
		Virtual Method Slot: 65535

	Method: set_AccountId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BCB2B0
		Ram Offset 0x184bcbeb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: get_AccessToken:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04BCAF00
		Ram Offset 0x184bcbb00
		Virtual Method Slot: 65535

	Method: set_AccessToken:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BCB240
		Ram Offset 0x184bcbe40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ExpiresIn:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x04BCB140
		Ram Offset 0x184bcbd40
		Virtual Method Slot: 65535

	Method: set_ExpiresIn:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BCB470
		Ram Offset 0x184bcc070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Double
			Default Value: 
	Method: get_ExpiresAt:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04BCB0D0
		Ram Offset 0x184bcbcd0
		Virtual Method Slot: 65535

	Method: set_ExpiresAt:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BCB400
		Ram Offset 0x184bcc000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_AuthType:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Auth.AuthTokenType
		File Offset 0x00109520
		Ram Offset 0x18010a120
		Virtual Method Slot: 65535

	Method: set_AuthType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011282B0
		Ram Offset 0x181128eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Auth.AuthTokenType
			Default Value: 
	Method: get_RefreshToken:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04BCB1D0
		Ram Offset 0x184bcbdd0
		Virtual Method Slot: 65535

	Method: set_RefreshToken:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BCB500
		Ram Offset 0x184bcc100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_RefreshExpiresIn:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x04BCB1C0
		Ram Offset 0x184bcbdc0
		Virtual Method Slot: 65535

	Method: set_RefreshExpiresIn:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BCB4F0
		Ram Offset 0x184bcc0f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Double
			Default Value: 
	Method: get_RefreshExpiresAt:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04BCB150
		Ram Offset 0x184bcbd50
		Virtual Method Slot: 65535

	Method: set_RefreshExpiresAt:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BCB480
		Ram Offset 0x184bcc080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BCAC00
		Ram Offset 0x184bcb800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Auth.Token
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BCAE70
		Ram Offset 0x184bcba70
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BCAB60
		Ram Offset 0x184bcb760
		Virtual Method Slot: 5
