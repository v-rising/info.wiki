Type: ProjectM.Network.HttpService.HttpServiceUtils:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: _Serializer
		Type: Newtonsoft.Json.JsonSerializer
		Offset in Defining Type: 0x74D6EB8
		Has Default: False

	Method: get_SendFormatting:
		Accessibility: Public
		Return Type: Newtonsoft.Json.Formatting
		File Offset 0x01FA5FC0
		Ram Offset 0x181fa71c0
		Virtual Method Slot: 65535

	Method: set_SendFormatting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA6040
		Ram Offset 0x181fa7240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Newtonsoft.Json.Formatting
			Default Value: 
	Method: TryReadObject:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01E96780
		Ram Offset 0x181e97980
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
		File Offset 0x01E96270
		Ram Offset 0x181e97470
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
		File Offset 0x01E96460
		Ram Offset 0x181e97660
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
		File Offset 0x01E96310
		Ram Offset 0x181e97510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: System.Net.HttpListenerContext
			Default Value: 
	Method: SerializeObject:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E96520
		Ram Offset 0x181e97720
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
		File Offset 0x01E96150
		Ram Offset 0x181e97350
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
		File Offset 0x01FA5F70
		Ram Offset 0x181fa7170
		Virtual Method Slot: 65535
