Type: StringHelper


	Generated Pseudocode:

	Declaring Type: FMOD.StringHelper
	static FMOD.StringHelper/ThreadSafeEncoding GetFreeHelper()
		ulong local1 = 0
		  = .

		System.Threading.Monitor.Enter()
		  = .
		  = .
		local1 += 1
		  = .

		if (constant37 == 0)
		    FMOD.StringHelper/ThreadSafeEncoding threadSafeEncoding = new FMOD.StringHelper/ThreadSafeEncoding()

		    threadSafeEncoding..ctor()
		      = .

		    .Add(threadSafeEncoding) //(T item)
		endif
        

		[instruction error - managed method being called is null]

		if ( == 0)
            goto INSN_1815E4F84
        endif

		System.Threading.Monitor.Exit()

		INSN_1815E4F84:

		if (local7 != 0)
            goto INSN_1815E4FBA
        endif
		return local6
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1815E4FBA:



	Generated Pseudocode:

	Declaring Type: FMOD.StringHelper
	static System.Void .cctor()
		System.Collections.Generic.List`1<FMOD.StringHelper/ThreadSafeEncoding> list = new System.Collections.Generic.List`1<FMOD.StringHelper/ThreadSafeEncoding>()

		list..ctor(1) //(Int32 capacity)
		. = list


