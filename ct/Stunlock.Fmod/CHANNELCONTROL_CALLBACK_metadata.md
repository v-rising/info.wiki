Type: FMOD.CHANNELCONTROL_CALLBACK:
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
		Return Type: FMOD.RESULT
		File Offset 0x02FD14D0
		Ram Offset 0x182fd26d0
		Virtual Method Slot: 13

		Parameter 0:
			Name: channelcontrol
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: controltype
			Type: FMOD.CHANNELCONTROL_TYPE
			Default Value: 
		Parameter 2:
			Name: callbacktype
			Type: FMOD.CHANNELCONTROL_CALLBACK_TYPE
			Default Value: 
		Parameter 3:
			Name: commanddata1
			Type: System.IntPtr
			Default Value: 
		Parameter 4:
			Name: commanddata2
			Type: System.IntPtr
			Default Value: 
	Method: BeginInvoke:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x02FD13C0
		Ram Offset 0x182fd25c0
		Virtual Method Slot: 14

		Parameter 0:
			Name: channelcontrol
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: controltype
			Type: FMOD.CHANNELCONTROL_TYPE
			Default Value: 
		Parameter 2:
			Name: callbacktype
			Type: FMOD.CHANNELCONTROL_CALLBACK_TYPE
			Default Value: 
		Parameter 3:
			Name: commanddata1
			Type: System.IntPtr
			Default Value: 
		Parameter 4:
			Name: commanddata2
			Type: System.IntPtr
			Default Value: 
		Parameter 5:
			Name: callback
			Type: System.AsyncCallback
			Default Value: 
		Parameter 6:
			Name: object
			Type: System.Object
			Default Value: 
	Method: EndInvoke:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x00CE9ED0
		Ram Offset 0x180ceb0d0
		Virtual Method Slot: 15

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 