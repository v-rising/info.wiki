Type: ServerWebAPISystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerWebAPISystem
	System.Void OnCreate()

		GameVersion gameVersion = GameVersionUtils.GetGameVersion()
		System.Int32 revision = gameVersion.Revision
		this._GameVersion.Revision = revision
		System.Collections.Concurrent.ConcurrentQueue`1<System.String> concurrentQueue = new System.Collections.Concurrent.ConcurrentQueue`1<System.String>()

		concurrentQueue..ctor()
		this._ConsoleCommands = concurrentQueue
		ulong local6 = 0

		System.TimeSpan timeSpan = System.TimeSpan.FromSeconds(local6) //(Double value)
		System.Int32 96 = 96

		..ctor(True, "VRisingServer", 2, local24, timeSpan, local23, local22, local21, local20, local19, local18, local17, local16, local15, local14, local13, local12, local11, local10) //(Boolean enabled, String baseContextName, Int32 snapshotCapacity, Int32 snapshotListenerCapacity, TimeSpan snapshotInterval, Int32 contextCapacity, Int32 gaugeCapacity, Int32 performanceCounterCapacity, Int32 counterCapacity, Int32 counterSetItemCapacity, Int32 meterCapacity, Int32 meterSetItemCapacity, Int32 histogramCapacity_Uniform, Int32 histogramCapacity_Exponential, Int32 histogramCapacity_SlidingWindow, Int32 timerCapacity_Uniform, Int32 timerCapacity_Exponential, Int32 timerCapacity_SlidingWindow, UInt32 individualReservoirSize)
		System.Action`1<System.String> action = new System.Action`1<System.String>()
		ulong local26 = 0

		action..ctor(local26, {'Log' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Action`1<System.String> action2 = new System.Action`1<System.String>()
		ulong local28 = 0

		action2..ctor(local28, {'LogWarning' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Action`1<System.String> action3 = new System.Action`1<System.String>()
		ulong local30 = 0

		action3..ctor(local30, {'LogError' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		StunMetrics.MetricsLogger.InitializeLogging(action, action2, action3) //(Action`1 logDebug, Action`1 logWarning, Action`1 logError)

		StunMetrics.Metric.Initialize()
		ulong local39 = 0

		ProjectM.Metrics.InitializeMetrics()
		ulong local40 = 0

		StunMetrics.Reporting.ReportingAPI reports = StunMetrics.Metric.Reports
		StunMetrics.Reporting.ReportSnapshotDelegate reportSnapshotDelegate = new StunMetrics.Reporting.ReportSnapshotDelegate()
		ulong local44 = 0

		reportSnapshotDelegate..ctor(local44, {'OnMetricSnapshot' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		StunMetrics.DataId dataId = .AddSnapshotListener()
		System.Byte generation = dataId.Generation
		this._MetricListenerId.Generation = generation

		this.SetupWebAPI()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerWebAPISystem
	System.Void OnDestroy()
		  = .

		.Destroy()
		ProjectM.Network.HttpServiceReceiveThread _HttpReceiveService = this._HttpReceiveService

		if (_HttpReceiveService != 0)

		    _HttpReceiveService.Shutdown()
		endif
        
		this._HttpReceiveService = 0
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerWebAPISystem
	System.Void ConsoleCommand(System.String input)
		System.Collections.Concurrent.ConcurrentQueue`1<System.String> _ConsoleCommands = this._ConsoleCommands

		_ConsoleCommands.Enqueue(input) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerWebAPISystem
	System.Void SetupWebAPI()
		ulong local1 = 0
		ulong local2 = 0

		ProjectM.ServerHostSettings serverHostSettings = ProjectM.SettingsManager.ServerHostSettings
		ProjectM.WebApiSettings webApiSettings = serverHostSettings.API

		if (webApiSettings != 0)

		    if (webApiSettings.Enabled != False)
		        System.String bindAddress = webApiSettings.BindAddress

		        System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(bindAddress) //(String value)

		        if (isNullOrWhiteSpace == False)
		        endif
                
		        System.Int32 bindPort = webApiSettings.BindPort
		        System.String basePath = webApiSettings.BasePath

		        System.Boolean isNullOrWhiteSpace2 = System.String.IsNullOrWhiteSpace(basePath) //(String value)

		        if (isNullOrWhiteSpace2 != False)
                    goto INSN_182123FBB
                endif
		        System.String basePath2 = webApiSettings.BasePath

		        INSN_182123FBB:
		        System.String[] local14 = new System.String[1]
		        System.String[] local15 = new System.String[6]

		        if ("http://" == 0)
                    goto INSN_182124017
                endif

		        if (local15 == 0)
                    goto INSN_1821242CA
                endif

		        INSN_182124017:
		        local15[0] = "http://"

		        if ("*" == 0)
                    goto INSN_18212404D
                endif

		        if (local15 == 0)
                    goto INSN_1821242EA
                endif

		        INSN_18212404D:
		        local15[1] = "*"

		        if (":" == 0)
                    goto INSN_182124091
                endif

		        if (":" == 0)
                    goto INSN_18212430A
                endif

		        INSN_182124091:
		        local15[2] = ":"

		        System.String string = .ToString()

		        if (string == 0)
                    goto INSN_1821240D6
                endif

		        if (string == 0)
                    goto INSN_18212432A
                endif

		        INSN_1821240D6:
		        local15[3] = string
		        System.Char[] local18 = new System.Char[1]
		        local18[0] = 47

		        System.String string2 = basePath2.TrimEnd(local18) //(Char[] trimChars)

		        if (string2 == 0)
                    goto INSN_182124153
                endif

		        if (string2 == 0)
                    goto INSN_18212435A
                endif

		        INSN_182124153:
		        local15[4] = string2

		        if ("/" == 0)
                    goto INSN_182124197
                endif

		        if ("/" == 0)
                    goto INSN_18212437A
                endif

		        INSN_182124197:
		        local15[5] = "/"

		        System.String string3 = System.String.Concat(local15) //(String[] values)

		        if (string3 == 0)
                    goto INSN_1821241E3
                endif

		        if (string3 == 0)
                    goto INSN_18212439A
                endif

		        INSN_1821241E3:
		        local14[0] = string3
		        ProjectM.Network.HttpServiceReceiveThread httpServiceReceiveThread = new ProjectM.Network.HttpServiceReceiveThread()

		        httpServiceReceiveThread..ctor(local14) //(String[] bindHosts)
		        this._HttpReceiveService = httpServiceReceiveThread
		        ProjectM.Network.HttpServiceReceiveThread _HttpReceiveService = this._HttpReceiveService
		        System.Func`2<System.Text.StringBuilder,System.Boolean> func = new System.Func`2<System.Text.StringBuilder,System.Boolean>()

		        func..ctor(this, {'TryBuildPrometheusResponse' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        _HttpReceiveService.TryBuildPrometheusResponse = func
		        ProjectM.Network.HttpServiceReceiveThread _HttpReceiveService2 = this._HttpReceiveService
		        System.Action`1<System.String> action = new System.Action`1<System.String>()

		        action..ctor(this, {'ConsoleCommand' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        _HttpReceiveService2.ConsoleCommand = action
		    endif
            
		    return
		    throw new System.NullReferenceException()

		    INSN_1821242CA:

		    INSN_1821242EA:

		    INSN_18212430A:

		    INSN_18212432A:

		    INSN_18212435A:

		    INSN_18212437A:

		    INSN_18212439A:



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerWebAPISystem
	static System.Void OnMetricSnapshot(StunMetrics.DataId listenerId, StunMetrics.Reporting.MetricSnapshot snapshot)



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerWebAPISystem
	System.Void OnUpdate()
		System.Collections.Concurrent.ConcurrentQueue`1<System.String> _ConsoleCommands = this._ConsoleCommands

		System.Boolean boolean = _ConsoleCommands.TryDequeue()

		if (boolean != False)
		    Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		    Commands.TryCommand()
		    System.Collections.Concurrent.ConcurrentQueue`1<System.String> _ConsoleCommands2 = this._ConsoleCommands
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerWebAPISystem
	System.Void HandleConsoleCommands()
		System.Collections.Concurrent.ConcurrentQueue`1<System.String> _ConsoleCommands = this._ConsoleCommands

		System.Boolean boolean = _ConsoleCommands.TryDequeue()

		if (boolean != False)
		    Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		    Commands.TryCommand()
		    System.Collections.Concurrent.ConcurrentQueue`1<System.String> _ConsoleCommands2 = this._ConsoleCommands
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerWebAPISystem
	System.Boolean TryBuildPrometheusResponse(System.Text.StringBuilder sb)
		. = 18446744073709551614
		ulong local3 = 0
		System.Int32 88 = 88
		ulong local5 = 0
		ulong local8 = 0
		ulong local11 = 0
		ulong local14 = 0
		ulong local15 = 0
		ulong local16 = 0

		StunMetrics.Reporting.ReportingAPI reports = StunMetrics.Metric.Reports

		reports.TriggerManualSnapshot()

		if (constant58 != 0)

		    ProjectM.ServerWebAPISystem.AppendGauge()

		    ProjectM.ServerWebAPISystem.AppendGauge()

		    ProjectM.ServerWebAPISystem.AppendGauge()
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		    System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = enumerator.current
		    System.Int32 getEnumeratorRetType = enumerator.getEnumeratorRetType
		      = enumerator.

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        System.Int32 metricIdentifier = .MetricIdentifier

		        System.String string = StunMetrics.Metric.UnhashName(metricIdentifier) //(Int32 identifier)

		        ProjectM.ServerWebAPISystem.AppendGauge()
		    endif
            
		    local15 += 1
		    ulong local28 = 0

		    .Dispose()

		    if (constant86 != 0)
                goto INSN_18212555E
            endif

		    if (local15 == 0)
                goto INSN_182124A11
            endif
		    System.Int32 -1 = 4294967295

		    INSN_182124A11:

		    System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator2 = .GetEnumerator()
		    System.Collections.Generic.KeyValuePair`2<TKey,TValue> current2 = enumerator2.current
		    System.Int32 getEnumeratorRetType2 = enumerator2.getEnumeratorRetType
		      = enumerator2.
		      = enumerator2.

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 == False)
                goto INSN_182124B91
            endif

		    System.Int32 metricIdentifier2 = .MetricIdentifier

		    System.String string2 = StunMetrics.Metric.UnhashName(metricIdentifier2) //(Int32 identifier)

		    ProjectM.ServerWebAPISystem.AppendCounter()

		    INSN_182124B91:
		    local29 += 1
		    ulong local40 = 0

		    .Dispose()

		    if (constant113 != 0)
                goto INSN_182125568
            endif

		    if (local29 == 0)
                goto INSN_182124BF1
            endif
		    System.Int32 local41 = local29 - 1

		    INSN_182124BF1:
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator3 = .GetEnumerator()
		      = enumerator3.
		      = enumerator3.
		      = enumerator3.
		      = enumerator3.
		      = enumerator3.
		      = enumerator3.
		      = enumerator3.
		      = enumerator3.

		    System.Boolean boolean3 = .MoveNext()

		    if (boolean3 == False)
                goto INSN_182124E8C
            endif

		    System.Int32 metricIdentifier3 = .MetricIdentifier
		    metricIdentifier2 = metricIdentifier3

		    System.String string3 = StunMetrics.Metric.UnhashName(metricIdentifier2) //(Int32 identifier)

		    ProjectM.ServerWebAPISystem.AppendHistogram()

		    INSN_182124E8C:
		    local41 += 1
		    ulong local64 = 0

		    .Dispose()

		    if (constant155 != 0)
                goto INSN_182125572
            endif

		    if (local41 == 0)
                goto INSN_182124EEC
            endif
		    System.Int32 local65 = local41 - 1
		    local41 = local65
		    if ( == 402) local41 = local65

		    INSN_182124EEC:
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator4 = .GetEnumerator()
		    System.Collections.Generic.KeyValuePair`2<TKey,TValue> current3 = enumerator4.current
		    System.Int32 getEnumeratorRetType3 = enumerator4.getEnumeratorRetType
		      = enumerator4.
		      = enumerator4.
		      = enumerator4.
		      = enumerator4.
		      = enumerator4.

		    System.Boolean boolean4 = .MoveNext()

		    if (boolean4 == False)
                goto INSN_1821250A2
            endif

		    System.Int32 metricIdentifier4 = .MetricIdentifier
		    metricIdentifier2 = metricIdentifier4

		    System.String string4 = StunMetrics.Metric.UnhashName(metricIdentifier2) //(Int32 identifier)

		    ProjectM.ServerWebAPISystem.AppendMeter()

		    INSN_1821250A2:
		    local41 += 1
		    ulong local75 = 0

		    .Dispose()

		    if (constant181 != 0)
                goto INSN_18212557C
            endif

		    if (local41 == 0)
                goto INSN_18212510A
            endif
		    System.Int32 local76 = local41 - 1
		    local41 = local76
		    if ( == 503) local41 = local76

		    INSN_18212510A:
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator5 = .GetEnumerator()
		      = enumerator5.
		      = enumerator5.
		      = enumerator5.
		      = enumerator5.
		      = enumerator5.

		    if (Dispose != 0)
                goto INSN_182125150
            endif

		    System.Boolean boolean5 = .MoveNext()

		    if (boolean5 == False)
                goto INSN_1821253C3
            endif

		    if (boolean5 != False)
                goto INSN_1821251E1
            endif

		    System.Int32 metricIdentifier5 = .MetricIdentifier
		    local41 = metricIdentifier5

		    System.String string5 = StunMetrics.Metric.UnhashName(local41) //(Int32 identifier)

		    ProjectM.ServerWebAPISystem.AppendMeter()

		    ProjectM.ServerWebAPISystem.AppendHistogram()

		    INSN_1821253C3:
		    local41 += 1

		    .Dispose()

		    if (constant226 != 0)
                goto INSN_182125586
            endif

		    if (local41 == 0)
                goto INSN_182125417
            endif
		    System.Int32 local103 = local41 - 1
		    local41 = local103
		    if ( == 629) local41 = local103

		    INSN_182125417:
		    System.Int64 local104 = 1
		else

		    UnityEngine.Debug.LogWarning("Triggered MetricsSnapshot but didn't receive any?") //(Object message)
		    ulong local107 = 0
		    ulong local108 = 0
		endif
        

		if (constant240 == 0)
            goto INSN_182125532
        endif
		ulong local109 = 0

		StunMetrics.Reporting.ReportingAPI reports2 = StunMetrics.Metric.Reports
		//UNKNOWN CLASS OFFSET READ HERE

		reports2.ReturnSnapshot()
		reports2. = local108

		INSN_182125532:

		if (constant238 != 0)
            goto INSN_1821255C8
        endif
		return local107

		INSN_18212555E:

		INSN_182125568:

		INSN_182125572:

		INSN_18212557C:

		INSN_182125586:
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

		INSN_1821255C8:



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerWebAPISystem
	static System.Void AppendGauge(System.Text.StringBuilder sb, System.String gaugeName, System.String suffix, StunMetrics.Reporting.GaugeSnapshot gaugeData)

		ProjectM.ServerWebAPISystem.AppendGauge()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerWebAPISystem
	static System.Void AppendGauge(System.Text.StringBuilder sb, System.String gaugeName, System.String suffix, System.Double value)

		[instruction error - managed method being called is null]

		if ("gauge" == 0)

		    System.String string = System.String.Concat(gaugeName, suffix) //(String str0, String str1)
		endif
        

		ProjectM.ServerWebAPISystem.AppendHeader(sb, "gauge", gaugeName) //(StringBuilder sb, String type, String key)

		ProjectM.ServerWebAPISystem.AppendValue(sb, gaugeName, value) //(StringBuilder sb, String key, Double value)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerWebAPISystem
	static System.Void AppendCounter(System.Text.StringBuilder sb, System.String counterName, System.String suffix, StunMetrics.Reporting.CounterSnapshot counterData)

		[instruction error - managed method being called is null]

		if ("counter" == 0)

		    System.String string = System.String.Concat(counterName, suffix) //(String str0, String str1)
		endif
        

		ProjectM.ServerWebAPISystem.AppendHeader(sb, "counter", counterName) //(StringBuilder sb, String type, String key)

		ProjectM.ServerWebAPISystem.AppendValue()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerWebAPISystem
	static System.Void AppendCounter(System.Text.StringBuilder sb, System.String counterName, System.String suffix, System.Int64 value)

		[instruction error - managed method being called is null]

		if ("counter" == 0)

		    System.String string = System.String.Concat(counterName, suffix) //(String str0, String str1)
		endif
        

		ProjectM.ServerWebAPISystem.AppendHeader(sb, "counter", counterName) //(StringBuilder sb, String type, String key)

		ProjectM.ServerWebAPISystem.AppendValue(sb, counterName, value) //(StringBuilder sb, String key, Int64 value)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerWebAPISystem
	static System.Void AppendHistogram(System.Text.StringBuilder sb, System.String histogramName, System.String suffix, StunMetrics.Reporting.HistogramSnapshot histogramData)

		[instruction error - managed method being called is null]

		if ("gauge" == 0)

		    System.String string = System.String.Concat(histogramName, suffix) //(String str0, String str1)
		endif
        

		ProjectM.ServerWebAPISystem.AppendHeader(sb, "gauge", histogramName) //(StringBuilder sb, String type, String key)

		if ( == 0)
            goto INSN_182123265
        endif

		System.String string2 = System.String.Concat(histogramName, "_bucket{quantile="0.5"}") //(String str0, String str1)

		System.Double value = .Value

		ProjectM.ServerWebAPISystem.AppendValue(sb, string2, value) //(StringBuilder sb, String key, Double value)

		INSN_182123265:

		if ( == 0)
            goto INSN_1821232A1
        endif

		System.String string3 = System.String.Concat(histogramName, "_bucket{quantile="0.75"}") //(String str0, String str1)

		System.Double value2 = .Value
		value = value2

		ProjectM.ServerWebAPISystem.AppendValue(sb, string3, value) //(StringBuilder sb, String key, Double value)

		INSN_1821232A1:

		if ( == 0)
            goto INSN_1821232DD
        endif

		System.String string4 = System.String.Concat(histogramName, "_bucket{quantile="0.95"}") //(String str0, String str1)

		System.Double value3 = .Value
		value = value3

		ProjectM.ServerWebAPISystem.AppendValue(sb, string4, value) //(StringBuilder sb, String key, Double value)

		INSN_1821232DD:

		if ( == 0)
            goto INSN_182123319
        endif

		System.String string5 = System.String.Concat(histogramName, "_bucket{quantile="0.98"}") //(String str0, String str1)

		System.Double value4 = .Value
		value = value4

		ProjectM.ServerWebAPISystem.AppendValue(sb, string5, value) //(StringBuilder sb, String key, Double value)

		INSN_182123319:

		if ( == 0)
            goto INSN_182123355
        endif

		System.String string6 = System.String.Concat(histogramName, "_bucket{quantile="0.99"}") //(String str0, String str1)

		System.Double value5 = .Value
		value = value5

		ProjectM.ServerWebAPISystem.AppendValue(sb, string6, value) //(StringBuilder sb, String key, Double value)

		INSN_182123355:

		if ( == 0)
            goto INSN_182123394
        endif

		System.String string7 = System.String.Concat(histogramName, "_bucket{quantile="0.999"}") //(String str0, String str1)

		System.Double value6 = .Value
		value = value6

		ProjectM.ServerWebAPISystem.AppendValue(sb, string7, value) //(StringBuilder sb, String key, Double value)

		INSN_182123394:
		ulong local32 = 0

		System.String string8 = System.String.Concat(histogramName, "{data="count"}") //(String str0, String str1)

		ProjectM.ServerWebAPISystem.AppendValue(sb, string8, local32) //(StringBuilder sb, String key, Int64 value)

		System.String string9 = System.String.Concat(histogramName, "{data="sum"}") //(String str0, String str1)
		ulong local39 = 0

		ProjectM.ServerWebAPISystem.AppendValue(sb, string9, local39) //(StringBuilder sb, String key, Double value)

		System.String string10 = System.String.Concat(histogramName, "{data="min"}") //(String str0, String str1)

		ProjectM.ServerWebAPISystem.AppendValue(sb, string10, local39) //(StringBuilder sb, String key, Double value)

		System.String string11 = System.String.Concat(histogramName, "{data="max"}") //(String str0, String str1)
		System.Double double = histogramData.Max

		ProjectM.ServerWebAPISystem.AppendValue(sb, string11, double) //(StringBuilder sb, String key, Double value)

		System.String string12 = System.String.Concat(histogramName, "{data="mean"}") //(String str0, String str1)
		System.Double mean = histogramData.Mean

		ProjectM.ServerWebAPISystem.AppendValue(sb, string12, mean) //(StringBuilder sb, String key, Double value)

		System.String string13 = System.String.Concat(histogramName, "{data="stddev"}") //(String str0, String str1)

		ProjectM.ServerWebAPISystem.AppendValue(sb, string13, mean) //(StringBuilder sb, String key, Double value)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerWebAPISystem
	static System.Void AppendMeter(System.Text.StringBuilder sb, System.String meterName, System.String suffix, StunMetrics.Reporting.MeterSnapshot/Data meterData)

		[instruction error - managed method being called is null]

		if ("gauge" == 0)

		    System.String string = System.String.Concat(meterName, suffix) //(String str0, String str1)
		endif
        

		ProjectM.ServerWebAPISystem.AppendHeader(sb, "gauge", meterName) //(StringBuilder sb, String type, String key)
		ulong local8 = 0

		System.String string2 = System.String.Concat(meterName, "{rate="15"}") //(String str0, String str1)

		ProjectM.ServerWebAPISystem.AppendValue(sb, string2, local8) //(StringBuilder sb, String key, Double value)
		ulong local11 = 0

		System.String string3 = System.String.Concat(meterName, "{rate="5"}") //(String str0, String str1)

		ProjectM.ServerWebAPISystem.AppendValue(sb, string3, local11) //(StringBuilder sb, String key, Double value)

		System.String string4 = System.String.Concat(meterName, "{rate="1"}") //(String str0, String str1)
		System.Double oneMinuteRate = meterData.OneMinuteRate

		ProjectM.ServerWebAPISystem.AppendValue(sb, string4, oneMinuteRate) //(StringBuilder sb, String key, Double value)

		System.String string5 = System.String.Concat(meterName, "{rate="mean"}") //(String str0, String str1)

		ProjectM.ServerWebAPISystem.AppendValue(sb, string5, oneMinuteRate) //(StringBuilder sb, String key, Double value)

		System.String string6 = System.String.Concat(meterName, "{rate="count"}") //(String str0, String str1)

		ProjectM.ServerWebAPISystem.AppendValue()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerWebAPISystem
	static System.Void AppendHeader(System.Text.StringBuilder sb, System.String type, System.String key)

		System.Text.StringBuilder stringBuilder = sb.Append("# TYPE ") //(String value)

		System.Text.StringBuilder stringBuilder2 = sb.Append(key) //(String value)

		System.Text.StringBuilder stringBuilder3 = sb.Append(" ") //(String value)

		System.Text.StringBuilder stringBuilder4 = sb.Append(type) //(String value)

		System.Text.StringBuilder stringBuilder5 = sb.Append("
        ") //(String value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerWebAPISystem
	static System.Void AppendValue(System.Text.StringBuilder sb, System.String key, System.Double value)

		System.Text.StringBuilder stringBuilder = sb.Append(key) //(String value)

		System.Text.StringBuilder stringBuilder2 = sb.Append(" ") //(String value)

		System.Text.StringBuilder stringBuilder3 = sb.Append(value) //(Double value)

		System.Text.StringBuilder stringBuilder4 = sb.Append("
        ") //(String value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerWebAPISystem
	static System.Void AppendValue(System.Text.StringBuilder sb, System.String key, System.String value)

		System.Text.StringBuilder stringBuilder = sb.Append(key) //(String value)

		System.Text.StringBuilder stringBuilder2 = sb.Append(" ") //(String value)

		System.Text.StringBuilder stringBuilder3 = sb.Append(value) //(String value)

		System.Text.StringBuilder stringBuilder4 = sb.Append("
        ") //(String value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerWebAPISystem
	static System.Void AppendValue(System.Text.StringBuilder sb, System.String key, System.Int64 value)

		System.Text.StringBuilder stringBuilder = sb.Append(key) //(String value)

		System.Text.StringBuilder stringBuilder2 = sb.Append(" ") //(String value)

		System.Text.StringBuilder stringBuilder3 = sb.Append(value) //(Int64 value)

		System.Text.StringBuilder stringBuilder4 = sb.Append("
        ") //(String value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerWebAPISystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerWebAPISystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


