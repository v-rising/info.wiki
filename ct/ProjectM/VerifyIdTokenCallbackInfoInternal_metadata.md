Type: Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ICallbackInfoInternal

	Field: m_ResultCode
		Type: Epic.OnlineServices.Result
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_ClientData
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_ApplicationId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_ClientId
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_ProductId
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_SandboxId
		Type: System.IntPtr
		Offset in Defining Type: 0x28
		Has Default: False

	Field: m_DeploymentId
		Type: System.IntPtr
		Offset in Defining Type: 0x30
		Has Default: False

	Field: m_DisplayName
		Type: System.IntPtr
		Offset in Defining Type: 0x38
		Has Default: False

	Field: m_IsExternalAccountInfoPresent
		Type: System.Int32
		Offset in Defining Type: 0x40
		Has Default: False

	Field: m_ExternalAccountIdType
		Type: Epic.OnlineServices.ExternalAccountType
		Offset in Defining Type: 0x44
		Has Default: False

	Field: m_ExternalAccountId
		Type: System.IntPtr
		Offset in Defining Type: 0x48
		Has Default: False

	Field: m_ExternalAccountDisplayName
		Type: System.IntPtr
		Offset in Defining Type: 0x50
		Has Default: False

	Field: m_Platform
		Type: System.IntPtr
		Offset in Defining Type: 0x58
		Has Default: False

	Method: get_ResultCode:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x00D2CE80
		Ram Offset 0x180d2e080
		Virtual Method Slot: 65535

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x026E08B0
		Ram Offset 0x1826e1ab0
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00D2CE90
		Ram Offset 0x180d2e090
		Virtual Method Slot: 4

	Method: get_ApplicationId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x026E07D0
		Ram Offset 0x1826e19d0
		Virtual Method Slot: 65535

	Method: get_ClientId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x026E0920
		Ram Offset 0x1826e1b20
		Virtual Method Slot: 65535

	Method: get_ProductId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x026E0ED0
		Ram Offset 0x1826e20d0
		Virtual Method Slot: 65535

	Method: get_SandboxId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x026E0FC0
		Ram Offset 0x1826e21c0
		Virtual Method Slot: 65535

	Method: get_DeploymentId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x026E0A70
		Ram Offset 0x1826e1c70
		Virtual Method Slot: 65535

	Method: get_DisplayName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x026E0B50
		Ram Offset 0x1826e1d50
		Virtual Method Slot: 65535

	Method: get_IsExternalAccountInfoPresent:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x026E0D10
		Ram Offset 0x1826e1f10
		Virtual Method Slot: 65535

	Method: get_ExternalAccountIdType:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ExternalAccountType
		File Offset 0x00C94700
		Ram Offset 0x180c95900
		Virtual Method Slot: 65535

	Method: get_ExternalAccountId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x026E0C30
		Ram Offset 0x1826e1e30
		Virtual Method Slot: 65535

	Method: get_ExternalAccountDisplayName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x026E0BC0
		Ram Offset 0x1826e1dc0
		Virtual Method Slot: 65535

	Method: get_Platform:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x026E0D80
		Ram Offset 0x1826e1f80
		Virtual Method Slot: 65535
