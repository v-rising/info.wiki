Type: ProjectM.Network.HttpService.HttpServiceUtils:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: _Serializer
		Type: Newtonsoft.Json.JsonSerializer
		Offset in Defining Type: 0x7519CFC
		Has Default: False

	Method: get_SendFormatting:
		Accessibility: Public
		Return Type: Newtonsoft.Json.Formatting
		File Offset 0x0487A920
		Ram Offset 0x18487b520
		Virtual Method Slot: 65535

	Method: set_SendFormatting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0487A9A0
		Ram Offset 0x18487b5a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Newtonsoft.Json.Formatting
			Default Value: 
	Method: TryReadObject:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00086C60
		Ram Offset 0x180087860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: stream
			Type: System.IO.Stream
			Default Value: 
		Parameter 1:
			Name: encoding
			Type: System.Text.Encoding
			Default Value: 
		Parameter 2:
			Name: obj
			Type: T
			Default Value: 
		Parameter 3:
			Name: exc
			Type: System.Exception
			Default Value: 
	Method: ReadObject:
		Accessibility: Public
		Return Type: T
		File Offset 0x00086750
		Ram Offset 0x180087350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: stream
			Type: System.IO.Stream
			Default Value: 
		Parameter 1:
			Name: charSet
			Type: System.String
			Default Value: 
	Method: ReadObject:
		Accessibility: Private
		Return Type: T
		File Offset 0x00086940
		Ram Offset 0x180087540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: stream
			Type: System.IO.Stream
			Default Value: 
		Parameter 1:
			Name: encoding
			Type: System.Text.Encoding
			Default Value: 
	Method: ReadObject:
		Accessibility: Public
		Return Type: T
		File Offset 0x000867F0
		Ram Offset 0x1800873f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: System.Net.HttpListenerContext
			Default Value: 
	Method: SerializeObject:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00086A00
		Ram Offset 0x180087600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: stream
			Type: System.IO.Stream
			Default Value: 
		Parameter 1:
			Name: obj
			Type: T
			Default Value: 
	Method: ObjectResponse:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00086630
		Ram Offset 0x180087230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: System.Net.HttpListenerContext
			Default Value: 
		Parameter 1:
			Name: obj
			Type: T
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0487A8D0
		Ram Offset 0x18487b4d0
		Virtual Method Slot: 65535
