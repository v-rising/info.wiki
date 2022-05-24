Type: FMOD.SOUND_PCMSETPOS_CALLBACK:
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
		Return Type: FMOD.RESULT
		File Offset 0x015DDA00
		Ram Offset 0x1815de600
		Virtual Method Slot: 13

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: subsound
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: position
			Type: System.UInt32
			Default Value: 
		Parameter 3:
			Name: postype
			Type: FMOD.TIMEUNIT
			Default Value: 
	Method: BeginInvoke:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x015DD910
		Ram Offset 0x1815de510
		Virtual Method Slot: 14

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: subsound
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: position
			Type: System.UInt32
			Default Value: 
		Parameter 3:
			Name: postype
			Type: FMOD.TIMEUNIT
			Default Value: 
		Parameter 4:
			Name: callback
			Type: System.AsyncCallback
			Default Value: 
		Parameter 5:
			Name: object
			Type: System.Object
			Default Value: 
	Method: EndInvoke:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x01544230
		Ram Offset 0x181544e30
		Virtual Method Slot: 15

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 