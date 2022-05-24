Type: Epic.OnlineServices.UI.UIInterface:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: AcknowledgecorrelationidApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: AcknowledgeeventidApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: AddnotifydisplaysettingsupdatedApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: EventidInvalid
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: GetfriendsvisibleApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: GettogglefriendskeyApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: HidefriendsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: PrepresentApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: ReportkeyeventApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SetdisplaypreferenceApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SettogglefriendskeyApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: ShowfriendsApiLatest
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
	Method: AcknowledgeEventId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x01DC0580
		Ram Offset 0x181dc1780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.UI.AcknowledgeEventIdOptions
			Default Value: 
	Method: AddNotifyDisplaySettingsUpdated:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x01DC0630
		Ram Offset 0x181dc1830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.UI.AddNotifyDisplaySettingsUpdatedOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: notificationFn
			Type: Epic.OnlineServices.UI.OnDisplaySettingsUpdatedCallback
			Default Value: 
	Method: GetFriendsVisible:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01DC0790
		Ram Offset 0x181dc1990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.UI.GetFriendsVisibleOptions
			Default Value: 
	Method: GetNotificationLocationPreference:
		Accessibility: Public
		Return Type: Epic.OnlineServices.UI.NotificationLocation
		File Offset 0x01DC0860
		Ram Offset 0x181dc1a60
		Virtual Method Slot: 65535

	Method: GetToggleFriendsKey:
		Accessibility: Public
		Return Type: Epic.OnlineServices.UI.KeyCombination
		File Offset 0x01DC0870
		Ram Offset 0x181dc1a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.UI.GetToggleFriendsKeyOptions
			Default Value: 
	Method: HideFriends:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DC0920
		Ram Offset 0x181dc1b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.UI.HideFriendsOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.UI.OnHideFriendsCallback
			Default Value: 
	Method: IsValidKeyCombination:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01DC0A60
		Ram Offset 0x181dc1c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keyCombination
			Type: Epic.OnlineServices.UI.KeyCombination
			Default Value: 
	Method: RemoveNotifyDisplaySettingsUpdated:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DC0CC0
		Ram Offset 0x181dc1ec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: System.UInt64
			Default Value: 
	Method: SetDisplayPreference:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x01DC0D30
		Ram Offset 0x181dc1f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.UI.SetDisplayPreferenceOptions
			Default Value: 
	Method: SetToggleFriendsKey:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x01DC0DE0
		Ram Offset 0x181dc1fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.UI.SetToggleFriendsKeyOptions
			Default Value: 
	Method: ShowFriends:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DC0E90
		Ram Offset 0x181dc2090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.UI.ShowFriendsOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.UI.OnShowFriendsCallback
			Default Value: 
	Method: OnDisplaySettingsUpdatedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01DC0AE0
		Ram Offset 0x181dc1ce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnHideFriendsCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01DC0B80
		Ram Offset 0x181dc1d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnShowFriendsCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01DC0C20
		Ram Offset 0x181dc1e20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 