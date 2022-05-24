Type: Epic.OnlineServices.Auth.LoginCallbackInfoInternal:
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

	Field: m_PinGrantInfo
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_ContinuanceToken
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_AccountFeatureRestrictedInfo
		Type: System.IntPtr
		Offset in Defining Type: 0x28
		Has Default: False

	Field: m_SelectedAccountId
		Type: System.IntPtr
		Offset in Defining Type: 0x30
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
		File Offset 0x02EF8CC0
		Ram Offset 0x182ef9ec0
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00D2CE90
		Ram Offset 0x180d2e090
		Virtual Method Slot: 4

	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x02EF8EA0
		Ram Offset 0x182efa0a0
		Virtual Method Slot: 65535

	Method: get_PinGrantInfo:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Auth.PinGrantInfo
		File Offset 0x02EF8FA0
		Ram Offset 0x182efa1a0
		Virtual Method Slot: 65535

	Method: get_ContinuanceToken:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ContinuanceToken
		File Offset 0x02EF8E20
		Ram Offset 0x182efa020
		Virtual Method Slot: 65535

	Method: get_AccountFeatureRestrictedInfo:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Auth.AccountFeatureRestrictedInfo
		File Offset 0x02EF8C40
		Ram Offset 0x182ef9e40
		Virtual Method Slot: 65535

	Method: get_SelectedAccountId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x02EF9020
		Ram Offset 0x182efa220
		Virtual Method Slot: 65535
