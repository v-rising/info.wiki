Type: ProjectM.Auth.EOSPlatform:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.Auth.EOSPlatform/<>c

	Field: _ServerPlatformInterface
		Type: Epic.OnlineServices.Platform.PlatformInterface
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _ClientPlatformInterface
		Type: Epic.OnlineServices.Platform.PlatformInterface
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _LocalProductUserId
		Type: Epic.OnlineServices.ProductUserId
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _latformInterfaceInitialized
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _SessionReadyForNextUpdate
		Type: System.Boolean
		Offset in Defining Type: 0x29
		Has Default: False

	Field: _SessionNextUpdateTime
		Type: System.Double
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _GetEncryptedAppTicket
		Type: System.Action`1<System.Action`2<System.Byte[],ProjectM.Auth.SteamPlatformSystem/PlatformError>>
		Offset in Defining Type: 0x38
		Has Default: False

	Method: get_LocalProductUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F78F40
		Ram Offset 0x180f7a140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: getSteamEncryptedAppTicketAction
			Type: System.Action`1<System.Action`2<System.Byte[], ProjectM.Auth.SteamPlatformSystem/PlatformError>>
			Default Value: 
	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024F6CF0
		Ram Offset 0x1824f7ef0
		Virtual Method Slot: 65535

	Method: SetNextSessionUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x024F63A0
		Ram Offset 0x1824f75a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Double
			Default Value: 
	Method: Destroy:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024F6070
		Ram Offset 0x1824f7270
		Virtual Method Slot: 65535

	Method: TryInitPlatform:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x024F65F0
		Ram Offset 0x1824f77f0
		Virtual Method Slot: 65535

	Method: TryInitServer:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x024F6820
		Ram Offset 0x1824f7a20
		Virtual Method Slot: 65535

	Method: TryInitClient:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x024F63D0
		Ram Offset 0x1824f75d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: initState
			Type: ProjectM.Auth.PlatformInitState
			Default Value: 
	Method: Connect_Login:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x024F5BA0
		Ram Offset 0x1824f6da0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ticket
			Type: System.Byte[]
			Default Value: 
	Method: Auth_Login:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x024F5990
		Ram Offset 0x1824f6b90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ticket
			Type: System.Byte[]
			Default Value: 
	Method: OnConnectLogin:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x024F6120
		Ram Offset 0x1824f7320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loginData
			Type: Epic.OnlineServices.Connect.LoginCallbackInfo
			Default Value: 
	Method: <Update>b__10_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x024F6CC0
		Ram Offset 0x1824f7ec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: Epic.OnlineServices.Sessions.UpdateSessionCallbackInfo
			Default Value: 
	Method: <TryInitClient>b__15_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x024F6C20
		Ram Offset 0x1824f7e20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ticket
			Type: System.Byte[]
			Default Value: 
		Parameter 1:
			Name: error
			Type: ProjectM.Auth.SteamPlatformSystem/PlatformError
			Default Value: 
	Method: <OnConnectLogin>b__18_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x024F6A80
		Ram Offset 0x1824f7c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: createUserData
			Type: Epic.OnlineServices.Connect.CreateUserCallbackInfo
			Default Value: 