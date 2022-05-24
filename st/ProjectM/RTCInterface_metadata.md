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
	Method: AddNotifyDisconnected:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x04AFCB70
		Ram Offset 0x184afd770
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
		File Offset 0x04AFCCD0
		Ram Offset 0x184afd8d0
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
		File Offset 0x04AFCE30
		Ram Offset 0x184afda30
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
		File Offset 0x04AFCF70
		Ram Offset 0x184afdb70
		Virtual Method Slot: 65535

	Method: JoinRoom:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AFD000
		Ram Offset 0x184afdc00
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
		File Offset 0x04AFD140
		Ram Offset 0x184afdd40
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
		File Offset 0x04AFD5A0
		Ram Offset 0x184afe1a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifyParticipantStatusChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AFD610
		Ram Offset 0x184afe210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: SetRoomSetting:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04AFD680
		Ram Offset 0x184afe280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTC.SetRoomSettingOptions
			Default Value: 
	Method: SetSetting:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04AFD730
		Ram Offset 0x184afe330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTC.SetSettingOptions
			Default Value: 
	Method: OnBlockParticipantCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04AFD280
		Ram Offset 0x184afde80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnDisconnectedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04AFD320
		Ram Offset 0x184afdf20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnJoinRoomCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04AFD3C0
		Ram Offset 0x184afdfc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnLeaveRoomCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04AFD460
		Ram Offset 0x184afe060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnParticipantStatusChangedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04AFD500
		Ram Offset 0x184afe100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 