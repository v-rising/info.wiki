Type: Epic.OnlineServices.Presence.PresenceInterface:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: AddnotifyjoingameacceptedApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: SetpresenceApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SetdataApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: RichTextMaxValueLength
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 255

	Static Field: QuerypresenceApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: InfoApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: HaspresenceApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: GetjoininfoApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: DeletedataApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: DatarecordApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: DataMaxValueLength
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 255

	Static Field: DataMaxKeys
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 32

	Static Field: DataMaxKeyLength
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 64

	Static Field: CreatepresencemodificationApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: CopypresenceApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: AddnotifyonpresencechangedApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SetrawrichtextApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SetstatusApiLatest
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
	Method: AddNotifyJoinGameAccepted:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x0203D330
		Ram Offset 0x18203e530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Presence.AddNotifyJoinGameAcceptedOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: notificationFn
			Type: Epic.OnlineServices.Presence.OnJoinGameAcceptedCallback
			Default Value: 
	Method: AddNotifyOnPresenceChanged:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x0203D490
		Ram Offset 0x18203e690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Presence.AddNotifyOnPresenceChangedOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: notificationHandler
			Type: Epic.OnlineServices.Presence.OnPresenceChangedCallback
			Default Value: 
	Method: CopyPresence:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0203D5F0
		Ram Offset 0x18203e7f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Presence.CopyPresenceOptions
			Default Value: 
		Parameter 1:
			Name: outPresence
			Type: Epic.OnlineServices.Presence.Info
			Default Value: 
	Method: CreatePresenceModification:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0203D6F0
		Ram Offset 0x18203e8f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Presence.CreatePresenceModificationOptions
			Default Value: 
		Parameter 1:
			Name: outPresenceModificationHandle
			Type: Epic.OnlineServices.Presence.PresenceModification
			Default Value: 
	Method: GetJoinInfo:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0203D7E0
		Ram Offset 0x18203e9e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Presence.GetJoinInfoOptions
			Default Value: 
		Parameter 1:
			Name: outBuffer
			Type: System.String
			Default Value: 
	Method: HasPresence:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0203D8E0
		Ram Offset 0x18203eae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Presence.HasPresenceOptions
			Default Value: 
	Method: QueryPresence:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0203DB90
		Ram Offset 0x18203ed90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Presence.QueryPresenceOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Presence.OnQueryPresenceCompleteCallback
			Default Value: 
	Method: RemoveNotifyJoinGameAccepted:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0203DCD0
		Ram Offset 0x18203eed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifyOnPresenceChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0203DD40
		Ram Offset 0x18203ef40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: SetPresence:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0203DE50
		Ram Offset 0x18203f050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Presence.SetPresenceOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Presence.SetPresenceCompleteCallback
			Default Value: 
	Method: OnJoinGameAcceptedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0203D9B0
		Ram Offset 0x18203ebb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnPresenceChangedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0203DA50
		Ram Offset 0x18203ec50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryPresenceCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0203DAF0
		Ram Offset 0x18203ecf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: SetPresenceCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0203DDB0
		Ram Offset 0x18203efb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 