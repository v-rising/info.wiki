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
	Method: AcceptInvite:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02263B40
		Ram Offset 0x182264d40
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
		File Offset 0x02263C80
		Ram Offset 0x182264e80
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
		File Offset 0x02263DE0
		Ram Offset 0x182264fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Friends.GetFriendAtIndexOptions
			Default Value: 
	Method: GetFriendsCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02263EC0
		Ram Offset 0x1822650c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Friends.GetFriendsCountOptions
			Default Value: 
	Method: GetStatus:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Friends.FriendsStatus
		File Offset 0x02263F70
		Ram Offset 0x182265170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Friends.GetStatusOptions
			Default Value: 
	Method: QueryFriends:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02264340
		Ram Offset 0x182265540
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
		File Offset 0x02264480
		Ram Offset 0x182265680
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
		File Offset 0x022645C0
		Ram Offset 0x1822657c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: SendInvite:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02264630
		Ram Offset 0x182265830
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
		File Offset 0x02264020
		Ram Offset 0x182265220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnFriendsUpdateCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x022640C0
		Ram Offset 0x1822652c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryFriendsCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02264160
		Ram Offset 0x182265360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnRejectInviteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02264200
		Ram Offset 0x182265400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnSendInviteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x022642A0
		Ram Offset 0x1822654a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 