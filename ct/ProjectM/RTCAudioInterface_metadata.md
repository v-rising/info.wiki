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
	Method: AddNotifyAudioBeforeRender:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x028F3C10
		Ram Offset 0x1828f4e10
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
		File Offset 0x028F3D70
		Ram Offset 0x1828f4f70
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
		File Offset 0x028F3ED0
		Ram Offset 0x1828f50d0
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
		File Offset 0x028F4030
		Ram Offset 0x1828f5230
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
		File Offset 0x028F4190
		Ram Offset 0x1828f5390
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
		File Offset 0x028F42F0
		Ram Offset 0x1828f54f0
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
		File Offset 0x028F4450
		Ram Offset 0x1828f5650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTCAudio.GetAudioInputDeviceByIndexOptions
			Default Value: 
	Method: GetAudioInputDevicesCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x028F4530
		Ram Offset 0x1828f5730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTCAudio.GetAudioInputDevicesCountOptions
			Default Value: 
	Method: GetAudioOutputDeviceByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.RTCAudio.AudioOutputDeviceInfo
		File Offset 0x028F45E0
		Ram Offset 0x1828f57e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTCAudio.GetAudioOutputDeviceByIndexOptions
			Default Value: 
	Method: GetAudioOutputDevicesCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x028F46C0
		Ram Offset 0x1828f58c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTCAudio.GetAudioOutputDevicesCountOptions
			Default Value: 
	Method: RegisterPlatformAudioUser:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x028F4C70
		Ram Offset 0x1828f5e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTCAudio.RegisterPlatformAudioUserOptions
			Default Value: 
	Method: RemoveNotifyAudioBeforeRender:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028F4D20
		Ram Offset 0x1828f5f20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifyAudioBeforeSend:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028F4D90
		Ram Offset 0x1828f5f90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifyAudioDevicesChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028F4E00
		Ram Offset 0x1828f6000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifyAudioInputState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028F4E70
		Ram Offset 0x1828f6070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifyAudioOutputState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028F4EE0
		Ram Offset 0x1828f60e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifyParticipantUpdated:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028F4F50
		Ram Offset 0x1828f6150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: SendAudio:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x028F4FC0
		Ram Offset 0x1828f61c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTCAudio.SendAudioOptions
			Default Value: 
	Method: SetAudioInputSettings:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x028F5070
		Ram Offset 0x1828f6270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTCAudio.SetAudioInputSettingsOptions
			Default Value: 
	Method: SetAudioOutputSettings:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x028F5120
		Ram Offset 0x1828f6320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTCAudio.SetAudioOutputSettingsOptions
			Default Value: 
	Method: UnregisterPlatformAudioUser:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x028F51D0
		Ram Offset 0x1828f63d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTCAudio.UnregisterPlatformAudioUserOptions
			Default Value: 
	Method: UpdateReceiving:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028F5280
		Ram Offset 0x1828f6480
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
		File Offset 0x028F53C0
		Ram Offset 0x1828f65c0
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
		File Offset 0x028F4770
		Ram Offset 0x1828f5970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnAudioBeforeSendCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x028F4810
		Ram Offset 0x1828f5a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnAudioDevicesChangedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x028F48B0
		Ram Offset 0x1828f5ab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnAudioInputStateCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x028F4950
		Ram Offset 0x1828f5b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnAudioOutputStateCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x028F49F0
		Ram Offset 0x1828f5bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnParticipantUpdatedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x028F4A90
		Ram Offset 0x1828f5c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnUpdateReceivingCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x028F4B30
		Ram Offset 0x1828f5d30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnUpdateSendingCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x028F4BD0
		Ram Offset 0x1828f5dd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 