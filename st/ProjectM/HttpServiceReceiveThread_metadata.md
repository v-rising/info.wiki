Type: ProjectM.Network.HttpServiceReceiveThread:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.Network.HttpServiceReceiveThread/Route
		ProjectM.Network.HttpServiceReceiveThread/RequestHandler

	Static Field: LastMessageReceived
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: LastMessageReceivedTicks
		Type: System.Int64
		Offset in Defining Type: 0x8
		Has Default: False

	Field: _UseSynchronousHandling
		Type: System.Boolean
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _IsRunning
		Type: System.Boolean
		Offset in Defining Type: 0x11
		Has Default: False

	Field: _Listener
		Type: System.Net.HttpListener
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _handleContextCallback
		Type: System.Threading.WaitCallback
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _ReceiveThread
		Type: System.Threading.Thread
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _RegexRoutes
		Type: System.Collections.Generic.List`1<ProjectM.Network.HttpServiceReceiveThread/Route>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _AccessList
		Type: System.Collections.Generic.List`1<System.Net.IPAddress>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _OkResponse
		Type: System.Net.HttpListenerResponse
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _BadRequestResponse
		Type: System.Net.HttpListenerResponse
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _ForbiddenRequestResponse
		Type: System.Net.HttpListenerResponse
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _NotFoundResponse
		Type: System.Net.HttpListenerResponse
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _MethodNotAllowedResponse
		Type: System.Net.HttpListenerResponse
		Offset in Defining Type: 0x60
		Has Default: False

	Field: TryBuildPrometheusResponse
		Type: System.Func`2<System.Text.StringBuilder,System.Boolean>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: ConsoleCommand
		Type: System.Action`1<System.String>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: HandleConsoleCommand
		Type: System.Action`1<System.String>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: HandleSave
		Type: System.Action
		Offset in Defining Type: 0x80
		Has Default: False

	Field: HandleShutdown
		Type: System.Action
		Offset in Defining Type: 0x88
		Has Default: False

	Field: HandleMessage
		Type: System.Action`1<System.String>
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _MessageResponse
		Type: ProjectM.Network.HttpService.MessageResponse
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _PrometheusStringBuilder
		Type: System.Text.StringBuilder
		Offset in Defining Type: 0xA0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0487A280
		Ram Offset 0x18487ae80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bindHosts
			Type: System.String[]
			Default Value: 
	Method: Shutdown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0487A150
		Ram Offset 0x18487ad50
		Virtual Method Slot: 65535

	Method: AddRoutes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04878560
		Ram Offset 0x184879160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: basePath
			Type: System.String
			Default Value: 
	Method: AddRoute:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04878490
		Ram Offset 0x184879090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: route
			Type: ProjectM.Network.HttpServiceReceiveThread/Route
			Default Value: 
	Method: OnApiSave:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x048793F0
		Ram Offset 0x184879ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: System.Net.HttpListenerContext
			Default Value: 
	Method: OnApiShutdown:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04879400
		Ram Offset 0x18487a000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: System.Net.HttpListenerContext
			Default Value: 
	Method: OnConsoleCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04879480
		Ram Offset 0x18487a080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: System.Net.HttpListenerContext
			Default Value: 
	Method: OnApiMessage:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x048792D0
		Ram Offset 0x184879ed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: System.Net.HttpListenerContext
			Default Value: 
	Method: HandleContext:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04878A00
		Ram Offset 0x184879600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: System.Object
			Default Value: 
	Method: HandleContext:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04878A70
		Ram Offset 0x184879670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: System.Net.HttpListenerContext
			Default Value: 
	Method: SendOkResponse:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0487A0C0
		Ram Offset 0x18487acc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: System.Net.HttpListenerContext
			Default Value: 
	Method: SendNotFoundResponse:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04879FB0
		Ram Offset 0x18487abb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: System.Net.HttpListenerContext
			Default Value: 
	Method: SendMethodNotAllowedResponse:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04879EA0
		Ram Offset 0x18487aaa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: System.Net.HttpListenerContext
			Default Value: 
	Method: SendBadRequest:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04879D80
		Ram Offset 0x18487a980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: System.Net.HttpListenerContext
			Default Value: 
	Method: SendForbiddenRequest:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04879E10
		Ram Offset 0x18487aa10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: System.Net.HttpListenerContext
			Default Value: 
	Method: ReceiveLoop:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04879A20
		Ram Offset 0x18487a620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Object
			Default Value: 
	Method: IsAllowed:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x048791C0
		Ram Offset 0x184879dc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: System.Net.HttpListenerContext
			Default Value: 
	Method: OnPrometheusScrapeManual:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04879600
		Ram Offset 0x18487a200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: System.Net.HttpListenerContext
			Default Value: 