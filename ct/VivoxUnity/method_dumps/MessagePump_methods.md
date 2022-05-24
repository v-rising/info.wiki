Type: MessagePump


	Generated Pseudocode:

	Declaring Type: MessagePump
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: MessagePump
	System.Void add_MainLoopRun(RunLoop value)
		RunLoop mainLoopRun = this.MainLoopRun

		System.Delegate delegate = System.Delegate.Combine(mainLoopRun, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_183493C53
            endif
		endif
        

		if (delegate == mainLoopRun)
		    return

		    INSN_183493C53:



	Generated Pseudocode:

	Declaring Type: MessagePump
	System.Void remove_MainLoopRun(RunLoop value)
		RunLoop mainLoopRun = this.MainLoopRun

		System.Delegate delegate = System.Delegate.Remove(mainLoopRun, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_183493D73
            endif
		endif
        

		if (delegate == mainLoopRun)
		    return

		    INSN_183493D73:



	Generated Pseudocode:

	Declaring Type: MessagePump
	static MessagePump get_Instance()
		MessagePump messagePump = new MessagePump()

		messagePump..ctor()
		MessagePump._instance = messagePump
		MessagePump _instance = MessagePump._instance
		return _instance



	Generated Pseudocode:

	Declaring Type: MessagePump
	System.Void RunUntil(LoopDone done)

		this.RunOnce()

		System.Boolean boolean = done.Invoke()

		if (boolean == False)
		    System.Int32 20 = 20

		    System.Threading.Thread.Sleep(20) //(Int32 millisecondsTimeout)

		    this.RunOnce()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MessagePump
	System.Void RunOnce()
		ulong local1 = 0
		System.Int64 local2 = 0xFFFF
		RunLoop mainLoopRun = this.MainLoopRun

		if (mainLoopRun != 0)
		    System.Delegate[] delegates = mainLoopRun.delegates

		    if (delegates != 0)
		        System.Int32 length = delegates.Length
		    else
		        System.Int64 local7 = 1
		    endif
            

		    if (local7 == 0)
                goto INSN_183493B3D
            endif
		    System.Delegate local8 = delegates[1]
		    System.Delegate local9 = delegates[0]

		    if (local8.method_info != local2)
                goto INSN_18349391F
            endif
		    throw new System.ExecutionEngineException()

		    INSN_18349391F:

		    if (local10 == 0)
                goto INSN_183493944
            endif

		    if ( != 1)
                goto INSN_183493B12
            endif

		    INSN_183493944:

		    if (local9 == 0)
                goto INSN_183493B12
            endif

		    if (local8.method_info == local2)
                goto INSN_183493B12
            endif
		    //UNKNOWN CLASS OFFSET READ HERE

		    if (constant8 != 1)
                goto INSN_183493B12
            endif

		    if ( == 0)
                goto INSN_183493B12
            endif

		    if (constant10 == 0)
                goto INSN_183493A5D
            endif

		    if (constant10 == 0)
                goto INSN_183493A29
            endif
		    ulong local12 = 0

		    if (local12 >= local14)
                goto INSN_1834939D7
            endif
		    local12 += local12

		    if (local12 == local14)
                goto INSN_183493A0D
            endif
		    local12 += 1

		    INSN_1834939D7:
		      = local12.
		    System.Int64 local15 = 0xFFFF

		    INSN_183493A0D:
		     += constant17
		    local15 += 312
		    local15 += constant15

		    INSN_183493A29:
		    local15 += 20
		    local15 += local15
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    System.Int64 local16 = 0xFFFF

		    INSN_183493A5D:

		    if (constant19 == 0)
                goto INSN_183493AE9
            endif
		    ulong local17 = 0

		    if (local17 >= local18)
                goto INSN_183493AA9
            endif
		    local17 += local17

		    if (local17 == local18)
                goto INSN_183493ACD
            endif
		    local17 += 1

		    INSN_183493AA9:
		    //UNKNOWN CLASS OFFSET READ HERE
		    System.Int64 local19 = 0xFFFF

		    INSN_183493ACD:
		    local16 += local16
		    local19 += 312
		    local19 += constant22

		    INSN_183493AE9:
		    local19 += local19

		    [instruction error - managed method being called is null]

		    INSN_183493B12:
		    local1 += 1

		    if ( == 0)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: MessagePump
	static System.Boolean IsDone(System.Threading.WaitHandle handle, System.DateTime until)

		if (handle != 0)
		    ulong local2 = 0

		    System.Boolean boolean = handle.WaitOne(local2) //(Int32 millisecondsTimeout)

		    if (boolean != False)
                goto INSN_18349387C
            endif
		endif
        
		ulong local4 = 0

		System.DateTime now = System.DateTime.Now

		System.Boolean boolean2 = System.DateTime.op_GreaterThanOrEqual(now, until) //(DateTime t1, DateTime t2)

		if (boolean2 != False)
            goto INSN_18349387C
        endif
		return boolean2

		INSN_18349387C:
		return True


