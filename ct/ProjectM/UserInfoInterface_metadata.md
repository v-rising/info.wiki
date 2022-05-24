Type: Epic.OnlineServices.UserInfo.UserInfoInterface:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: CopyexternaluserinfobyaccountidApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: CopyexternaluserinfobyaccounttypeApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: CopyexternaluserinfobyindexApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: CopyuserinfoApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: ExternaluserinfoApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: GetexternaluserinfocountApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: MaxDisplaynameCharacters
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 16

	Static Field: MaxDisplaynameUtf8Length
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 64

	Static Field: QueryuserinfoApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: QueryuserinfobydisplaynameApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: QueryuserinfobyexternalaccountApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DBD3B0
		Ram Offset 0x181dbe5b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: innerHandle
			Type: System.IntPtr
			Default Value: 
	Method: CopyExternalUserInfoByAccountId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x026D9490
		Ram Offset 0x1826da690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.UserInfo.CopyExternalUserInfoByAccountIdOptions
			Default Value: 
		Parameter 1:
			Name: outExternalUserInfo
			Type: Epic.OnlineServices.UserInfo.ExternalUserInfo
			Default Value: 
	Method: CopyExternalUserInfoByAccountType:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x026D9590
		Ram Offset 0x1826da790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.UserInfo.CopyExternalUserInfoByAccountTypeOptions
			Default Value: 
		Parameter 1:
			Name: outExternalUserInfo
			Type: Epic.OnlineServices.UserInfo.ExternalUserInfo
			Default Value: 
	Method: CopyExternalUserInfoByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x026D9690
		Ram Offset 0x1826da890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.UserInfo.CopyExternalUserInfoByIndexOptions
			Default Value: 
		Parameter 1:
			Name: outExternalUserInfo
			Type: Epic.OnlineServices.UserInfo.ExternalUserInfo
			Default Value: 
	Method: CopyUserInfo:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x026D9790
		Ram Offset 0x1826da990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.UserInfo.CopyUserInfoOptions
			Default Value: 
		Parameter 1:
			Name: outUserInfo
			Type: Epic.OnlineServices.UserInfo.UserInfoData
			Default Value: 
	Method: GetExternalUserInfoCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x026D9890
		Ram Offset 0x1826daa90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.UserInfo.GetExternalUserInfoCountOptions
			Default Value: 
	Method: QueryUserInfo:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026D9DA0
		Ram Offset 0x1826dafa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.UserInfo.QueryUserInfoOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.UserInfo.OnQueryUserInfoCallback
			Default Value: 
	Method: QueryUserInfoByDisplayName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026D9B20
		Ram Offset 0x1826dad20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.UserInfo.QueryUserInfoByDisplayNameOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.UserInfo.OnQueryUserInfoByDisplayNameCallback
			Default Value: 
	Method: QueryUserInfoByExternalAccount:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026D9C60
		Ram Offset 0x1826dae60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.UserInfo.OnQueryUserInfoByExternalAccountCallback
			Default Value: 
	Method: OnQueryUserInfoByDisplayNameCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x026D9940
		Ram Offset 0x1826dab40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryUserInfoByExternalAccountCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x026D99E0
		Ram Offset 0x1826dabe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryUserInfoCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x026D9A80
		Ram Offset 0x1826dac80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 