Type: HttpServiceReceiveThread


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.HttpServiceReceiveThread
	System.Void .ctor(System.String[] bindHosts)
		. = 18446744073709551614
		ulong local2 = 0
		System.Collections.Generic.List`1<ProjectM.Network.HttpServiceReceiveThread/Route> list = new System.Collections.Generic.List`1<ProjectM.Network.HttpServiceReceiveThread/Route>()

		list..ctor()
		this._RegexRoutes = list

		base..ctor()

		UnityEngine.Debug.Log("HttpService - Initializing!") //(Object message)
		this._UseSynchronousHandling = True
		System.Threading.WaitCallback waitCallback = new System.Threading.WaitCallback()

		waitCallback..ctor(this, {'HandleContext' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		this._handleContextCallback = waitCallback
		ulong local8 = 0

		ProjectM.ServerHostSettings serverHostSettings = ProjectM.SettingsManager.ServerHostSettings

		if (serverHostSettings != 0)
		    ProjectM.WebApiSettings webApiSettings = serverHostSettings.API

		    if (webApiSettings != 0)
		    else
		    endif
            

		    System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(local2) //(String value)

		    if (isNullOrWhiteSpace != False)
                goto INSN_181FA6E85
            endif
		    System.Collections.Generic.List`1<System.Net.IPAddress> list2 = new System.Collections.Generic.List`1<System.Net.IPAddress>()

		    list2..ctor()
		    System.Char[] local15 = new System.Char[3]

		    local15 = new System.Char[] {32, 44, 59}
		    System.Int32 1 = 1

		    System.String[] stringArray = local2.Split(local15, 1) //(Char[] separator, StringSplitOptions options)
		    System.Int32 length = stringArray.Length

		    if (local2 >= length)
                goto INSN_181FA6E6A
            endif
		    System.String string = stringArray[local2]

		    System.Boolean boolean = System.Net.IPAddress.TryParse(string, local2) //(String ipString, IPAddress& address)

		    if (boolean == False)
                goto INSN_181FA6E61
            endif

		    System.String string2 = System.String.Format("HttpService - Adding to Access List: {0}", local2) //(String format, Object arg0)

		    UnityEngine.Debug.Log(string2) //(Object message)

		    list2.Add(local2) //(T item)

		    INSN_181FA6E61:
		    local2 += 1

		    INSN_181FA6E6A:

		    if (list2 == 0)
                goto INSN_181FA6E85
            endif

		    if ( <= local2)
                goto INSN_181FA6E85
            endif
		    this._AccessList = list2

		    INSN_181FA6E85:
		    System.Net.HttpListener httpListener = new System.Net.HttpListener()

		    httpListener..ctor()
		    this._Listener = httpListener
		    System.Net.HttpListener _Listener = this._Listener

		    if (local2 < bindHosts.Length)

		        System.Net.HttpListenerPrefixCollection prefixes = _Listener.Prefixes
		        System.String string3 = bindHosts[local2]

		        prefixes.Add(string3) //(String uriPrefix)
		        System.String string4 = bindHosts[local2]

		        System.String string5 = string4.Replace("*", "localhost") //(String oldValue, String newValue)
		        System.Uri uri = new System.Uri()

		        uri..ctor(string5) //(String uriString)
		        System.Int32 16 = 16
		        System.Int32 1 = 1

		        System.String components = uri.GetComponents(16, 1) //(UriComponents components, UriFormat format)

		        this.AddRoutes(components) //(String basePath)
		        local2 += 1
		    endwhile
            
		    goto INSN_181FA70D2
            

		    this.IgnoreWriteExceptions = True
		    System.Net.HttpListener _Listener2 = this._Listener

		    _Listener2.Start()
		    this._IsRunning = True
		    System.Threading.ParameterizedThreadStart parameterizedThreadStart = new System.Threading.ParameterizedThreadStart()

		    parameterizedThreadStart..ctor(this, {'ReceiveLoop' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    System.Threading.Thread thread = new System.Threading.Thread()

		    thread..ctor(parameterizedThreadStart) //(ParameterizedThreadStart start)
		    this._ReceiveThread = thread
		    System.Threading.Thread _ReceiveThread = this._ReceiveThread

		    _ReceiveThread.IsBackground = True
		    System.Threading.Thread _ReceiveThread2 = this._ReceiveThread

		    _ReceiveThread2.Start()

		    UnityEngine.Debug.Log("HttpService - Receive Thread started.") //(Object message)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.HttpServiceReceiveThread
	System.Void Shutdown()
		ulong local2 = 0
		this._IsRunning = local2
		System.Net.HttpListener _Listener = this._Listener

		if (_Listener != 0)

		    _Listener.Abort()
		else
		endif
        

		if (constant5 != 0)
            goto INSN_181FA6AFC
        endif

		if (local8 == 0)
            goto INSN_181FA6A8B
        endif
		System.UInt32 local10 = local8 - 1

		INSN_181FA6A8B:

		if (local10 == 0)
            goto INSN_181FA6ABE
        endif

		System.Boolean boolean = local10.Join(0x7D0) //(Int32 millisecondsTimeout)

		if (local10 == 0)
            goto INSN_181FA6ABE
        endif

		local10.Abort()

		INSN_181FA6ABE:

		if (constant13 != 0)
            goto INSN_181FA6B07
        endif
		return

		INSN_181FA6AFC:

		INSN_181FA6B07:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.HttpServiceReceiveThread
	System.Void AddRoutes(System.String basePath)

		UnityEngine.Debug.Log("HttpService - Adding Routes") //(Object message)

		System.String string = System.String.Concat("^/", basePath, "metrics/?$") //(String str0, String str1, String str2)
		System.Text.RegularExpressions.Regex regex = new System.Text.RegularExpressions.Regex()

		regex..ctor(string) //(String pattern)
		ProjectM.Network.HttpServiceReceiveThread/RequestHandler requestHandler = new ProjectM.Network.HttpServiceReceiveThread/RequestHandler()

		requestHandler..ctor(this, {'OnPrometheusScrapeManual' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local10 = 0

		[instruction error - managed method being called is null]

		this.AddRoute()

		System.String string2 = System.String.Concat("^/", basePath, "console/v1") //(String str0, String str1, String str2)
		System.Text.RegularExpressions.Regex regex2 = new System.Text.RegularExpressions.Regex()

		regex2..ctor(string2) //(String pattern)
		ProjectM.Network.HttpServiceReceiveThread/RequestHandler requestHandler2 = new ProjectM.Network.HttpServiceReceiveThread/RequestHandler()

		requestHandler2..ctor(this, {'OnConsoleCommand' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		[instruction error - managed method being called is null]

		this.AddRoute()

		System.String string3 = System.String.Concat("^/", basePath, "api/message/v1$") //(String str0, String str1, String str2)
		System.Text.RegularExpressions.Regex regex3 = new System.Text.RegularExpressions.Regex()

		regex3..ctor(string3) //(String pattern)
		ProjectM.Network.HttpServiceReceiveThread/RequestHandler requestHandler3 = new ProjectM.Network.HttpServiceReceiveThread/RequestHandler()

		requestHandler3..ctor(this, {'OnApiMessage' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		[instruction error - managed method being called is null]

		this.AddRoute()

		System.String string4 = System.String.Concat("^/", basePath, "api/shutdown/v1$") //(String str0, String str1, String str2)
		System.Text.RegularExpressions.Regex regex4 = new System.Text.RegularExpressions.Regex()

		regex4..ctor(string4) //(String pattern)
		ProjectM.Network.HttpServiceReceiveThread/RequestHandler requestHandler4 = new ProjectM.Network.HttpServiceReceiveThread/RequestHandler()

		requestHandler4..ctor(this, {'OnApiShutdown' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		[instruction error - managed method being called is null]

		this.AddRoute()

		System.String string5 = System.String.Concat("^/", basePath, "api/save/v1$") //(String str0, String str1, String str2)
		System.Text.RegularExpressions.Regex regex5 = new System.Text.RegularExpressions.Regex()

		regex5..ctor(string5) //(String pattern)
		ProjectM.Network.HttpServiceReceiveThread/RequestHandler requestHandler5 = new ProjectM.Network.HttpServiceReceiveThread/RequestHandler()

		requestHandler5..ctor(this, {'OnApiSave' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local42 = 0

		[instruction error - managed method being called is null]

		this.AddRoute()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.HttpServiceReceiveThread
	System.Void AddRoute(ProjectM.Network.HttpServiceReceiveThread/Route route)
		System.Collections.Generic.List`1<ProjectM.Network.HttpServiceReceiveThread/Route> _RegexRoutes = this._RegexRoutes

		_RegexRoutes.Add()

		System.String string = System.String.Format()

		UnityEngine.Debug.Log(string) //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.HttpServiceReceiveThread
	System.Void OnApiSave(System.Net.HttpListenerContext context)

		this.SendOkResponse(context) //(HttpListenerContext context)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.HttpServiceReceiveThread
	System.Void OnApiShutdown(System.Net.HttpListenerContext context)

		ProjectM.Network.HttpService.ShutdownRequest shutdownRequest = ProjectM.Network.HttpService.HttpServiceUtils.ReadObject<ProjectM.Network.HttpService.ShutdownRequest>(context) //(HttpListenerContext context)

		this.SendOkResponse(context) //(HttpListenerContext context)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.HttpServiceReceiveThread
	System.Void OnConsoleCommand(System.Net.HttpListenerContext context)
		System.Net.HttpListenerRequest request = context.request
		System.Collections.Specialized.NameValueCollection query_string = request.query_string

		System.Int32 count = query_string.Count

		if (count != 0)

		    System.String string = query_string.Get("input") //(String name)

		    System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(string) //(String value)

		    if (isNullOrEmpty == False)
		        System.Action`1<System.String> consoleCommand = this.ConsoleCommand

		        consoleCommand.Invoke(string) //(T obj)
		        System.Net.HttpListenerRequest request2 = context.request

		        System.Net.IPEndPoint remoteEndPoint = request2.RemoteEndPoint

		        System.String string2 = System.String.Format("Got [API:ConsoleCommand] Input: {0} From: {1}", string, remoteEndPoint) //(String format, Object arg0, Object arg1)

		        UnityEngine.Debug.Log(string2) //(Object message)

		        this.SendOkResponse(context) //(HttpListenerContext context)
		        return
		    endif
            

		    this.SendBadRequest(context) //(HttpListenerContext context)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.HttpServiceReceiveThread
	System.Void OnApiMessage(System.Net.HttpListenerContext context)

		ProjectM.Network.HttpService.MessageRequest messageRequest = ProjectM.Network.HttpService.HttpServiceUtils.ReadObject<ProjectM.Network.HttpService.MessageRequest>(context) //(HttpListenerContext context)
		ProjectM.Network.HttpService.MessageResponse _MessageResponse = this._MessageResponse

		if (_MessageResponse == 0)
		    ProjectM.Network.HttpService.MessageResponse messageResponse = new ProjectM.Network.HttpService.MessageResponse()

		    messageResponse..ctor()
		    this._MessageResponse = messageResponse
		    ProjectM.Network.HttpService.MessageResponse _MessageResponse2 = this._MessageResponse
		endif
        
		_MessageResponse.result = True
		ProjectM.Network.HttpService.MessageResponse _MessageResponse3 = this._MessageResponse

		ProjectM.Network.HttpService.HttpServiceUtils.ObjectResponse<ProjectM.Network.HttpService.MessageResponse>(context, _MessageResponse3) //(HttpListenerContext context, T obj)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.HttpServiceReceiveThread
	System.Void HandleContext(System.Object context)
		ulong local2 = 0

		if (context != 0)

		    if (context == 0)
                goto INSN_181FA52FB
            endif
		endif
        

		this.HandleContext(local2) //(HttpListenerContext context)
		return

		INSN_181FA52FB:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.HttpServiceReceiveThread
	System.Void HandleContext(System.Net.HttpListenerContext context)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.Network.HttpServiceReceiveThread/Route> _RegexRoutes = this._RegexRoutes

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		T current = enumerator.current

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    System.Net.HttpListenerRequest request = context.request
		    System.String raw_url = request.raw_url

		    System.Boolean isMatch = current.IsMatch(raw_url) //(String input)

		    if (isMatch != False)
		        System.Net.HttpListenerRequest request2 = context.request

		        [instruction error - managed method being called is null]

		        if (isMatch != False)
		            System.Net.HttpListenerRequest request3 = context.request
		            System.Collections.Specialized.NameValueCollection query_string = request3.query_string

		            System.String string = query_string.Get("pretty") //(String name)
		            ulong local21 = 0

		            Newtonsoft.Json.Formatting sendFormatting = ProjectM.Network.HttpService.HttpServiceUtils.SendFormatting
		            System.Int32 local23 = sendFormatting.value__
		            System.Boolean local24 = string != 0

		            ProjectM.Network.HttpService.HttpServiceUtils.set_SendFormatting()

		            [instruction error - managed method being called is null]

		            ProjectM.Network.HttpService.HttpServiceUtils.set_SendFormatting()
		            local3 += 1

		            .SendBadRequest()
		            local3 += 1

		            if (local3 == 0)
                        goto INSN_181FA55F9
                    endif
		              = local3.

		            if (local3 != 0)
                        goto INSN_181FA5608
                    endif

		            INSN_181FA55F9:

		            INSN_181FA5608:
		            ulong local31 = 0

		            System.String string2 = System.String.Concat("Request handling error! Exception while handling: ", "[ERROR fetching end point path]", "
                    Context:", "Request handling error! Exception while handling: ") //(String str0, String str1, String str2, String str3)

		            UnityEngine.Debug.LogError(string2) //(Object message)

		            UnityEngine.Debug.LogException()

		            string.StatusCode = 500
		            local3 += 1
		        else
		            local3 += 1
		        endif
                

		        .Dispose()

		        if (local3 != 0)
                    goto INSN_181FA59EF
                endif

		        if (local3 == 0)
                    goto INSN_181FA575E
                endif
		        System.Int32 -1 = 4294967295

		        INSN_181FA575E:

		        if ( != 0)
                    goto INSN_181FA5869
                endif

		        if ( != 0)
                    goto INSN_181FA5879
                endif

		        System.String string3 = System.String.Concat()

		        UnityEngine.Debug.LogWarning(string3) //(Object message)

		        string3.StatusCode = 404
		        ulong local43 = 0

		        string3.SendChunked = local43

		        string3.CopyFrom(local43) //(HttpListenerResponse templateResponse)
		        ulong local45 = 0

		        string3.Close()

		        INSN_181FA5869:

		        INSN_181FA5879:
		          = local45.

		        System.String string4 = System.String.Concat("SendMethodNotAllowedResponse: ", local45) //(String str0, String str1)

		        UnityEngine.Debug.LogWarning(string4) //(Object message)

		        string4.StatusCode = 405
		        ulong local52 = 0

		        string4.SendChunked = local52

		        string4.CopyFrom(local52) //(HttpListenerResponse templateResponse)

		        string4.Close()

		        string4.Close()

		        if (local3 != 0)
                    goto INSN_181FA5A3B
                endif
		        return
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_181FA59EF:
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_181FA5A3B:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.HttpServiceReceiveThread
	System.Void SendOkResponse(System.Net.HttpListenerContext context)

		if (this._OkResponse == 0)
		    System.Net.HttpListenerResponse response = context.response
		    this._OkResponse = response

		    .StatusCode = 200
		    ulong local5 = 0

		    .SendChunked = local5
		endif
        
		System.Net.HttpListenerResponse response2 = context.response

		response2.CopyFrom()
		System.Net.HttpListenerResponse response3 = context.response

		response3.Close()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.HttpServiceReceiveThread
	System.Void SendNotFoundResponse(System.Net.HttpListenerContext context)
		System.Net.HttpListenerRequest request = context.request
		System.String raw_url = request.raw_url

		System.String string = System.String.Concat("SendNotFoundResponse: ", raw_url) //(String str0, String str1)

		UnityEngine.Debug.LogWarning(string) //(Object message)

		if (this._NotFoundResponse == 0)
		    System.Net.HttpListenerResponse response = context.response
		    this._NotFoundResponse = response
		    System.Net.HttpListenerResponse _NotFoundResponse = this._NotFoundResponse

		    _NotFoundResponse.StatusCode = 404
		    System.Net.HttpListenerResponse _NotFoundResponse2 = this._NotFoundResponse
		    ulong local12 = 0

		    _NotFoundResponse2.SendChunked = local12
		endif
        
		System.Net.HttpListenerResponse response2 = context.response
		System.Net.HttpListenerResponse _NotFoundResponse3 = this._NotFoundResponse

		response2.CopyFrom(_NotFoundResponse3) //(HttpListenerResponse templateResponse)
		System.Net.HttpListenerResponse response3 = context.response

		response3.Close()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.HttpServiceReceiveThread
	System.Void SendMethodNotAllowedResponse(System.Net.HttpListenerContext context)
		System.Net.HttpListenerRequest request = context.request
		System.String raw_url = request.raw_url

		System.String string = System.String.Concat("SendMethodNotAllowedResponse: ", raw_url) //(String str0, String str1)

		UnityEngine.Debug.LogWarning(string) //(Object message)

		if (this._MethodNotAllowedResponse == 0)
		    System.Net.HttpListenerResponse response = context.response
		    this._MethodNotAllowedResponse = response
		    System.Net.HttpListenerResponse _MethodNotAllowedResponse = this._MethodNotAllowedResponse

		    _MethodNotAllowedResponse.StatusCode = 405
		    System.Net.HttpListenerResponse _MethodNotAllowedResponse2 = this._MethodNotAllowedResponse
		    ulong local12 = 0

		    _MethodNotAllowedResponse2.SendChunked = local12
		endif
        
		System.Net.HttpListenerResponse response2 = context.response
		System.Net.HttpListenerResponse _MethodNotAllowedResponse3 = this._MethodNotAllowedResponse

		response2.CopyFrom(_MethodNotAllowedResponse3) //(HttpListenerResponse templateResponse)
		System.Net.HttpListenerResponse response3 = context.response

		response3.Close()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.HttpServiceReceiveThread
	System.Void SendBadRequest(System.Net.HttpListenerContext context)

		if (this._BadRequestResponse == 0)
		    System.Net.HttpListenerResponse response = context.response
		    this._BadRequestResponse = response

		    .StatusCode = 400
		    ulong local5 = 0

		    .SendChunked = local5
		endif
        
		System.Net.HttpListenerResponse response2 = context.response

		response2.CopyFrom()
		System.Net.HttpListenerResponse response3 = context.response

		response3.Close()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.HttpServiceReceiveThread
	System.Void SendForbiddenRequest(System.Net.HttpListenerContext context)

		if (this._ForbiddenRequestResponse == 0)
		    System.Net.HttpListenerResponse response = context.response
		    this._ForbiddenRequestResponse = response

		    .StatusCode = 403
		    ulong local5 = 0

		    .SendChunked = local5
		endif
        
		System.Net.HttpListenerResponse response2 = context.response

		response2.CopyFrom()
		System.Net.HttpListenerResponse response3 = context.response

		response3.Close()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.HttpServiceReceiveThread
	System.Void ReceiveLoop(System.Object state)
		ulong local3 = 0

		while (this._IsRunning != False)
		    System.Net.HttpListener _Listener = this._Listener

		    System.Net.HttpListenerContext context = _Listener.GetContext()

		    System.Boolean isAllowed = this.IsAllowed(context) //(HttpListenerContext context)

		    if (isAllowed != False)
		        System.Net.HttpListenerRequest request = context.request
		        System.String raw_url = request.raw_url
		        ProjectM.Network.HttpServiceReceiveThread.LastMessageReceived = raw_url
		        ulong local11 = 0

		        System.DateTime utcNow = System.DateTime.UtcNow

		        [instruction error - managed method being called is null]
		        ProjectM.Network.HttpServiceReceiveThread.LastMessageReceivedTicks = utcNow
		        ulong local14 = 0

		        if (this._UseSynchronousHandling == local14)
		            System.Threading.WaitCallback _handleContextCallback = this._handleContextCallback

		            System.Boolean boolean = System.Threading.ThreadPool.QueueUserWorkItem(_handleContextCallback, context) //(WaitCallback callBack, Object state)
		        else

		            this.HandleContext(context) //(HttpListenerContext context)
		        endif
                
		    endwhile
            
		    goto INSN_181FA65F3
            

		    this.SendForbiddenRequest(context) //(HttpListenerContext context)

		    [instruction error - managed method being called is null]

		    if (constant21 == 995)
                goto INSN_181FA64E9
            endif

		    [instruction error - managed method being called is null]

		    if (constant23 == 500)
                goto INSN_181FA64E9
            endif

		    [instruction error - managed method being called is null]

		    System.String string = System.String.Format()
		    ulong local21 = 0

		    UnityEngine.Debug.LogError(string) //(Object message)

		    INSN_181FA64E9:

		    System.String string2 = System.String.Format("ReceiveLoop Thread Aborted: {0}", local21) //(String format, Object arg0)
		    ulong local24 = 0

		    UnityEngine.Debug.Log(string2) //(Object message)

		    System.String string3 = System.String.Format("Http service error: {0}", local24) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string3) //(Object message)

		    INSN_181FA65F3:
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.HttpServiceReceiveThread
	System.Boolean IsAllowed(System.Net.HttpListenerContext context)
		System.Collections.Generic.List`1<System.Net.IPAddress> _AccessList = this._AccessList

		if (_AccessList != 0)

		    if ( > 0)
		        System.Net.HttpListenerRequest request = context.request

		        System.Net.IPEndPoint remoteEndPoint = request.RemoteEndPoint
		        System.Net.IPAddress m_Address = remoteEndPoint.m_Address
		        ulong local8 = 0
		        System.Collections.Generic.List`1<System.Net.IPAddress> _AccessList2 = this._AccessList
		        System.Int32 32 = 32

		        while (local8 < )
		            ulong local10 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            System.Collections.Generic.List`1<System.Net.IPAddress> _AccessList3 = this._AccessList
		            local8 += 1
		             += 8
		        endwhile
                
		        goto INSN_181FA5B39
                
		        System.Int64 local13 = 1

		        INSN_181FA5B39:
		        return local13
		    endif
            
		    System.Int64 local14 = 1
		    return local14
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.HttpServiceReceiveThread
	System.Void OnPrometheusScrapeManual(System.Net.HttpListenerContext context)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		System.Threading.Thread currentThread = System.Threading.Thread.CurrentThread

		System.Globalization.CultureInfo currentCulture = currentThread.CurrentCulture
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()
		this._PrometheusStringBuilder = stringBuilder
		ulong local9 = 0

		System.Threading.Thread currentThread2 = System.Threading.Thread.CurrentThread

		System.Globalization.CultureInfo currentCulture2 = currentThread2.CurrentCulture

		System.Object object = currentCulture2.Clone()
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local14 = 0

		if (object != 0)

		    [instruction error - managed method being called is null]

		    .NumberDecimalSeparator = "."
		    ulong local16 = 0

		    System.Threading.Thread currentThread3 = System.Threading.Thread.CurrentThread

		    currentThread3.set_CurrentCulture()
		    ulong local19 = 0

		    System.Text.StringBuilder stringBuilder2 = currentThread3.Clear()
		    System.Func`2<System.Text.StringBuilder,System.Boolean> tryBuildPrometheusResponse = this.TryBuildPrometheusResponse

		    System.Boolean boolean = tryBuildPrometheusResponse.Invoke(local19) //(T arg)

		    if (boolean != False)
		        System.Net.HttpListenerResponse response = context.response

		        response.StatusCode = 200
		        ulong local26 = 0

		        response.SendChunked = local26

		        response.ContentType = "text/plain; version=0.0.4"
		        ulong local28 = 0

		        System.Text.Encoding uTF8 = System.Text.Encoding.UTF8

		        System.String string = local28.ToString()

		        System.Byte[] bytes = uTF8.GetBytes(string) //(String s)
		        System.Int32 length = bytes.Length

		        response.ContentLength64 = length

		        System.IO.Stream outputStream = response.OutputStream
		        System.Int32 length2 = bytes.Length
		        ulong local38 = 0

		        outputStream.Write(bytes, local38, length2) //(Byte[] buffer, Int32 offset, Int32 count)

		        response.Close()
		    else

		        UnityEngine.Debug.LogWarning("Prometheus requested metrics, but we failed fetching them.") //(Object message)

		        UnityEngine.Debug.LogException()
		    endif
            
		    ulong local45 = 0

		    System.Threading.Thread currentThread4 = System.Threading.Thread.CurrentThread

		    currentThread4.CurrentCulture = currentCulture

		    if (local2 != 0)
                goto INSN_181FA62A5
            endif
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		endif
        
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181FA62A5:


