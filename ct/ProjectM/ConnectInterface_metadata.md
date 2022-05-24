Type: Epic.OnlineServices.Connect.ConnectInterface:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: AddnotifyauthexpirationApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: UserlogininfoApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: UnlinkaccountApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: TransferdeviceidaccountApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: TimeUndefined
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: -1

	Static Field: QueryproductuseridmappingsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: QueryexternalaccountmappingsMaxAccountIds
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 128

	Static Field: QueryexternalaccountmappingsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: OnauthexpirationcallbackApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: LoginApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: LinkaccountApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: IdtokenApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: GetproductuseridmappingApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: GetproductuserexternalaccountcountApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: UserlogininfoDisplaynameMaxLength
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 32

	Static Field: GetexternalaccountmappingsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: ExternalaccountinfoApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: ExternalAccountIdMaxLength
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 256

	Static Field: DeletedeviceidApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: CredentialsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: CreateuserApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: CreatedeviceidDevicemodelMaxLength
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 64

	Static Field: CreatedeviceidApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: CopyproductuserinfoApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: CopyproductuserexternalaccountbyindexApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: CopyproductuserexternalaccountbyaccounttypeApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: CopyproductuserexternalaccountbyaccountidApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: CopyidtokenApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: AddnotifyloginstatuschangedApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: GetexternalaccountmappingApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: VerifyidtokenApiLatest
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
	Method: AddNotifyAuthExpiration:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x0247C5C0
		Ram Offset 0x18247d7c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Connect.AddNotifyAuthExpirationOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: notification
			Type: Epic.OnlineServices.Connect.OnAuthExpirationCallback
			Default Value: 
	Method: AddNotifyLoginStatusChanged:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x0247C720
		Ram Offset 0x18247d920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Connect.AddNotifyLoginStatusChangedOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: notification
			Type: Epic.OnlineServices.Connect.OnLoginStatusChangedCallback
			Default Value: 
	Method: CopyIdToken:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0247C880
		Ram Offset 0x18247da80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Connect.CopyIdTokenOptions
			Default Value: 
		Parameter 1:
			Name: outIdToken
			Type: Epic.OnlineServices.Connect.IdToken
			Default Value: 
	Method: CopyProductUserExternalAccountByAccountId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0247C980
		Ram Offset 0x18247db80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Connect.CopyProductUserExternalAccountByAccountIdOptions
			Default Value: 
		Parameter 1:
			Name: outExternalAccountInfo
			Type: Epic.OnlineServices.Connect.ExternalAccountInfo
			Default Value: 
	Method: CopyProductUserExternalAccountByAccountType:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0247CA80
		Ram Offset 0x18247dc80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Connect.CopyProductUserExternalAccountByAccountTypeOptions
			Default Value: 
		Parameter 1:
			Name: outExternalAccountInfo
			Type: Epic.OnlineServices.Connect.ExternalAccountInfo
			Default Value: 
	Method: CopyProductUserExternalAccountByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0247CB80
		Ram Offset 0x18247dd80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Connect.CopyProductUserExternalAccountByIndexOptions
			Default Value: 
		Parameter 1:
			Name: outExternalAccountInfo
			Type: Epic.OnlineServices.Connect.ExternalAccountInfo
			Default Value: 
	Method: CopyProductUserInfo:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0247CC80
		Ram Offset 0x18247de80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Connect.CopyProductUserInfoOptions
			Default Value: 
		Parameter 1:
			Name: outExternalAccountInfo
			Type: Epic.OnlineServices.Connect.ExternalAccountInfo
			Default Value: 
	Method: CreateDeviceId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0247CD80
		Ram Offset 0x18247df80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Connect.CreateDeviceIdOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Connect.OnCreateDeviceIdCallback
			Default Value: 
	Method: CreateUser:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0247CEC0
		Ram Offset 0x18247e0c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Connect.CreateUserOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Connect.OnCreateUserCallback
			Default Value: 
	Method: DeleteDeviceId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0247D000
		Ram Offset 0x18247e200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Connect.DeleteDeviceIdOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Connect.OnDeleteDeviceIdCallback
			Default Value: 
	Method: GetExternalAccountMapping:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x0247D140
		Ram Offset 0x18247e340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Connect.GetExternalAccountMappingsOptions
			Default Value: 
	Method: GetLoggedInUserByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x0247D220
		Ram Offset 0x18247e420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetLoggedInUsersCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0247D2C0
		Ram Offset 0x18247e4c0
		Virtual Method Slot: 65535

	Method: GetLoginStatus:
		Accessibility: Public
		Return Type: Epic.OnlineServices.LoginStatus
		File Offset 0x0247D2D0
		Ram Offset 0x18247e4d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localUserId
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: GetProductUserExternalAccountCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x0247D360
		Ram Offset 0x18247e560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Connect.GetProductUserExternalAccountCountOptions
			Default Value: 
	Method: GetProductUserIdMapping:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0247D410
		Ram Offset 0x18247e610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Connect.GetProductUserIdMappingOptions
			Default Value: 
		Parameter 1:
			Name: outBuffer
			Type: System.String
			Default Value: 
	Method: LinkAccount:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0247D510
		Ram Offset 0x18247e710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Connect.LinkAccountOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Connect.OnLinkAccountCallback
			Default Value: 
	Method: Login:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0247D650
		Ram Offset 0x18247e850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Connect.LoginOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Connect.OnLoginCallback
			Default Value: 
	Method: QueryExternalAccountMappings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0247DF10
		Ram Offset 0x18247f110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Connect.QueryExternalAccountMappingsOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Connect.OnQueryExternalAccountMappingsCallback
			Default Value: 
	Method: QueryProductUserIdMappings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0247E050
		Ram Offset 0x18247f250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Connect.QueryProductUserIdMappingsOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Connect.OnQueryProductUserIdMappingsCallback
			Default Value: 
	Method: RemoveNotifyAuthExpiration:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0247E190
		Ram Offset 0x18247f390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifyLoginStatusChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0247E200
		Ram Offset 0x18247f400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: TransferDeviceIdAccount:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0247E270
		Ram Offset 0x18247f470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Connect.TransferDeviceIdAccountOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Connect.OnTransferDeviceIdAccountCallback
			Default Value: 
	Method: UnlinkAccount:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0247E3B0
		Ram Offset 0x18247f5b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Connect.UnlinkAccountOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Connect.OnUnlinkAccountCallback
			Default Value: 
	Method: VerifyIdToken:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0247E4F0
		Ram Offset 0x18247f6f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Connect.VerifyIdTokenOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Connect.OnVerifyIdTokenCallback
			Default Value: 
	Method: OnAuthExpirationCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0247D790
		Ram Offset 0x18247e990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnCreateDeviceIdCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0247D830
		Ram Offset 0x18247ea30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnCreateUserCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0247D8D0
		Ram Offset 0x18247ead0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnDeleteDeviceIdCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0247D970
		Ram Offset 0x18247eb70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnLinkAccountCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0247DA10
		Ram Offset 0x18247ec10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnLoginCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0247DAB0
		Ram Offset 0x18247ecb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnLoginStatusChangedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0247DB50
		Ram Offset 0x18247ed50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryExternalAccountMappingsCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0247DBF0
		Ram Offset 0x18247edf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryProductUserIdMappingsCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0247DC90
		Ram Offset 0x18247ee90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnTransferDeviceIdAccountCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0247DD30
		Ram Offset 0x18247ef30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnUnlinkAccountCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0247DDD0
		Ram Offset 0x18247efd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnVerifyIdTokenCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0247DE70
		Ram Offset 0x18247f070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 