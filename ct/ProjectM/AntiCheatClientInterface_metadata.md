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
		File Offset 0x022CB760
		Ram Offset 0x1822cc960
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022CB720
		Ram Offset 0x1822cc920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: innerHandle
			Type: System.IntPtr
			Default Value: 
	Method: AddExternalIntegrityCatalog:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x022CA430
		Ram Offset 0x1822cb630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatClient.AddExternalIntegrityCatalogOptions
			Default Value: 
	Method: AddNotifyMessageToPeer:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x022CA4E0
		Ram Offset 0x1822cb6e0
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
		File Offset 0x022CA640
		Ram Offset 0x1822cb840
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
		File Offset 0x022CA7A0
		Ram Offset 0x1822cb9a0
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
		File Offset 0x022CA900
		Ram Offset 0x1822cbb00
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
		File Offset 0x022CAA60
		Ram Offset 0x1822cbc60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatClient.BeginSessionOptions
			Default Value: 
	Method: EndSession:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x022CAB10
		Ram Offset 0x1822cbd10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatClient.EndSessionOptions
			Default Value: 
	Method: GetProtectMessageOutputLength:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x022CABC0
		Ram Offset 0x1822cbdc0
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
		File Offset 0x022CAF20
		Ram Offset 0x1822cc120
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
		File Offset 0x022CB040
		Ram Offset 0x1822cc240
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
		File Offset 0x022CB170
		Ram Offset 0x1822cc370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatClient.ReceiveMessageFromPeerOptions
			Default Value: 
	Method: ReceiveMessageFromServer:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x022CB220
		Ram Offset 0x1822cc420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatClient.ReceiveMessageFromServerOptions
			Default Value: 
	Method: RegisterPeer:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x022CB2D0
		Ram Offset 0x1822cc4d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatClient.RegisterPeerOptions
			Default Value: 
	Method: RemoveNotifyMessageToPeer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022CB380
		Ram Offset 0x1822cc580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifyMessageToServer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022CB3F0
		Ram Offset 0x1822cc5f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifyPeerActionRequired:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022CB460
		Ram Offset 0x1822cc660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifyPeerAuthStatusChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022CB4D0
		Ram Offset 0x1822cc6d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: UnprotectMessage:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x022CB540
		Ram Offset 0x1822cc740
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
		File Offset 0x022CB670
		Ram Offset 0x1822cc870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.AntiCheatClient.UnregisterPeerOptions
			Default Value: 
	Method: OnMessageToPeerCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x022CACA0
		Ram Offset 0x1822cbea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnMessageToServerCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x022CAD40
		Ram Offset 0x1822cbf40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnPeerActionRequiredCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x022CADE0
		Ram Offset 0x1822cbfe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnPeerAuthStatusChangedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x022CAE80
		Ram Offset 0x1822cc080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 