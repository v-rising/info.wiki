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
		File Offset 0x00704770
		Ram Offset 0x180705370
		Virtual Method Slot: 65535

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x04C24010
		Ram Offset 0x184c24c10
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
		File Offset 0x04C241F0
		Ram Offset 0x184c24df0
		Virtual Method Slot: 65535

	Method: get_PinGrantInfo:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Auth.PinGrantInfo
		File Offset 0x04C242F0
		Ram Offset 0x184c24ef0
		Virtual Method Slot: 65535

	Method: get_ContinuanceToken:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ContinuanceToken
		File Offset 0x04C24170
		Ram Offset 0x184c24d70
		Virtual Method Slot: 65535

	Method: get_AccountFeatureRestrictedInfo:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Auth.AccountFeatureRestrictedInfo
		File Offset 0x04C23F90
		Ram Offset 0x184c24b90
		Virtual Method Slot: 65535

	Method: get_SelectedAccountId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x04C24370
		Ram Offset 0x184c24f70
		Virtual Method Slot: 65535
