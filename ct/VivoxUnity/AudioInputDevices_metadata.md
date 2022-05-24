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
		File Offset 0x034844C0
		Ram Offset 0x1834856c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: client
			Type: VivoxUnity.VxClient
			Default Value: 
	Method: Finalize:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03483D60
		Ram Offset 0x183484f60
		Virtual Method Slot: 1

	Method: add_PropertyChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03484770
		Ram Offset 0x183485970
		Virtual Method Slot: 11

		Parameter 0:
			Name: value
			Type: System.ComponentModel.PropertyChangedEventHandler
			Default Value: 
	Method: remove_PropertyChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03484810
		Ram Offset 0x183485a10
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
		File Offset 0x03483930
		Ram Offset 0x183484b30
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
		File Offset 0x03483C70
		Ram Offset 0x183484e70
		Virtual Method Slot: 6

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 
	Method: set_VolumeAdjustment:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x034848B0
		Ram Offset 0x183485ab0
		Virtual Method Slot: 8

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: BeginRefresh:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x034837B0
		Ram Offset 0x1834849b0
		Virtual Method Slot: 9

		Parameter 0:
			Name: callback
			Type: System.AsyncCallback
			Default Value: 
	Method: EndRefresh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03483BD0
		Ram Offset 0x183484dd0
		Virtual Method Slot: 10

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 
	Method: OnEventMessageReceived:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x034840D0
		Ram Offset 0x1834852d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: HandleDeviceHotSwap:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03483F20
		Ram Offset 0x183485120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: HandleDeviceAudioProperties:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03483E30
		Ram Offset 0x183485030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: Clear:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03483B40
		Ram Offset 0x183484d40
		Virtual Method Slot: 65535

	Method: <HandleDeviceHotSwap>b__42_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03484390
		Ram Offset 0x183485590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 