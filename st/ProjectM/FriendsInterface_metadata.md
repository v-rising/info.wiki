Type: Epic.OnlineServices.Friends.FriendsInterface:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: AcceptinviteApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: AddnotifyfriendsupdateApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: GetfriendatindexApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: GetfriendscountApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: GetstatusApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: QueryfriendsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: RejectinviteApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SendinviteApiLatest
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
	Method: AcceptInvite:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048FAA20
		Ram Offset 0x1848fb620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Friends.AcceptInviteOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Friends.OnAcceptInviteCallback
			Default Value: 
	Method: AddNotifyFriendsUpdate:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x048FAB60
		Ram Offset 0x1848fb760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Friends.AddNotifyFriendsUpdateOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: friendsUpdateHandler
			Type: Epic.OnlineServices.Friends.OnFriendsUpdateCallback
			Default Value: 
	Method: GetFriendAtIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x048FACC0
		Ram Offset 0x1848fb8c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Friends.GetFriendAtIndexOptions
			Default Value: 
	Method: GetFriendsCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x048FADA0
		Ram Offset 0x1848fb9a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Friends.GetFriendsCountOptions
			Default Value: 
	Method: GetStatus:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Friends.FriendsStatus
		File Offset 0x048FAE50
		Ram Offset 0x1848fba50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Friends.GetStatusOptions
			Default Value: 
	Method: QueryFriends:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048FB220
		Ram Offset 0x1848fbe20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Friends.QueryFriendsOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Friends.OnQueryFriendsCallback
			Default Value: 
	Method: RejectInvite:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048FB360
		Ram Offset 0x1848fbf60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Friends.RejectInviteOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Friends.OnRejectInviteCallback
			Default Value: 
	Method: RemoveNotifyFriendsUpdate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048FB4A0
		Ram Offset 0x1848fc0a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: SendInvite:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048FB510
		Ram Offset 0x1848fc110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Friends.SendInviteOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Friends.OnSendInviteCallback
			Default Value: 
	Method: OnAcceptInviteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x048FAF00
		Ram Offset 0x1848fbb00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnFriendsUpdateCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x048FAFA0
		Ram Offset 0x1848fbba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryFriendsCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x048FB040
		Ram Offset 0x1848fbc40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnRejectInviteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x048FB0E0
		Ram Offset 0x1848fbce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnSendInviteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x048FB180
		Ram Offset 0x1848fbd80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 