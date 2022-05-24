Type: Epic.OnlineServices.AntiCheatClient.AntiCheatClientInterface:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: AddexternalintegritycatalogApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: AddnotifymessagetopeerApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: AddnotifymessagetoserverApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: AddnotifypeeractionrequiredApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: AddnotifypeerauthstatuschangedApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: BeginsessionApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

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

	Static Field: PollstatusApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: ProtectmessageApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: ReceivemessagefrompeerApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: ReceivemessagefromserverApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: RegisterpeerApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: UnprotectmessageApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: UnregisterpeerApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Field: PeerSelf
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04932260
		Ram Offset 0x184932e60
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04932220
		Ram Offset 0x184932e20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: innerHandle
			Type: System.IntPtr
			Default Value: 
	Method: AddExternalIntegrityCatalog:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04930F30
		Ram Offset 0x184931b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatClient.AddExternalIntegrityCatalogOptions
			Default Value: 
	Method: AddNotifyMessageToPeer:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x04930FE0
		Ram Offset 0x184931be0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatClient.AddNotifyMessageToPeerOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: notificationFn
			Type: Epic.OnlineServices.AntiCheatClient.OnMessageToPeerCallback
			Default Value: 
	Method: AddNotifyMessageToServer:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x04931140
		Ram Offset 0x184931d40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatClient.AddNotifyMessageToServerOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: notificationFn
			Type: Epic.OnlineServices.AntiCheatClient.OnMessageToServerCallback
			Default Value: 
	Method: AddNotifyPeerActionRequired:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x049312A0
		Ram Offset 0x184931ea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatClient.AddNotifyPeerActionRequiredOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: notificationFn
			Type: Epic.OnlineServices.AntiCheatClient.OnPeerActionRequiredCallback
			Default Value: 
	Method: AddNotifyPeerAuthStatusChanged:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x04931400
		Ram Offset 0x184932000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatClient.AddNotifyPeerAuthStatusChangedOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: notificationFn
			Type: Epic.OnlineServices.AntiCheatClient.OnPeerAuthStatusChangedCallback
			Default Value: 
	Method: BeginSession:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04931560
		Ram Offset 0x184932160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatClient.BeginSessionOptions
			Default Value: 
	Method: EndSession:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04931610
		Ram Offset 0x184932210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatClient.EndSessionOptions
			Default Value: 
	Method: GetProtectMessageOutputLength:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x049316C0
		Ram Offset 0x1849322c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatClient.GetProtectMessageOutputLengthOptions
			Default Value: 
		Parameter 1:
			Name: outBufferSizeBytes
			Type: System.UInt32
			Default Value: 
	Method: PollStatus:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04931A20
		Ram Offset 0x184932620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatClient.PollStatusOptions
			Default Value: 
		Parameter 1:
			Name: outViolationType
			Type: Epic.OnlineServices.AntiCheatClient.AntiCheatClientViolationType
			Default Value: 
		Parameter 2:
			Name: outMessage
			Type: System.String
			Default Value: 
	Method: ProtectMessage:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04931B40
		Ram Offset 0x184932740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatClient.ProtectMessageOptions
			Default Value: 
		Parameter 1:
			Name: outBuffer
			Type: System.Byte[]
			Default Value: 
	Method: ReceiveMessageFromPeer:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04931C70
		Ram Offset 0x184932870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatClient.ReceiveMessageFromPeerOptions
			Default Value: 
	Method: ReceiveMessageFromServer:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04931D20
		Ram Offset 0x184932920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatClient.ReceiveMessageFromServerOptions
			Default Value: 
	Method: RegisterPeer:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04931DD0
		Ram Offset 0x1849329d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatClient.RegisterPeerOptions
			Default Value: 
	Method: RemoveNotifyMessageToPeer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04931E80
		Ram Offset 0x184932a80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifyMessageToServer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04931EF0
		Ram Offset 0x184932af0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifyPeerActionRequired:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04931F60
		Ram Offset 0x184932b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifyPeerAuthStatusChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04931FD0
		Ram Offset 0x184932bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: UnprotectMessage:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04932040
		Ram Offset 0x184932c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatClient.UnprotectMessageOptions
			Default Value: 
		Parameter 1:
			Name: outBuffer
			Type: System.Byte[]
			Default Value: 
	Method: UnregisterPeer:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04932170
		Ram Offset 0x184932d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatClient.UnregisterPeerOptions
			Default Value: 
	Method: OnMessageToPeerCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x049317A0
		Ram Offset 0x1849323a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnMessageToServerCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04931840
		Ram Offset 0x184932440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnPeerActionRequiredCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x049318E0
		Ram Offset 0x1849324e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnPeerAuthStatusChangedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04931980
		Ram Offset 0x184932580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 