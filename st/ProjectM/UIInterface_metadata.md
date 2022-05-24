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
	Method: AcknowledgeEventId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04784780
		Ram Offset 0x184785380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.UI.AcknowledgeEventIdOptions
			Default Value: 
	Method: AddNotifyDisplaySettingsUpdated:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x04784830
		Ram Offset 0x184785430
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
		File Offset 0x04784990
		Ram Offset 0x184785590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.UI.GetFriendsVisibleOptions
			Default Value: 
	Method: GetNotificationLocationPreference:
		Accessibility: Public
		Return Type: Epic.OnlineServices.UI.NotificationLocation
		File Offset 0x04784A60
		Ram Offset 0x184785660
		Virtual Method Slot: 65535

	Method: GetToggleFriendsKey:
		Accessibility: Public
		Return Type: Epic.OnlineServices.UI.KeyCombination
		File Offset 0x04784A70
		Ram Offset 0x184785670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.UI.GetToggleFriendsKeyOptions
			Default Value: 
	Method: HideFriends:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04784B20
		Ram Offset 0x184785720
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
		File Offset 0x04784C60
		Ram Offset 0x184785860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keyCombination
			Type: Epic.OnlineServices.UI.KeyCombination
			Default Value: 
	Method: RemoveNotifyDisplaySettingsUpdated:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04784EC0
		Ram Offset 0x184785ac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: System.UInt64
			Default Value: 
	Method: SetDisplayPreference:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04784F30
		Ram Offset 0x184785b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.UI.SetDisplayPreferenceOptions
			Default Value: 
	Method: SetToggleFriendsKey:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04784FE0
		Ram Offset 0x184785be0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.UI.SetToggleFriendsKeyOptions
			Default Value: 
	Method: ShowFriends:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04785090
		Ram Offset 0x184785c90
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
		File Offset 0x04784CE0
		Ram Offset 0x1847858e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnHideFriendsCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04784D80
		Ram Offset 0x184785980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnShowFriendsCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04784E20
		Ram Offset 0x184785a20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 