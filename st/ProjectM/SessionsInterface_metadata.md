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
	Method: AddNotifyJoinSessionAccepted:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x048D0EE0
		Ram Offset 0x1848d1ae0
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
		File Offset 0x048D1040
		Ram Offset 0x1848d1c40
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
		File Offset 0x048D11A0
		Ram Offset 0x1848d1da0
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
		File Offset 0x048D1300
		Ram Offset 0x1848d1f00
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
		File Offset 0x048D13F0
		Ram Offset 0x1848d1ff0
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
		File Offset 0x048D14E0
		Ram Offset 0x1848d20e0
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
		File Offset 0x048D15D0
		Ram Offset 0x1848d21d0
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
		File Offset 0x048D16C0
		Ram Offset 0x1848d22c0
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
		File Offset 0x048D17B0
		Ram Offset 0x1848d23b0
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
		File Offset 0x048D18A0
		Ram Offset 0x1848d24a0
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
		File Offset 0x048D19E0
		Ram Offset 0x1848d25e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.DumpSessionStateOptions
			Default Value: 
	Method: EndSession:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D1A90
		Ram Offset 0x1848d2690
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
		File Offset 0x048D1BD0
		Ram Offset 0x1848d27d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.GetInviteCountOptions
			Default Value: 
	Method: GetInviteIdByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x048D1C80
		Ram Offset 0x1848d2880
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
		File Offset 0x048D1D80
		Ram Offset 0x1848d2980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.IsUserInSessionOptions
			Default Value: 
	Method: JoinSession:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D1E30
		Ram Offset 0x1848d2a30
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
		File Offset 0x048D2790
		Ram Offset 0x1848d3390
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
		File Offset 0x048D28D0
		Ram Offset 0x1848d34d0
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
		File Offset 0x048D2A10
		Ram Offset 0x1848d3610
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
		File Offset 0x048D2B50
		Ram Offset 0x1848d3750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifySessionInviteAccepted:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D2BC0
		Ram Offset 0x1848d37c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifySessionInviteReceived:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D2C30
		Ram Offset 0x1848d3830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: SendInvite:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D2CA0
		Ram Offset 0x1848d38a0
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
		File Offset 0x048D2DE0
		Ram Offset 0x1848d39e0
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
		File Offset 0x048D2F20
		Ram Offset 0x1848d3b20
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
		File Offset 0x048D3150
		Ram Offset 0x1848d3d50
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
		File Offset 0x048D3060
		Ram Offset 0x1848d3c60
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
		File Offset 0x048D1F70
		Ram Offset 0x1848d2b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnEndSessionCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x048D2010
		Ram Offset 0x1848d2c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnJoinSessionAcceptedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x048D20B0
		Ram Offset 0x1848d2cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnJoinSessionCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x048D2150
		Ram Offset 0x1848d2d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryInvitesCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x048D21F0
		Ram Offset 0x1848d2df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnRegisterPlayersCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x048D2290
		Ram Offset 0x1848d2e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnRejectInviteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x048D2330
		Ram Offset 0x1848d2f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnSendInviteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x048D23D0
		Ram Offset 0x1848d2fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnSessionInviteAcceptedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x048D2470
		Ram Offset 0x1848d3070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnSessionInviteReceivedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x048D2510
		Ram Offset 0x1848d3110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnStartSessionCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x048D25B0
		Ram Offset 0x1848d31b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnUnregisterPlayersCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x048D2650
		Ram Offset 0x1848d3250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnUpdateSessionCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x048D26F0
		Ram Offset 0x1848d32f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 