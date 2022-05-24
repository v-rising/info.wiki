Type: VivoxUnity.Private.AudioInputDevices:
	Base Class: 
		System.Object

	Interfaces:
		VivoxUnity.IAudioDevices
		System.ComponentModel.INotifyPropertyChanged

	Nested Types:
		VivoxUnity.Private.AudioInputDevices/<>c__DisplayClass31_0
		VivoxUnity.Private.AudioInputDevices/<>c__DisplayClass35_0
		VivoxUnity.Private.AudioInputDevices/<>c__DisplayClass39_0

	Field: DefaultSystemDevice
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: DefaultCommunicationDevice
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _defaultSystemDevice
		Type: VivoxUnity.Private.AudioDevice
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _defaultCommunicationDevice
		Type: VivoxUnity.Private.AudioDevice
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _currentSystemDevice
		Type: VivoxUnity.Private.AudioDevice
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _currentCommunicationDevice
		Type: VivoxUnity.Private.AudioDevice
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _activeDevice
		Type: VivoxUnity.Private.AudioDevice
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _effectiveDevice
		Type: VivoxUnity.Private.AudioDevice
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _audioGain
		Type: System.Int32
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _muted
		Type: System.Boolean
		Offset in Defining Type: 0x54
		Has Default: False

	Field: _deviceEnergy
		Type: System.Double
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _client
		Type: VivoxUnity.VxClient
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _devices
		Type: VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IAudioDevice,VivoxUnity.Private.AudioDevice>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: PropertyChanged
		Type: System.ComponentModel.PropertyChangedEventHandler
		Offset in Defining Type: 0x70
		Has Default: False

	Method: ConvertGain:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x01962790
		Ram Offset 0x181963390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gain
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01963090
		Ram Offset 0x181963c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: client
			Type: VivoxUnity.VxClient
			Default Value: 
	Method: Finalize:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01962930
		Ram Offset 0x181963530
		Virtual Method Slot: 1

	Method: add_PropertyChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01963340
		Ram Offset 0x181963f40
		Virtual Method Slot: 11

		Parameter 0:
			Name: value
			Type: System.ComponentModel.PropertyChangedEventHandler
			Default Value: 
	Method: remove_PropertyChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x019633E0
		Ram Offset 0x181963fe0
		Virtual Method Slot: 12

		Parameter 0:
			Name: value
			Type: System.ComponentModel.PropertyChangedEventHandler
			Default Value: 
	Method: get_ActiveDevice:
		Accessibility: Public
		Return Type: VivoxUnity.IAudioDevice
		File Offset 0x0010D660
		Ram Offset 0x18010e260
		Virtual Method Slot: 7

	Method: get_AvailableDevices:
		Accessibility: Public
		Return Type: VivoxUnity.IReadOnlyDictionary`2<System.String, VivoxUnity.IAudioDevice>
		File Offset 0x0087E8A0
		Ram Offset 0x18087f4a0
		Virtual Method Slot: 4

	Method: BeginSetActiveDevice:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x01962500
		Ram Offset 0x181963100
		Virtual Method Slot: 5

		Parameter 0:
			Name: device
			Type: VivoxUnity.IAudioDevice
			Default Value: 
		Parameter 1:
			Name: callback
			Type: System.AsyncCallback
			Default Value: 
	Method: EndSetActiveDevice:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01962840
		Ram Offset 0x181963440
		Virtual Method Slot: 6

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 
	Method: set_VolumeAdjustment:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01963480
		Ram Offset 0x181964080
		Virtual Method Slot: 8

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: BeginRefresh:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x01962380
		Ram Offset 0x181962f80
		Virtual Method Slot: 9

		Parameter 0:
			Name: callback
			Type: System.AsyncCallback
			Default Value: 
	Method: EndRefresh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x019627A0
		Ram Offset 0x1819633a0
		Virtual Method Slot: 10

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 
	Method: OnEventMessageReceived:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01962CA0
		Ram Offset 0x1819638a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: HandleDeviceHotSwap:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01962AF0
		Ram Offset 0x1819636f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: HandleDeviceAudioProperties:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01962A00
		Ram Offset 0x181963600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: Clear:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01962710
		Ram Offset 0x181963310
		Virtual Method Slot: 65535

	Method: <HandleDeviceHotSwap>b__42_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01962F60
		Ram Offset 0x181963b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 