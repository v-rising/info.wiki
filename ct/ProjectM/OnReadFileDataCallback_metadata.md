Type: Epic.OnlineServices.PlayerDataStorage.OnReadFileDataCallback:
	Base Class: 
		System.MulticastDelegate

	Interfaces:

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CC7C70
		Ram Offset 0x180cc8e70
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
		File Offset 0x035E0CC0
		Ram Offset 0x1835e1ec0
		Virtual Method Slot: 13

		Parameter 0:
			Name: data
			Type: Epic.OnlineServices.PlayerDataStorage.ReadFileDataCallbackInfo
			Default Value: 
	Method: BeginInvoke:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x00CC7850
		Ram Offset 0x180cc8a50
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
		File Offset 0x00CE9ED0
		Ram Offset 0x180ceb0d0
		Virtual Method Slot: 15

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 