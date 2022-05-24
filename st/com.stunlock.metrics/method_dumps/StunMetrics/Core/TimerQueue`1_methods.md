Type: TimerQueue`1


	Generated Pseudocode:

	Declaring Type: StunMetrics.Core.TimerQueue`1
	System.Void .ctor(System.Int32 queueCapacity)
		System.Object object = new System.Object()

		object..ctor()
		this._LockObject = object
		System.Threading.ManualResetEvent[] local4 = new System.Threading.ManualResetEvent[2]
		this. = local4

		base..ctor()
		System.Action`1<StunMetrics.Core.TimerQueue`1/EnqueuedTimer<T>> action = new System.Action`1<StunMetrics.Core.TimerQueue`1/EnqueuedTimer<T>>()

		action..ctor()
		action. = action
		ulong local7 = 0
		ulong local8 = 0

		..ctor(queueCapacity, True, local8) //(Int32 capacity, Boolean resizable, Int32 minFreeIndices)
		this._TimerIds = local7
		this._TimerIds = local7
		this._TimerIds = local7
		StunMetrics.Core.TimerQueue`1/EnqueuedTimer<T>[] local10 = new StunMetrics.Core.TimerQueue`1/EnqueuedTimer<T>[queueCapacity]
		System.Threading.ManualResetEvent manualResetEvent = new System.Threading.ManualResetEvent()
		ulong local13 = 0

		manualResetEvent..ctor(local13) //(Boolean initialState)
		this. = manualResetEvent
		System.Threading.ManualResetEvent manualResetEvent2 = new System.Threading.ManualResetEvent()
		ulong local16 = 0

		manualResetEvent2..ctor(local16) //(Boolean initialState)
		this. = manualResetEvent2
		System.Threading.ManualResetEvent[] local17 = new System.Threading.ManualResetEvent[2]
		  = this.

		if (queueCapacity != 0)

		    if (local17 == 0)
                goto INSN_184E22046
            endif
		endif
        
		local17[0] = queueCapacity
		  = this.

		if (queueCapacity == 0)
            goto INSN_184E21F63
        endif

		if (local17 == 0)
            goto INSN_184E22066
        endif

		INSN_184E21F63:
		local17[1] = queueCapacity
		this. = local17
		System.Threading.ThreadStart threadStart = new System.Threading.ThreadStart()

		threadStart..ctor()
		System.Threading.Thread thread = new System.Threading.Thread()

		thread..ctor(threadStart) //(ThreadStart start)
		this._Thread = thread
		System.Threading.Thread _Thread = this._Thread

		_Thread.Name = "TimerQueueThread"
		System.Threading.Thread _Thread2 = this._Thread

		_Thread2.IsBackground = True
		System.Threading.Thread _Thread3 = this._Thread

		_Thread3.Start()
		return
		throw new System.NullReferenceException()

		INSN_184E22046:

		INSN_184E22066:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Core.TimerQueue`1
	System.Void TimerThread()
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0
		  = this.
		ulong local5 = 0

		System.Int32 local6 = System.Threading.WaitHandle.WaitAny()

		if (local6 != 0)

		    StunShared.Optional`1<StunMetrics.Core.TimerQueue`1/EnqueuedTimer<T>> local7 = StunShared.Optional`1<StunMetrics.Core.TimerQueue`1/EnqueuedTimer<T>>.Empty()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Core.TimerQueue`1
	System.Void Tick(StunMetrics.Core.TimerQueue`1/EnqueuedTimer<T> timer)
		. = 18446744073709551614
		. = 0
		StunMetrics.DataId timerId = timer.TimerId
		  = timer.

		.Invoke()
		System.Object _LockObject = this._LockObject

		System.Threading.Monitor.Enter()
		  = timer.
		  = timer.

		System.Boolean isValid = .IsValid()

		if (isValid != False)
		      = this.
		    StunMetrics.DataId timerId2 = timer.TimerId
		      = timer.
		    System.Int64 local21 = timerId2 * 56
		     += 32
		     += local21

		    [instruction error - managed method being called is null]

		    if (constant19 != 0)
		          = this.
		        StunMetrics.DataId timerId3 = timer.TimerId
		          = timer.
		        System.Int64 local25 = timerId3 * 56
		        local25. = 0
		          = this.
		        StunMetrics.DataId timerId4 = timer.TimerId
		          = timer.
		        System.Int64 local29 = timerId4 * 56

		        this.NewTimerAvailable()
		    endif
            

		    if ( == 0)
                goto INSN_184E2033B
            endif

		    System.Threading.Monitor.Exit(_LockObject) //(Object obj)

		    INSN_184E2033B:

		    if (constant35 != 0)
                goto INSN_184E2056E
            endif
		    System.Action`1<System.String> logError = StunMetrics.MetricsLogger.LogError
		    System.Int64 local34 = 6
		    System.String[] local35 = new System.String[6]
		    local35[0] = "StunMetrics.TimerQueue.Tick Exception in timer with id '"

		    System.String string = .ToString()
		    local35[1] = string
		    local35[2] = "' and interval "

		    System.String string2 = .ToString()
		    local35[3] = string2
		    local35[4] = "ms! "

		    if (constant59 == 0)
                goto INSN_184E204C4
            endif

		    INSN_184E204C4:
		    throw new System.IndexOutOfRangeException()

		    System.String string3 = System.String.Concat(local35) //(String[] values)

		    logError.Invoke(string3) //(T obj)
		    return
		    throw new System.NullReferenceException()
		    throw new System.IndexOutOfRangeException()
		    throw new System.IndexOutOfRangeException()
		    throw new System.IndexOutOfRangeException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184E2056E:
		    throw new System.NullReferenceException()
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Core.TimerQueue`1
	System.Void NewTimerAvailable(StunMetrics.Core.TimerQueue`1/EnqueuedTimer<T> timer)
		ulong local3 = 0
		System.Object local4 = this._LockObject
		ulong local5 = 0

		System.Threading.Monitor.Enter()
		StunMetrics.DataId local7 = timer.TimerId
		  = timer.

		if ( == 0)



	Generated Pseudocode:

	Declaring Type: StunMetrics.Core.TimerQueue`1
	System.Void FindNextTimer()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Object local3 = this._LockObject
		ulong local4 = 0

		System.Threading.Monitor.Enter()

		StunShared.Optional`1<StunMetrics.Core.TimerQueue`1/EnqueuedTimer<T>> local5 = StunShared.Optional`1<StunMetrics.Core.TimerQueue`1/EnqueuedTimer<T>>.Empty()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Core.TimerQueue`1
	System.Void SetNextTimer(StunShared.Optional`1<StunMetrics.Core.TimerQueue`1/EnqueuedTimer<T>> nextTimer)
		ulong local3 = 0
		System.Object local4 = this._LockObject
		ulong local5 = 0

		System.Threading.Monitor.Enter(local4, local3) //(Object obj, Boolean& lockTaken)



	Generated Pseudocode:

	Declaring Type: StunMetrics.Core.TimerQueue`1
	System.Boolean FirstOccursBeforeOrAtSecond(System.DateTime first, System.DateTime second)

		System.Int32 int32 = .CompareTo(second) //(DateTime value)
		System.Boolean local5 = int32 <= 0
		return local5



	Generated Pseudocode:

	Declaring Type: StunMetrics.Core.TimerQueue`1
	StunMetrics.DataId Enqueue(T tagData, System.Double intervalMS, System.Double dueTime, StunMetrics.Core.TimerQueue`1/TickDelegate<T> tick)
		ulong local6 = 0
		ulong local7 = 0
		StunMetrics.Utils.Clock default = StunMetrics.Utils.Clock.Default

		System.DateTime uTCDateTime = default.UTCDateTime

		System.DateTime dateTime = .AddMilliseconds(0) //(Double value)
		  = .

		System.Threading.Monitor.Enter(uTCDateTime, local6) //(Object obj, Boolean& lockTaken)

		StunMetrics.DataId dataId = StunMetrics.DataId.GetDataId()
		System.Byte generation = dataId.Generation
		  = .

		[instruction error - managed method being called is null]
		System.Boolean local18 = dataId.ValidAtGeneration

		if ( < local18)
		    ulong local19 = 0

		    [instruction error - managed method being called is null]
		      = local18.
		      = local19.
		    System.Boolean local20 = dataId.ValidAtGeneration
		else
		endif
        
		  = .
		System.Int64 local21 = constant22 * 56
		local21. = dateTime
		local21. = local6
		local21. = 0
		local21 += 80
		local18 += local21
		  = local21.
		  = local18.
		  = .

		System.Boolean boolean = tagData.Set()

		if ( == 0)
            goto INSN_184E1F011
        endif

		System.Threading.Monitor.Exit()

		INSN_184E1F011:

		if (dataId != 0)
            goto INSN_184E1F062
        endif
		return constant28
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184E1F062:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Core.TimerQueue`1
	System.Void Dequeue(StunMetrics.DataId timerId)
		ulong local3 = 0
		System.Object local4 = this._LockObject
		ulong local5 = 0

		System.Threading.Monitor.Enter()
		System.Byte local6 = timerId.Generation
		ulong local7 = 0

		System.Boolean local8 = .Return()

		if (local8 != False)
		      = this.
		    System.Byte local9 = timerId.Generation
		    System.Int64 local10 = constant5 * 56
		    ulong local11 = 0
		    local10. = local11
		    local10. = local11
		    local10. = local11
		    local10. = local11
		    local10. = local11
		    local10. = local11
		    local10. = local11



	Generated Pseudocode:

	Declaring Type: StunMetrics.Core.TimerQueue`1
	System.Void Destroy()
		  = this.

		System.Boolean boolean = .Set()
		System.Threading.Thread _Thread = this._Thread

		System.Boolean boolean2 = _Thread.Join(1000) //(Int32 millisecondsTimeout)
		System.Action`1<System.String> action = StunMetrics.MetricsLogger.Log

		if (boolean2 != False)

		    action.Invoke("Metrics thread successfully aborted") //(T obj)
		else

		    action.Invoke("Metrics thread didn't abort gracefully, forcing it via Abort") //(T obj)
		    System.Threading.Thread _Thread2 = this._Thread

		    _Thread2.Abort()
		endif
        
		System.Action`1<System.String> logError = StunMetrics.MetricsLogger.LogError

		if (constant23 == 0)
            goto INSN_184E1ECCB
        endif

		INSN_184E1ECCB:
		ulong local11 = 0

		System.String string = System.String.Concat("Exception while destroying Metrics TimerQueue: ", local11) //(String str0, String str1)

		logError.Invoke(string) //(T obj)
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()


