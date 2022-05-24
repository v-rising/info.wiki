Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: AddnotifyclientactionrequiredApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: AddnotifyclientauthstatuschangedApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: AddnotifymessagetoclientApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: BeginsessionApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Static Field: BeginsessionMaxRegistertimeout
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 120

	Static Field: BeginsessionMinRegistertimeout
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 10

	Static Field: EndsessionApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: GetprotectmessageoutputlengthApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: ProtectmessageApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: ReceivemessagefromclientApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: RegisterclientApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SetclientnetworkstateApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: UnprotectmessageApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: UnregisterclientApiLatest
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
	Method: AddNotifyClientActionRequired:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x04932290
		Ram Offset 0x184932e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatServer.AddNotifyClientActionRequiredOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: notificationFn
			Type: Epic.OnlineServices.AntiCheatServer.OnClientActionRequiredCallback
			Default Value: 
	Method: AddNotifyClientAuthStatusChanged:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x049323F0
		Ram Offset 0x184932ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatServer.AddNotifyClientAuthStatusChangedOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: notificationFn
			Type: Epic.OnlineServices.AntiCheatServer.OnClientAuthStatusChangedCallback
			Default Value: 
	Method: AddNotifyMessageToClient:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x04932550
		Ram Offset 0x184933150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatServer.AddNotifyMessageToClientOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: notificationFn
			Type: Epic.OnlineServices.AntiCheatServer.OnMessageToClientCallback
			Default Value: 
	Method: BeginSession:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x049326B0
		Ram Offset 0x1849332b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatServer.BeginSessionOptions
			Default Value: 
	Method: EndSession:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04932760
		Ram Offset 0x184933360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatServer.EndSessionOptions
			Default Value: 
	Method: GetProtectMessageOutputLength:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04932810
		Ram Offset 0x184933410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatServer.GetProtectMessageOutputLengthOptions
			Default Value: 
		Parameter 1:
			Name: outBufferSizeBytes
			Type: System.UInt32
			Default Value: 
	Method: LogEvent:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x049328F0
		Ram Offset 0x1849334f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatCommon.LogEventOptions
			Default Value: 
	Method: LogGameRoundEnd:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x049329A0
		Ram Offset 0x1849335a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatCommon.LogGameRoundEndOptions
			Default Value: 
	Method: LogGameRoundStart:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04932A50
		Ram Offset 0x184933650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatCommon.LogGameRoundStartOptions
			Default Value: 
	Method: LogPlayerDespawn:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04932B00
		Ram Offset 0x184933700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerDespawnOptions
			Default Value: 
	Method: LogPlayerRevive:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04932BB0
		Ram Offset 0x1849337b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerReviveOptions
			Default Value: 
	Method: LogPlayerSpawn:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04932C60
		Ram Offset 0x184933860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerSpawnOptions
			Default Value: 
	Method: LogPlayerTakeDamage:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04932D10
		Ram Offset 0x184933910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTakeDamageOptions
			Default Value: 
	Method: LogPlayerTick:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04932DC0
		Ram Offset 0x1849339c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTickOptions
			Default Value: 
	Method: LogPlayerUseAbility:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04932E70
		Ram Offset 0x184933a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseAbilityOptions
			Default Value: 
	Method: LogPlayerUseWeapon:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04932F20
		Ram Offset 0x184933b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponOptions
			Default Value: 
	Method: ProtectMessage:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x049331B0
		Ram Offset 0x184933db0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatServer.ProtectMessageOptions
			Default Value: 
		Parameter 1:
			Name: outBuffer
			Type: System.Byte[]
			Default Value: 
	Method: ReceiveMessageFromClient:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x049332E0
		Ram Offset 0x184933ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatServer.ReceiveMessageFromClientOptions
			Default Value: 
	Method: RegisterClient:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04933390
		Ram Offset 0x184933f90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatServer.RegisterClientOptions
			Default Value: 
	Method: RegisterEvent:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04933440
		Ram Offset 0x184934040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatCommon.RegisterEventOptions
			Default Value: 
	Method: RemoveNotifyClientActionRequired:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049334F0
		Ram Offset 0x1849340f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifyClientAuthStatusChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04933560
		Ram Offset 0x184934160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifyMessageToClient:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049335D0
		Ram Offset 0x1849341d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: SetClientDetails:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04933640
		Ram Offset 0x184934240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatCommon.SetClientDetailsOptions
			Default Value: 
	Method: SetClientNetworkState:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x049336F0
		Ram Offset 0x1849342f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatServer.SetClientNetworkStateOptions
			Default Value: 
	Method: SetGameSessionId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x049337A0
		Ram Offset 0x1849343a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatCommon.SetGameSessionIdOptions
			Default Value: 
	Method: UnprotectMessage:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04933850
		Ram Offset 0x184934450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatServer.UnprotectMessageOptions
			Default Value: 
		Parameter 1:
			Name: outBuffer
			Type: System.Byte[]
			Default Value: 
	Method: UnregisterClient:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04933980
		Ram Offset 0x184934580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatServer.UnregisterClientOptions
			Default Value: 
	Method: OnClientActionRequiredCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04932FD0
		Ram Offset 0x184933bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnClientAuthStatusChangedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04933070
		Ram Offset 0x184933c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnMessageToClientCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04933110
		Ram Offset 0x184933d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 