Type: Epic.OnlineServices.Sessions.SessionsInterface:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: AddnotifyjoinsessionacceptedApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: UnregisterplayersApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: StartsessionApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SessionattributedataApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SessionattributeApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SendinviteApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SearchNonemptyServersOnly
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: nonemptyonly

	Static Field: SearchMinslotsavailable
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: minslotsavailable

	Static Field: SearchEmptyServersOnly
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: emptyonly

	Static Field: SearchBucketId
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: bucket

	Static Field: RejectinviteApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: RegisterplayersApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: QueryinvitesApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: Maxregisteredplayers
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1000

	Static Field: MaxSearchResults
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 200

	Static Field: JoinsessionApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: IsuserinsessionApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: InviteidMaxLength
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 64

	Static Field: AddnotifysessioninviteacceptedApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: AddnotifysessioninvitereceivedApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: AttributedataApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: CopyactivesessionhandleApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: CopysessionhandlebyinviteidApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: CopysessionhandlebyuieventidApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: UpdatesessionApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: CopysessionhandleforpresenceApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: CreatesessionsearchApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: DestroysessionApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: DumpsessionstateApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: EndsessionApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: GetinvitecountApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: GetinviteidbyindexApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: CreatesessionmodificationApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: UpdatesessionmodificationApiLatest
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
	Method: AddNotifyJoinSessionAccepted:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x0212A2F0
		Ram Offset 0x18212b4f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.AddNotifyJoinSessionAcceptedOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: notificationFn
			Type: Epic.OnlineServices.Sessions.OnJoinSessionAcceptedCallback
			Default Value: 
	Method: AddNotifySessionInviteAccepted:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x0212A450
		Ram Offset 0x18212b650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.AddNotifySessionInviteAcceptedOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: notificationFn
			Type: Epic.OnlineServices.Sessions.OnSessionInviteAcceptedCallback
			Default Value: 
	Method: AddNotifySessionInviteReceived:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x0212A5B0
		Ram Offset 0x18212b7b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.AddNotifySessionInviteReceivedOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: notificationFn
			Type: Epic.OnlineServices.Sessions.OnSessionInviteReceivedCallback
			Default Value: 
	Method: CopyActiveSessionHandle:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0212A710
		Ram Offset 0x18212b910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.CopyActiveSessionHandleOptions
			Default Value: 
		Parameter 1:
			Name: outSessionHandle
			Type: Epic.OnlineServices.Sessions.ActiveSession
			Default Value: 
	Method: CopySessionHandleByInviteId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0212A800
		Ram Offset 0x18212ba00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.CopySessionHandleByInviteIdOptions
			Default Value: 
		Parameter 1:
			Name: outSessionHandle
			Type: Epic.OnlineServices.Sessions.SessionDetails
			Default Value: 
	Method: CopySessionHandleByUiEventId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0212A8F0
		Ram Offset 0x18212baf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.CopySessionHandleByUiEventIdOptions
			Default Value: 
		Parameter 1:
			Name: outSessionHandle
			Type: Epic.OnlineServices.Sessions.SessionDetails
			Default Value: 
	Method: CopySessionHandleForPresence:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0212A9E0
		Ram Offset 0x18212bbe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.CopySessionHandleForPresenceOptions
			Default Value: 
		Parameter 1:
			Name: outSessionHandle
			Type: Epic.OnlineServices.Sessions.SessionDetails
			Default Value: 
	Method: CreateSessionModification:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0212AAD0
		Ram Offset 0x18212bcd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.CreateSessionModificationOptions
			Default Value: 
		Parameter 1:
			Name: outSessionModificationHandle
			Type: Epic.OnlineServices.Sessions.SessionModification
			Default Value: 
	Method: CreateSessionSearch:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0212ABC0
		Ram Offset 0x18212bdc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.CreateSessionSearchOptions
			Default Value: 
		Parameter 1:
			Name: outSessionSearchHandle
			Type: Epic.OnlineServices.Sessions.SessionSearch
			Default Value: 
	Method: DestroySession:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0212ACB0
		Ram Offset 0x18212beb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.DestroySessionOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Sessions.OnDestroySessionCallback
			Default Value: 
	Method: DumpSessionState:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0212ADF0
		Ram Offset 0x18212bff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.DumpSessionStateOptions
			Default Value: 
	Method: EndSession:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0212AEA0
		Ram Offset 0x18212c0a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.EndSessionOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Sessions.OnEndSessionCallback
			Default Value: 
	Method: GetInviteCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x0212AFE0
		Ram Offset 0x18212c1e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.GetInviteCountOptions
			Default Value: 
	Method: GetInviteIdByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0212B090
		Ram Offset 0x18212c290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.GetInviteIdByIndexOptions
			Default Value: 
		Parameter 1:
			Name: outBuffer
			Type: System.String
			Default Value: 
	Method: IsUserInSession:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0212B190
		Ram Offset 0x18212c390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.IsUserInSessionOptions
			Default Value: 
	Method: JoinSession:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0212B240
		Ram Offset 0x18212c440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.JoinSessionOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Sessions.OnJoinSessionCallback
			Default Value: 
	Method: QueryInvites:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0212BBA0
		Ram Offset 0x18212cda0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.QueryInvitesOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Sessions.OnQueryInvitesCallback
			Default Value: 
	Method: RegisterPlayers:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0212BCE0
		Ram Offset 0x18212cee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.RegisterPlayersOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Sessions.OnRegisterPlayersCallback
			Default Value: 
	Method: RejectInvite:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0212BE20
		Ram Offset 0x18212d020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.RejectInviteOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Sessions.OnRejectInviteCallback
			Default Value: 
	Method: RemoveNotifyJoinSessionAccepted:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0212BF60
		Ram Offset 0x18212d160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifySessionInviteAccepted:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0212BFD0
		Ram Offset 0x18212d1d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifySessionInviteReceived:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0212C040
		Ram Offset 0x18212d240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: SendInvite:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0212C0B0
		Ram Offset 0x18212d2b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SendInviteOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Sessions.OnSendInviteCallback
			Default Value: 
	Method: StartSession:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0212C1F0
		Ram Offset 0x18212d3f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.StartSessionOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Sessions.OnStartSessionCallback
			Default Value: 
	Method: UnregisterPlayers:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0212C330
		Ram Offset 0x18212d530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.UnregisterPlayersOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Sessions.OnUnregisterPlayersCallback
			Default Value: 
	Method: UpdateSession:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0212C560
		Ram Offset 0x18212d760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.UpdateSessionOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Sessions.OnUpdateSessionCallback
			Default Value: 
	Method: UpdateSessionModification:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0212C470
		Ram Offset 0x18212d670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.UpdateSessionModificationOptions
			Default Value: 
		Parameter 1:
			Name: outSessionModificationHandle
			Type: Epic.OnlineServices.Sessions.SessionModification
			Default Value: 
	Method: OnDestroySessionCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0212B380
		Ram Offset 0x18212c580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnEndSessionCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0212B420
		Ram Offset 0x18212c620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnJoinSessionAcceptedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0212B4C0
		Ram Offset 0x18212c6c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnJoinSessionCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0212B560
		Ram Offset 0x18212c760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryInvitesCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0212B600
		Ram Offset 0x18212c800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnRegisterPlayersCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0212B6A0
		Ram Offset 0x18212c8a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnRejectInviteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0212B740
		Ram Offset 0x18212c940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnSendInviteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0212B7E0
		Ram Offset 0x18212c9e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnSessionInviteAcceptedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0212B880
		Ram Offset 0x18212ca80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnSessionInviteReceivedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0212B920
		Ram Offset 0x18212cb20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnStartSessionCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0212B9C0
		Ram Offset 0x18212cbc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnUnregisterPlayersCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0212BA60
		Ram Offset 0x18212cc60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnUpdateSessionCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0212BB00
		Ram Offset 0x18212cd00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 