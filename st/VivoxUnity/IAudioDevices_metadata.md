Type: VivoxUnity.IAudioDevices:
	Base Class: 
		

	Interfaces:
		System.ComponentModel.INotifyPropertyChanged

	Method: get_AvailableDevices:
		Accessibility: Public
		Return Type: VivoxUnity.IReadOnlyDictionary`2<System.String, VivoxUnity.IAudioDevice>
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 0

	Method: BeginSetActiveDevice:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 1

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
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 2

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 
	Method: get_ActiveDevice:
		Accessibility: Public
		Return Type: VivoxUnity.IAudioDevice
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 3

	Method: set_VolumeAdjustment:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 4

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: BeginRefresh:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 5

		Parameter 0:
			Name: cb
			Type: System.AsyncCallback
			Default Value: 
	Method: EndRefresh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 6

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 