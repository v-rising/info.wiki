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
	Method: AddNotifyLoginStatusChanged:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x049412F0
		Ram Offset 0x184941ef0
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
		File Offset 0x04941450
		Ram Offset 0x184942050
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
		File Offset 0x04941550
		Ram Offset 0x184942150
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
		File Offset 0x04941670
		Ram Offset 0x184942270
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
		File Offset 0x049417B0
		Ram Offset 0x1849423b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetLoggedInAccountsCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04941850
		Ram Offset 0x184942450
		Virtual Method Slot: 65535

	Method: GetLoginStatus:
		Accessibility: Public
		Return Type: Epic.OnlineServices.LoginStatus
		File Offset 0x04941860
		Ram Offset 0x184942460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localUserId
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: GetMergedAccountByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x049418F0
		Ram Offset 0x1849424f0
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
		File Offset 0x049419C0
		Ram Offset 0x1849425c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localUserId
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: GetSelectedAccountId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04941A50
		Ram Offset 0x184942650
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
		File Offset 0x04941B30
		Ram Offset 0x184942730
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
		File Offset 0x04941DB0
		Ram Offset 0x1849429b0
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
		File Offset 0x04941EF0
		Ram Offset 0x184942af0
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
		File Offset 0x04942530
		Ram Offset 0x184943130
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
		File Offset 0x04942670
		Ram Offset 0x184943270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: VerifyIdToken:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049426E0
		Ram Offset 0x1849432e0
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
		File Offset 0x04942820
		Ram Offset 0x184943420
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
		File Offset 0x04942030
		Ram Offset 0x184942c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnLinkAccountCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x049420D0
		Ram Offset 0x184942cd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnLoginCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04942170
		Ram Offset 0x184942d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnLoginStatusChangedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04942210
		Ram Offset 0x184942e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnLogoutCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x049422B0
		Ram Offset 0x184942eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryIdTokenCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04942350
		Ram Offset 0x184942f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnVerifyIdTokenCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x049423F0
		Ram Offset 0x184942ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnVerifyUserAuthCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04942490
		Ram Offset 0x184943090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: Login:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04941C70
		Ram Offset 0x184942870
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