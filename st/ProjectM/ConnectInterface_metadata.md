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
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047815B0
		Ram Offset 0x1847821b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: innerHandle
			Type: System.IntPtr
			Default Value: 
	Method: AddNotifyAuthExpiration:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x04A1A860
		Ram Offset 0x184a1b460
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
		File Offset 0x04A1A9C0
		Ram Offset 0x184a1b5c0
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
		File Offset 0x04A1AB20
		Ram Offset 0x184a1b720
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
		File Offset 0x04A1AC20
		Ram Offset 0x184a1b820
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
		File Offset 0x04A1AD20
		Ram Offset 0x184a1b920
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
		File Offset 0x04A1AE20
		Ram Offset 0x184a1ba20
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
		File Offset 0x04A1AF20
		Ram Offset 0x184a1bb20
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
		File Offset 0x04A1B020
		Ram Offset 0x184a1bc20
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
		File Offset 0x04A1B160
		Ram Offset 0x184a1bd60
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
		File Offset 0x04A1B2A0
		Ram Offset 0x184a1bea0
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
		File Offset 0x04A1B3E0
		Ram Offset 0x184a1bfe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Connect.GetExternalAccountMappingsOptions
			Default Value: 
	Method: GetLoggedInUserByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x04A1B4C0
		Ram Offset 0x184a1c0c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetLoggedInUsersCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04A1B560
		Ram Offset 0x184a1c160
		Virtual Method Slot: 65535

	Method: GetLoginStatus:
		Accessibility: Public
		Return Type: Epic.OnlineServices.LoginStatus
		File Offset 0x04A1B570
		Ram Offset 0x184a1c170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localUserId
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: GetProductUserExternalAccountCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x04A1B600
		Ram Offset 0x184a1c200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Connect.GetProductUserExternalAccountCountOptions
			Default Value: 
	Method: GetProductUserIdMapping:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04A1B6B0
		Ram Offset 0x184a1c2b0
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
		File Offset 0x04A1B7B0
		Ram Offset 0x184a1c3b0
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
		File Offset 0x04A1B8F0
		Ram Offset 0x184a1c4f0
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
		File Offset 0x04A1C1B0
		Ram Offset 0x184a1cdb0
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
		File Offset 0x04A1C2F0
		Ram Offset 0x184a1cef0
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
		File Offset 0x04A1C430
		Ram Offset 0x184a1d030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifyLoginStatusChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A1C4A0
		Ram Offset 0x184a1d0a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: TransferDeviceIdAccount:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A1C510
		Ram Offset 0x184a1d110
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
		File Offset 0x04A1C650
		Ram Offset 0x184a1d250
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
		File Offset 0x04A1C790
		Ram Offset 0x184a1d390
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
		File Offset 0x04A1BA30
		Ram Offset 0x184a1c630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnCreateDeviceIdCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04A1BAD0
		Ram Offset 0x184a1c6d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnCreateUserCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04A1BB70
		Ram Offset 0x184a1c770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnDeleteDeviceIdCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04A1BC10
		Ram Offset 0x184a1c810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnLinkAccountCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04A1BCB0
		Ram Offset 0x184a1c8b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnLoginCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04A1BD50
		Ram Offset 0x184a1c950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnLoginStatusChangedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04A1BDF0
		Ram Offset 0x184a1c9f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryExternalAccountMappingsCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04A1BE90
		Ram Offset 0x184a1ca90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryProductUserIdMappingsCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04A1BF30
		Ram Offset 0x184a1cb30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnTransferDeviceIdAccountCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04A1BFD0
		Ram Offset 0x184a1cbd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnUnlinkAccountCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04A1C070
		Ram Offset 0x184a1cc70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnVerifyIdTokenCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04A1C110
		Ram Offset 0x184a1cd10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 