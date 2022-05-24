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
		File Offset 0x03483BC0
		Ram Offset 0x183484dc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gain
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03485790
		Ram Offset 0x183486990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: client
			Type: VivoxUnity.VxClient
			Default Value: 
	Method: Finalize:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03485030
		Ram Offset 0x183486230
		Virtual Method Slot: 1

	Method: add_PropertyChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03485A40
		Ram Offset 0x183486c40
		Virtual Method Slot: 11

		Parameter 0:
			Name: value
			Type: System.ComponentModel.PropertyChangedEventHandler
			Default Value: 
	Method: remove_PropertyChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03485AE0
		Ram Offset 0x183486ce0
		Virtual Method Slot: 12

		Parameter 0:
			Name: value
			Type: System.ComponentModel.PropertyChangedEventHandler
			Default Value: 
	Method: get_ActiveDevice:
		Accessibility: Public
		Return Type: VivoxUnity.IAudioDevice
		File Offset 0x00C74620
		Ram Offset 0x180c75820
		Virtual Method Slot: 7

	Method: get_AvailableDevices:
		Accessibility: Public
		Return Type: VivoxUnity.IReadOnlyDictionary`2<System.String, VivoxUnity.IAudioDevice>
		File Offset 0x00C829B0
		Ram Offset 0x180c83bb0
		Virtual Method Slot: 4

	Method: BeginSetActiveDevice:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x03484C10
		Ram Offset 0x183485e10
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
		File Offset 0x03484F40
		Ram Offset 0x183486140
		Virtual Method Slot: 6

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 
	Method: set_VolumeAdjustment:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03485B80
		Ram Offset 0x183486d80
		Virtual Method Slot: 8

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: BeginRefresh:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x03484A90
		Ram Offset 0x183485c90
		Virtual Method Slot: 9

		Parameter 0:
			Name: callback
			Type: System.AsyncCallback
			Default Value: 
	Method: EndRefresh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03484EA0
		Ram Offset 0x1834860a0
		Virtual Method Slot: 10

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 
	Method: OnEventMessageReceived:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x034853A0
		Ram Offset 0x1834865a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: HandleDeviceHotSwap:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x034851F0
		Ram Offset 0x1834863f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: HandleDeviceAudioProperties:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03485100
		Ram Offset 0x183486300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: Clear:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03484E20
		Ram Offset 0x183486020
		Virtual Method Slot: 65535

	Method: <HandleDeviceHotSwap>b__42_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03485660
		Ram Offset 0x183486860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 