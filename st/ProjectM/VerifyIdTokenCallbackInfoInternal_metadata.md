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
		File Offset 0x00704770
		Ram Offset 0x180705370
		Virtual Method Slot: 65535

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x04A8F7E0
		Ram Offset 0x184a903e0
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00DB49C0
		Ram Offset 0x180db55c0
		Virtual Method Slot: 4

	Method: get_ApplicationId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A8F700
		Ram Offset 0x184a90300
		Virtual Method Slot: 65535

	Method: get_ClientId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A8F850
		Ram Offset 0x184a90450
		Virtual Method Slot: 65535

	Method: get_ProductId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A8FE00
		Ram Offset 0x184a90a00
		Virtual Method Slot: 65535

	Method: get_SandboxId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A8FEF0
		Ram Offset 0x184a90af0
		Virtual Method Slot: 65535

	Method: get_DeploymentId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A8F9A0
		Ram Offset 0x184a905a0
		Virtual Method Slot: 65535

	Method: get_DisplayName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A8FA80
		Ram Offset 0x184a90680
		Virtual Method Slot: 65535

	Method: get_IsExternalAccountInfoPresent:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04A8FC40
		Ram Offset 0x184a90840
		Virtual Method Slot: 65535

	Method: get_ExternalAccountIdType:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ExternalAccountType
		File Offset 0x01A00E60
		Ram Offset 0x181a01a60
		Virtual Method Slot: 65535

	Method: get_ExternalAccountId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A8FB60
		Ram Offset 0x184a90760
		Virtual Method Slot: 65535

	Method: get_ExternalAccountDisplayName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A8FAF0
		Ram Offset 0x184a906f0
		Virtual Method Slot: 65535

	Method: get_Platform:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A8FCB0
		Ram Offset 0x184a908b0
		Virtual Method Slot: 65535
