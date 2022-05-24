Type: Epic.OnlineServices.PlayerDataStorage.OnReadFileDataCallback:
	Base Class: 
		System.MulticastDelegate

	Interfaces:

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x002EDD50
		Ram Offset 0x1802ee950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: object
			Type: System.Object
			Default Value: 
		Parameter 1:
			Name: method
			Type: System.IntPtr
			Default Value: 
	Method: Invoke:
		Accessibility: Public
		Return Type: Epic.OnlineServices.PlayerDataStorage.ReadResult
		File Offset 0x01A24020
		Ram Offset 0x181a24c20
		Virtual Method Slot: 13

		Parameter 0:
			Name: data
			Type: Epic.OnlineServices.PlayerDataStorage.ReadFileDataCallbackInfo
			Default Value: 
	Method: BeginInvoke:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x0042F320
		Ram Offset 0x18042ff20
		Virtual Method Slot: 14

		Parameter 0:
			Name: data
			Type: Epic.OnlineServices.PlayerDataStorage.ReadFileDataCallbackInfo
			Default Value: 
		Parameter 1:
			Name: callback
			Type: System.AsyncCallback
			Default Value: 
		Parameter 2:
			Name: object
			Type: System.Object
			Default Value: 
	Method: EndInvoke:
		Accessibility: Public
		Return Type: Epic.OnlineServices.PlayerDataStorage.ReadResult
		File Offset 0x01544230
		Ram Offset 0x181544e30
		Virtual Method Slot: 15

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 