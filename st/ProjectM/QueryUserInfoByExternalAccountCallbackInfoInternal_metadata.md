Type: Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountCallbackInfoInternal:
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

	Field: m_LocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_ExternalAccountId
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_AccountType
		Type: Epic.OnlineServices.ExternalAccountType
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_TargetUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x28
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
		File Offset 0x04AF9AC0
		Ram Offset 0x184afa6c0
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00DB49C0
		Ram Offset 0x180db55c0
		Virtual Method Slot: 4

	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x04AF9BA0
		Ram Offset 0x184afa7a0
		Virtual Method Slot: 65535

	Method: get_ExternalAccountId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04AF9B30
		Ram Offset 0x184afa730
		Virtual Method Slot: 65535

	Method: get_AccountType:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ExternalAccountType
		File Offset 0x004BFA40
		Ram Offset 0x1804c0640
		Virtual Method Slot: 65535

	Method: get_TargetUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x04AF9C20
		Ram Offset 0x184afa820
		Virtual Method Slot: 65535
