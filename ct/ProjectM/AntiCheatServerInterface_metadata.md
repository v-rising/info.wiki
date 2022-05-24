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
	Method: AddNotifyClientActionRequired:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x022CB790
		Ram Offset 0x1822cc990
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
		File Offset 0x022CB8F0
		Ram Offset 0x1822ccaf0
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
		File Offset 0x022CBA50
		Ram Offset 0x1822ccc50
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
		File Offset 0x022CBBB0
		Ram Offset 0x1822ccdb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatServer.BeginSessionOptions
			Default Value: 
	Method: EndSession:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x022CBC60
		Ram Offset 0x1822cce60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatServer.EndSessionOptions
			Default Value: 
	Method: GetProtectMessageOutputLength:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x022CBD10
		Ram Offset 0x1822ccf10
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
		File Offset 0x022CBDF0
		Ram Offset 0x1822ccff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatCommon.LogEventOptions
			Default Value: 
	Method: LogGameRoundEnd:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x022CBEA0
		Ram Offset 0x1822cd0a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatCommon.LogGameRoundEndOptions
			Default Value: 
	Method: LogGameRoundStart:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x022CBF50
		Ram Offset 0x1822cd150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatCommon.LogGameRoundStartOptions
			Default Value: 
	Method: LogPlayerDespawn:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x022CC000
		Ram Offset 0x1822cd200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerDespawnOptions
			Default Value: 
	Method: LogPlayerRevive:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x022CC0B0
		Ram Offset 0x1822cd2b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerReviveOptions
			Default Value: 
	Method: LogPlayerSpawn:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x022CC160
		Ram Offset 0x1822cd360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerSpawnOptions
			Default Value: 
	Method: LogPlayerTakeDamage:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x022CC210
		Ram Offset 0x1822cd410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTakeDamageOptions
			Default Value: 
	Method: LogPlayerTick:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x022CC2C0
		Ram Offset 0x1822cd4c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTickOptions
			Default Value: 
	Method: LogPlayerUseAbility:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x022CC370
		Ram Offset 0x1822cd570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseAbilityOptions
			Default Value: 
	Method: LogPlayerUseWeapon:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x022CC420
		Ram Offset 0x1822cd620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponOptions
			Default Value: 
	Method: ProtectMessage:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x022CC6B0
		Ram Offset 0x1822cd8b0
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
		File Offset 0x022CC7E0
		Ram Offset 0x1822cd9e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatServer.ReceiveMessageFromClientOptions
			Default Value: 
	Method: RegisterClient:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x022CC890
		Ram Offset 0x1822cda90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatServer.RegisterClientOptions
			Default Value: 
	Method: RegisterEvent:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x022CC940
		Ram Offset 0x1822cdb40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatCommon.RegisterEventOptions
			Default Value: 
	Method: RemoveNotifyClientActionRequired:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022CC9F0
		Ram Offset 0x1822cdbf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifyClientAuthStatusChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022CCA60
		Ram Offset 0x1822cdc60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifyMessageToClient:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022CCAD0
		Ram Offset 0x1822cdcd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: SetClientDetails:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x022CCB40
		Ram Offset 0x1822cdd40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatCommon.SetClientDetailsOptions
			Default Value: 
	Method: SetClientNetworkState:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x022CCBF0
		Ram Offset 0x1822cddf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatServer.SetClientNetworkStateOptions
			Default Value: 
	Method: SetGameSessionId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x022CCCA0
		Ram Offset 0x1822cdea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatCommon.SetGameSessionIdOptions
			Default Value: 
	Method: UnprotectMessage:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x022CCD50
		Ram Offset 0x1822cdf50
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
		File Offset 0x022CCE80
		Ram Offset 0x1822ce080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatServer.UnregisterClientOptions
			Default Value: 
	Method: OnClientActionRequiredCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x022CC4D0
		Ram Offset 0x1822cd6d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnClientAuthStatusChangedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x022CC570
		Ram Offset 0x1822cd770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnMessageToClientCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x022CC610
		Ram Offset 0x1822cd810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 