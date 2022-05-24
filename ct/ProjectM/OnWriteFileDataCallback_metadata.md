Type: Epic.OnlineServices.PlayerDataStorage.OnWriteFileDataCallback:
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
		Return Type: Epic.OnlineServices.PlayerDataStorage.WriteResult
		File Offset 0x02FB5990
		Ram Offset 0x182fb6b90
		Virtual Method Slot: 13

		Parameter 0:
			Name: data
			Type: Epic.OnlineServices.PlayerDataStorage.WriteFileDataCallbackInfo
			Default Value: 
		Parameter 1:
			Name: outDataBuffer
			Type: System.Byte[]
			Default Value: 
	Method: BeginInvoke:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x01CEFE80
		Ram Offset 0x181cf1080
		Virtual Method Slot: 14

		Parameter 0:
			Name: data
			Type: Epic.OnlineServices.PlayerDataStorage.WriteFileDataCallbackInfo
			Default Value: 
		Parameter 1:
			Name: outDataBuffer
			Type: System.Byte[]
			Default Value: 
		Parameter 2:
			Name: callback
			Type: System.AsyncCallback
			Default Value: 
		Parameter 3:
			Name: object
			Type: System.Object
			Default Value: 
	Method: EndInvoke:
		Accessibility: Public
		Return Type: Epic.OnlineServices.PlayerDataStorage.WriteResult
		File Offset 0x02FD1930
		Ram Offset 0x182fd2b30
		Virtual Method Slot: 15

		Parameter 0:
			Name: outDataBuffer
			Type: System.Byte[]
			Default Value: 
		Parameter 1:
			Name: result
			Type: System.IAsyncResult
			Default Value: 