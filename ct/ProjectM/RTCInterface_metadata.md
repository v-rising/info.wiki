Type: Epic.OnlineServices.RTC.RTCInterface:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: AddnotifydisconnectedApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: AddnotifyparticipantstatuschangedApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: BlockparticipantApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: JoinroomApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: LeaveroomApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: ParticipantmetadataApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: ParticipantmetadataKeyMaxcharcount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 256

	Static Field: ParticipantmetadataValueMaxcharcount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 256

	Static Field: SetroomsettingApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SetsettingApiLatest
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
	Method: AddNotifyDisconnected:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x028F5500
		Ram Offset 0x1828f6700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTC.AddNotifyDisconnectedOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.RTC.OnDisconnectedCallback
			Default Value: 
	Method: AddNotifyParticipantStatusChanged:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x028F5660
		Ram Offset 0x1828f6860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTC.AddNotifyParticipantStatusChangedOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.RTC.OnParticipantStatusChangedCallback
			Default Value: 
	Method: BlockParticipant:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028F57C0
		Ram Offset 0x1828f69c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTC.BlockParticipantOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.RTC.OnBlockParticipantCallback
			Default Value: 
	Method: GetAudioInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface
		File Offset 0x028F5900
		Ram Offset 0x1828f6b00
		Virtual Method Slot: 65535

	Method: JoinRoom:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028F5990
		Ram Offset 0x1828f6b90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTC.JoinRoomOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.RTC.OnJoinRoomCallback
			Default Value: 
	Method: LeaveRoom:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028F5AD0
		Ram Offset 0x1828f6cd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTC.LeaveRoomOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.RTC.OnLeaveRoomCallback
			Default Value: 
	Method: RemoveNotifyDisconnected:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028F5F30
		Ram Offset 0x1828f7130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifyParticipantStatusChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028F5FA0
		Ram Offset 0x1828f71a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: SetRoomSetting:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x028F6010
		Ram Offset 0x1828f7210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTC.SetRoomSettingOptions
			Default Value: 
	Method: SetSetting:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x028F60C0
		Ram Offset 0x1828f72c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTC.SetSettingOptions
			Default Value: 
	Method: OnBlockParticipantCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x028F5C10
		Ram Offset 0x1828f6e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnDisconnectedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x028F5CB0
		Ram Offset 0x1828f6eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnJoinRoomCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x028F5D50
		Ram Offset 0x1828f6f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnLeaveRoomCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x028F5DF0
		Ram Offset 0x1828f6ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnParticipantStatusChangedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x028F5E90
		Ram Offset 0x1828f7090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 