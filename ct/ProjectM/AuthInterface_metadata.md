Type: Epic.OnlineServices.Auth.AuthInterface:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: AccountfeaturerestrictedinfoApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: AddnotifyloginstatuschangedApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: CopyidtokenApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: CopyuserauthtokenApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: CredentialsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Static Field: DeletepersistentauthApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: IdtokenApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: LinkaccountApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: LoginApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: LogoutApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: PingrantinfoApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: QueryidtokenApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: TokenApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: VerifyidtokenApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: VerifyuserauthApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: AuthIoscredentialssystemauthcredentialsoptionsApiLatest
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
	Method: AddNotifyLoginStatusChanged:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x022DA800
		Ram Offset 0x1822dba00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Auth.AddNotifyLoginStatusChangedOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: notification
			Type: Epic.OnlineServices.Auth.OnLoginStatusChangedCallback
			Default Value: 
	Method: CopyIdToken:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x022DA960
		Ram Offset 0x1822dbb60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Auth.CopyIdTokenOptions
			Default Value: 
		Parameter 1:
			Name: outIdToken
			Type: Epic.OnlineServices.Auth.IdToken
			Default Value: 
	Method: CopyUserAuthToken:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x022DAA60
		Ram Offset 0x1822dbc60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Auth.CopyUserAuthTokenOptions
			Default Value: 
		Parameter 1:
			Name: localUserId
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
		Parameter 2:
			Name: outUserAuthToken
			Type: Epic.OnlineServices.Auth.Token
			Default Value: 
	Method: DeletePersistentAuth:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022DAB80
		Ram Offset 0x1822dbd80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Auth.DeletePersistentAuthOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Auth.OnDeletePersistentAuthCallback
			Default Value: 
	Method: GetLoggedInAccountByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x022DACC0
		Ram Offset 0x1822dbec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetLoggedInAccountsCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x022DAD60
		Ram Offset 0x1822dbf60
		Virtual Method Slot: 65535

	Method: GetLoginStatus:
		Accessibility: Public
		Return Type: Epic.OnlineServices.LoginStatus
		File Offset 0x022DAD70
		Ram Offset 0x1822dbf70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localUserId
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: GetMergedAccountByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x022DAE00
		Ram Offset 0x1822dc000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localUserId
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.UInt32
			Default Value: 
	Method: GetMergedAccountsCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x022DAED0
		Ram Offset 0x1822dc0d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localUserId
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: GetSelectedAccountId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x022DAF60
		Ram Offset 0x1822dc160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localUserId
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
		Parameter 1:
			Name: outSelectedAccountId
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: LinkAccount:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022DB040
		Ram Offset 0x1822dc240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Auth.LinkAccountOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Auth.OnLinkAccountCallback
			Default Value: 
	Method: Login:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022DB2C0
		Ram Offset 0x1822dc4c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Auth.LoginOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Auth.OnLoginCallback
			Default Value: 
	Method: Logout:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022DB400
		Ram Offset 0x1822dc600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Auth.LogoutOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Auth.OnLogoutCallback
			Default Value: 
	Method: QueryIdToken:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022DBA40
		Ram Offset 0x1822dcc40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Auth.QueryIdTokenOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Auth.OnQueryIdTokenCallback
			Default Value: 
	Method: RemoveNotifyLoginStatusChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022DBB80
		Ram Offset 0x1822dcd80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: VerifyIdToken:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022DBBF0
		Ram Offset 0x1822dcdf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Auth.VerifyIdTokenOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Auth.OnVerifyIdTokenCallback
			Default Value: 
	Method: VerifyUserAuth:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022DBD30
		Ram Offset 0x1822dcf30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Auth.VerifyUserAuthOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Auth.OnVerifyUserAuthCallback
			Default Value: 
	Method: OnDeletePersistentAuthCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x022DB540
		Ram Offset 0x1822dc740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnLinkAccountCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x022DB5E0
		Ram Offset 0x1822dc7e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnLoginCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x022DB680
		Ram Offset 0x1822dc880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnLoginStatusChangedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x022DB720
		Ram Offset 0x1822dc920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnLogoutCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x022DB7C0
		Ram Offset 0x1822dc9c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryIdTokenCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x022DB860
		Ram Offset 0x1822dca60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnVerifyIdTokenCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x022DB900
		Ram Offset 0x1822dcb00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnVerifyUserAuthCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x022DB9A0
		Ram Offset 0x1822dcba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: Login:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022DB180
		Ram Offset 0x1822dc380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Auth.IOSLoginOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Auth.OnLoginCallback
			Default Value: 