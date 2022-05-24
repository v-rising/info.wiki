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
	Method: AddNotifyJoinGameAccepted:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x04817900
		Ram Offset 0x184818500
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
		File Offset 0x04817A60
		Ram Offset 0x184818660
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
		File Offset 0x04817BC0
		Ram Offset 0x1848187c0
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
		File Offset 0x04817CC0
		Ram Offset 0x1848188c0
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
		File Offset 0x04817DB0
		Ram Offset 0x1848189b0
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
		File Offset 0x04817EB0
		Ram Offset 0x184818ab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Presence.HasPresenceOptions
			Default Value: 
	Method: QueryPresence:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04818160
		Ram Offset 0x184818d60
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
		File Offset 0x048182A0
		Ram Offset 0x184818ea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifyOnPresenceChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04818310
		Ram Offset 0x184818f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: SetPresence:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04818420
		Ram Offset 0x184819020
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
		File Offset 0x04817F80
		Ram Offset 0x184818b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnPresenceChangedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04818020
		Ram Offset 0x184818c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryPresenceCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x048180C0
		Ram Offset 0x184818cc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: SetPresenceCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04818380
		Ram Offset 0x184818f80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 