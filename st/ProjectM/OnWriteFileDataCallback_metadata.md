Type: Epic.OnlineServices.PlayerDataStorage.OnWriteFileDataCallback:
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
		Return Type: Epic.OnlineServices.PlayerDataStorage.WriteResult
		File Offset 0x0185AFA0
		Ram Offset 0x18185bba0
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
		File Offset 0x00787C00
		Ram Offset 0x180788800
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
		File Offset 0x015B6610
		Ram Offset 0x1815b7210
		Virtual Method Slot: 15

		Parameter 0:
			Name: outDataBuffer
			Type: System.Byte[]
			Default Value: 
		Parameter 1:
			Name: result
			Type: System.IAsyncResult
			Default Value: 