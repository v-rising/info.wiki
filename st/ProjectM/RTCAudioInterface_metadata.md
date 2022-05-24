Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: AddnotifyaudiobeforerenderApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: UnregisterplatformaudiouserApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SetaudiooutputsettingsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SetaudioinputsettingsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SendaudioApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: RegisterplatformaudiouserApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: GetaudiooutputdevicescountApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: GetaudiooutputdevicebyindexApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: GetaudioinputdevicescountApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: GetaudioinputdevicebyindexApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: AudiooutputdeviceinfoApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: AudioinputdeviceinfoApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: AudiobufferApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: AddnotifyparticipantupdatedApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: AddnotifyaudiooutputstateApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: AddnotifyaudioinputstateApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: AddnotifyaudiodeviceschangedApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: AddnotifyaudiobeforesendApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: UpdatereceivingApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: UpdatesendingApiLatest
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
	Method: AddNotifyAudioBeforeRender:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x04AFB280
		Ram Offset 0x184afbe80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTCAudio.AddNotifyAudioBeforeRenderOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.RTCAudio.OnAudioBeforeRenderCallback
			Default Value: 
	Method: AddNotifyAudioBeforeSend:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x04AFB3E0
		Ram Offset 0x184afbfe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTCAudio.AddNotifyAudioBeforeSendOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.RTCAudio.OnAudioBeforeSendCallback
			Default Value: 
	Method: AddNotifyAudioDevicesChanged:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x04AFB540
		Ram Offset 0x184afc140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTCAudio.AddNotifyAudioDevicesChangedOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.RTCAudio.OnAudioDevicesChangedCallback
			Default Value: 
	Method: AddNotifyAudioInputState:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x04AFB6A0
		Ram Offset 0x184afc2a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTCAudio.AddNotifyAudioInputStateOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.RTCAudio.OnAudioInputStateCallback
			Default Value: 
	Method: AddNotifyAudioOutputState:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x04AFB800
		Ram Offset 0x184afc400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTCAudio.AddNotifyAudioOutputStateOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.RTCAudio.OnAudioOutputStateCallback
			Default Value: 
	Method: AddNotifyParticipantUpdated:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x04AFB960
		Ram Offset 0x184afc560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTCAudio.AddNotifyParticipantUpdatedOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.RTCAudio.OnParticipantUpdatedCallback
			Default Value: 
	Method: GetAudioInputDeviceByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.RTCAudio.AudioInputDeviceInfo
		File Offset 0x04AFBAC0
		Ram Offset 0x184afc6c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTCAudio.GetAudioInputDeviceByIndexOptions
			Default Value: 
	Method: GetAudioInputDevicesCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x04AFBBA0
		Ram Offset 0x184afc7a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTCAudio.GetAudioInputDevicesCountOptions
			Default Value: 
	Method: GetAudioOutputDeviceByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.RTCAudio.AudioOutputDeviceInfo
		File Offset 0x04AFBC50
		Ram Offset 0x184afc850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTCAudio.GetAudioOutputDeviceByIndexOptions
			Default Value: 
	Method: GetAudioOutputDevicesCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x04AFBD30
		Ram Offset 0x184afc930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTCAudio.GetAudioOutputDevicesCountOptions
			Default Value: 
	Method: RegisterPlatformAudioUser:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04AFC2E0
		Ram Offset 0x184afcee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTCAudio.RegisterPlatformAudioUserOptions
			Default Value: 
	Method: RemoveNotifyAudioBeforeRender:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AFC390
		Ram Offset 0x184afcf90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifyAudioBeforeSend:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AFC400
		Ram Offset 0x184afd000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifyAudioDevicesChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AFC470
		Ram Offset 0x184afd070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifyAudioInputState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AFC4E0
		Ram Offset 0x184afd0e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifyAudioOutputState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AFC550
		Ram Offset 0x184afd150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifyParticipantUpdated:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AFC5C0
		Ram Offset 0x184afd1c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: SendAudio:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04AFC630
		Ram Offset 0x184afd230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTCAudio.SendAudioOptions
			Default Value: 
	Method: SetAudioInputSettings:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04AFC6E0
		Ram Offset 0x184afd2e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTCAudio.SetAudioInputSettingsOptions
			Default Value: 
	Method: SetAudioOutputSettings:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04AFC790
		Ram Offset 0x184afd390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTCAudio.SetAudioOutputSettingsOptions
			Default Value: 
	Method: UnregisterPlatformAudioUser:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04AFC840
		Ram Offset 0x184afd440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTCAudio.UnregisterPlatformAudioUserOptions
			Default Value: 
	Method: UpdateReceiving:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AFC8F0
		Ram Offset 0x184afd4f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTCAudio.UpdateReceivingOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.RTCAudio.OnUpdateReceivingCallback
			Default Value: 
	Method: UpdateSending:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AFCA30
		Ram Offset 0x184afd630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTCAudio.UpdateSendingOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.RTCAudio.OnUpdateSendingCallback
			Default Value: 
	Method: OnAudioBeforeRenderCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04AFBDE0
		Ram Offset 0x184afc9e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnAudioBeforeSendCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04AFBE80
		Ram Offset 0x184afca80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnAudioDevicesChangedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04AFBF20
		Ram Offset 0x184afcb20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnAudioInputStateCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04AFBFC0
		Ram Offset 0x184afcbc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnAudioOutputStateCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04AFC060
		Ram Offset 0x184afcc60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnParticipantUpdatedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04AFC100
		Ram Offset 0x184afcd00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnUpdateReceivingCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04AFC1A0
		Ram Offset 0x184afcda0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnUpdateSendingCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04AFC240
		Ram Offset 0x184afce40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 