Type: VivoxUnity.Private.AudioOutputDevices:
	Base Class: 
		System.Object

	Interfaces:
		VivoxUnity.IAudioDevices
		System.ComponentModel.INotifyPropertyChanged

	Nested Types:
		VivoxUnity.Private.AudioOutputDevices/<>c__DisplayClass31_0
		VivoxUnity.Private.AudioOutputDevices/<>c__DisplayClass35_0
		VivoxUnity.Private.AudioOutputDevices/<>c__DisplayClass39_0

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

	Field: _volumeAdjustment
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
		File Offset 0x01964360
		Ram Offset 0x181964f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: client
			Type: VivoxUnity.VxClient
			Default Value: 
	Method: Finalize:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01963C00
		Ram Offset 0x181964800
		Virtual Method Slot: 1

	Method: add_PropertyChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01964610
		Ram Offset 0x181965210
		Virtual Method Slot: 11

		Parameter 0:
			Name: value
			Type: System.ComponentModel.PropertyChangedEventHandler
			Default Value: 
	Method: remove_PropertyChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x019646B0
		Ram Offset 0x1819652b0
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
		File Offset 0x019637E0
		Ram Offset 0x1819643e0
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
		File Offset 0x01963B10
		Ram Offset 0x181964710
		Virtual Method Slot: 6

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 
	Method: set_VolumeAdjustment:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01964750
		Ram Offset 0x181965350
		Virtual Method Slot: 8

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: BeginRefresh:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x01963660
		Ram Offset 0x181964260
		Virtual Method Slot: 9

		Parameter 0:
			Name: callback
			Type: System.AsyncCallback
			Default Value: 
	Method: EndRefresh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01963A70
		Ram Offset 0x181964670
		Virtual Method Slot: 10

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 
	Method: OnEventMessageReceived:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01963F70
		Ram Offset 0x181964b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: HandleDeviceHotSwap:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01963DC0
		Ram Offset 0x1819649c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: HandleDeviceAudioProperties:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01963CD0
		Ram Offset 0x1819648d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: Clear:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x019639F0
		Ram Offset 0x1819645f0
		Virtual Method Slot: 65535

	Method: <HandleDeviceHotSwap>b__42_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01964230
		Ram Offset 0x181964e30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 